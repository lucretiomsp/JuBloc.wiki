<html><head></head><body><h1>Parameter binding: Phausto to JUCE</h1>
<p><strong>Status:</strong> design exploration. Nothing here is built.</p>
<p>This is the joint between the two halves of the project. Phausto owns the DSP,
JuBloc owns the interface, and a parameter is what connects them.</p>
<p>The short version: <strong>JuBloc declares no parameters.</strong> The Faust DSP declares
them, the Phausto exporter turns them into an <code>AudioProcessorValueTreeState</code>,
and JuBloc contributes only the editor-side attachment that wires a slider to
one. A sound artist writes <code>parameter: #cutoff</code> on a slider and never thinks
about any of the machinery below.</p>
<hr>
<h2>The gap, in one sentence</h2>
<p>In Pharo, connecting a slider to the DSP is a callback. In JUCE it is five
objects, two threads and a serialisation format.</p>
<hr>
<h2>What Pharo needs</h2>
<pre><code class="language-smalltalk">slider onChange: [ :aValue | dsp setValue: aValue forParam: 'cutoff' ]
</code></pre>
<p>That is the whole of it. Phausto exposes Faust's zones, a zone is a pointer to a
float, and writing to it is immediate. One direction, one thread, no ceremony.</p>
<h2>What JUCE needs</h2>
<p>For the same connection in a plugin:</p>
<ol>
<li><strong>A parameter declaration.</strong> An <code>AudioParameterFloat</code> in the processor's
<code>AudioProcessorValueTreeState::ParameterLayout</code>, carrying a stable
<code>ParameterID</code> (with a version hint for AU and AAX), a user-visible name, a
<code>NormalisableRange&lt;float&gt;</code>, a default value, and optionally a unit label and
value-to-string conversions.</li>
<li><strong>A normalised range.</strong> JUCE parameters are 0..1 internally. The
<code>NormalisableRange</code> maps to and from real units, including a skew factor for
logarithmic controls, and snaps to the step interval.</li>
<li><strong>An atomic for the audio thread.</strong> The processor caches
<code>std::atomic&lt;float&gt;* getRawParameterValue ("cutoff")</code> and reads that in
<code>processBlock</code>. It never touches the parameter object there.</li>
<li><strong>An attachment in the editor.</strong> A
<code>AudioProcessorValueTreeState::SliderAttachment</code> binds the <code>Slider</code> to the
parameter ID bidirectionally. It must be declared after the slider it binds,
so that it is destroyed before it. Getting that order wrong is a crash, not a
warning.</li>
<li><strong>State serialisation.</strong> <code>getStateInformation</code> and <code>setStateInformation</code>
write and read the value tree, so presets and session recall work.</li>
<li><strong>Automation gestures.</strong> <code>beginChangeGesture</code> and <code>endChangeGesture</code> around a
drag, so the host records automation correctly.</li>
</ol>
<p>Two threads are involved throughout. The editor runs on the message thread, the
processor on the audio thread, and the host may change a parameter from either.</p>
<p><strong>Items 1, 2, 3, 5 and 6 are not JuBloc's problem.</strong> The Phausto exporter
produces them, because the Faust source already contains everything they need.
Item 4 is the only one that belongs to the interface, and gestures come free
with it.</p>
<hr>
<h2>Division of labour</h2>

Declared by | Produced by | Consumed by
-- | -- | --
Faust source | the DSP itself | everything
Phausto exporter | ParameterLayout, atomics, state, processBlock reads | the processor
JuBloc exporter | slider members, SliderAttachment members and construction | the editor


<p>The declaration order is not cosmetic. The attachment must be destroyed before
the slider it references, so the emitter has to order members deliberately
rather than emitting them in whatever order the Pharo objects were visited.</p>
<p>Everything else in the parameter story is produced by the Phausto side.</p>
<hr>
<h2>Asymmetries to design around</h2>
<h3>Bidirectionality</h3>
<p>The one most likely to ship as a bug. In Pharo the natural flow is one way: the
slider pushes to the DSP. In a plugin the flow must be two way, because the host
can automate a parameter and the slider has to follow.</p>
<p>If the binding is modelled as a write-only push, the Pharo preview will behave
correctly and the generated plugin will have sliders that do not move under
automation. Nothing in the preview will reveal it.</p>
<p>So the slider observes the parameter, <strong>in Pharo too</strong>, even though in the image
nothing else writes to it yet. Same shape, same behaviour, no divergence.
<code>SliderAttachment</code> is bidirectional for exactly this reason, so matching it
costs nothing and mismatching it costs a bug found only in a host.</p>
<h3>Meters are not parameters</h3>
<p>A Faust <code>vbargraph</code> is an output: the DSP writes it, the interface reads it. Not
automatable, not saved in presets, no APVTS entry. In JUCE it becomes an atomic
written by <code>processBlock</code> and polled by a <code>Timer</code> in the editor.</p>
<p>It needs its own JuBloc widget rather than being folded into the slider binding.
Different direction, different lifetime, different JUCE machinery.</p>
<h3>Thread safety</h3>
<p>The audio thread must read an atomic and must not allocate, lock, or touch a
parameter object. This has <strong>no counterpart in the preview</strong>, where there is no
audio thread and nothing can go wrong in a way that reveals a violation.</p>
<p>It is also entirely on the Phausto side of the line, and it is handled by
emitting one fixed, known-good pattern. There is no path by which a JuBloc
binding can produce an unsafe read, because JuBloc never emits anything that
runs on the audio thread.</p>
<hr>
<h2>What the artist sees</h2>
<pre><code class="language-smalltalk">JuSlider new
	parameter: #cutoff;
	style: JuSliderStyle rotary;
	yourself
</code></pre>
<p>Range, default, step and unit come from the DSP. Preview is live. Export
produces an editor that is already wired to the processor's APVTS, with
automation, host gestures and preset recall working because they were never the
interface's business in the first place.</p>
<p>No parameter IDs typed twice, no attachment lifetimes to reason about, no
<code>NormalisableRange</code> to construct by hand.</p>
<hr>
<h2>Open questions</h2>
<p><strong>Should Faust style metadata pick the widget?</strong> <code>[style:knob]</code> is a statement
about the interface, and honouring it would give a usable default UI with no
work, which is what <code>faust2juce</code> already does. The risk is coupling the
interface's shape to the DSP's declarations, which is the coupling this project
exists to break. A reasonable middle: honour it as a default that any explicit
<code>style:</code> overrides.</p>
<p><strong>Should groups drive layout?</strong> <code>hgroup</code> and <code>vgroup</code> carry structure that maps
to <code>AudioProcessorParameterGroup</code> on the processor side. Whether they should
also produce a default visual arrangement is the same question as above, one
level up.</p>
<p><strong>Discrete parameters.</strong> <code>AudioParameterChoice</code> has no clean Faust counterpart
beyond an <code>nentry</code> with an integer step, and the string list has to come from
somewhere, probably metadata and probably needing a convention. This is a
Phausto-side question more than a JuBloc one.</p>
<p><strong>What happens to an unbound slider?</strong> A <code>JuSlider</code> with no <code>parameter:</code> is
legal in the preview and meaningless in a plugin. Either it emits as a plain
<code>Slider</code> with no attachment, or binding is required and the export fails loudly.
The second is probably right.</p></body></html>