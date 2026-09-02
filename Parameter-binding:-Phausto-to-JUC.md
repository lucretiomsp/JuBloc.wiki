<html><head></head><body><h1>Parameter binding: Phausto to JUCE</h1>
<p><strong>Status:</strong> design exploration. Nothing here is built.</p>
<p>This is the joint between the two halves of the project. Phausto owns the DSP,
JuBloc owns the interface, and a parameter is what connects them. It is also the
place where the Pharo side and the JUCE side are least alike, which is why it
needs its own page.</p>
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
write and read the value tree, so presets and session recall work. Free once
the APVTS exists, but only then.</li>
<li><strong>Automation gestures.</strong> <code>beginChangeGesture</code> and <code>endChangeGesture</code> around a
drag, so the host records automation correctly. The attachment does this for
you, which is one of the better reasons to use it.</li>
</ol>
<p>Two threads are involved throughout. The editor runs on the message thread, the
processor on the audio thread, and the host may change a parameter from either.</p>
<hr>
<h2>Why a callback cannot be the model</h2>
<p><code>onChange: [ :aValue | ... ]</code> is a block. A block is opaque to the emitter:
there is nothing to inspect and nothing to print. Even if the block were walked
as an AST, its body would be arbitrary Pharo, and translating arbitrary Pharo to
C++ is the compiler this project is explicitly not writing.</p>
<p>More importantly, a callback models the wrong thing. It captures <em>what happens
when the slider moves</em>, when what JUCE needs to know is <em>what parameter this
slider controls</em>. Those are different statements. The first is behaviour and
does not emit. The second is a declaration and emits cleanly into four separate
places in the generated project.</p>
<p>So the binding has to be a <strong>declarative object</strong>, not a block.</p>
<hr>
<h2>Proposal: <code>JuParameter</code></h2>
<p>A value object holding exactly what Faust declares and what JUCE requires.</p>
<pre><code class="language-smalltalk">Object &lt;&lt; #JuParameter
	slots: { #id . #name . #range . #defaultValue . #unit . #value . #subscribers };
	tag: 'Parameter';
	package: 'JuBloc'

Object &lt;&lt; #JuParameterRange
	slots: { #minimum . #maximum . #step . #skew };
	tag: 'Parameter';
	package: 'JuBloc'
</code></pre>
<p><code>JuParameterRange</code> mirrors <code>NormalisableRange&lt;float&gt;</code> deliberately, including
<code>convertTo0to1:</code>, <code>convertFrom0to1:</code> and <code>snapToLegalValue:</code>. Those three methods
exist on both sides, so they emit as a constructor call rather than as
arithmetic.</p>
<p><code>id</code> is explicit and never derived from the label. JUCE parameter IDs must stay
stable across versions or saved presets break, and Faust labels are exactly the
kind of thing that gets reworded.</p>
<h3>Attaching it</h3>
<pre><code class="language-smalltalk">slider parameter: cutoffParameter
</code></pre>
<p>not</p>
<pre><code class="language-smalltalk">slider onChange: [ :v | dsp setValue: v forParam: 'cutoff' ]
</code></pre>
<p><code>parameter:</code> builds a <code>JuParameterAttachment</code> internally and holds it. The
attachment is an Observer in both directions: the slider's drag handler writes
through it, and a change to the parameter from anywhere else updates the slider.</p>
<p>Making the attachment an explicit object rather than a plain reference is the
JUCE-mappable choice, and it is worth the extra class for two reasons. It emits
1:1 onto <code>SliderAttachment</code>, and it carries the lifetime constraint the emitter
must respect when ordering member declarations in the editor header.</p>
<hr>
<h2>Faust to JuBloc to JUCE</h2>
<p>The correspondence is closer than expected. Faust already declares everything
JUCE asks for.</p>

Faust | JuBloc | JUCE
-- | -- | --
hslider("cutoff", 1000, 20, 20000, 1) | JuParameter with a JuParameterRange | AudioParameterFloat with NormalisableRange<float> (20, 20000, 1), default 1000
nentry(...) | same, with step | AudioParameterFloat with interval, or AudioParameterInt
checkbox("bypass") | JuParameter boolean | AudioParameterBool
[unit:Hz] | unit | parameter label
[scale:log] | skew | NormalisableRange >> setSkewForCentre
[style:knob] | JuSliderStyle rotary | style is the editor's business, not the parameter's
[hidden] | not exposed | no parameter created
hgroup("filter", ...) | JuParameterGroup | AudioProcessorParameterGroup
vbargraph("level", 0, 1) | see below | not a parameter


<p>These are all handled by emitting a fixed, known-good pattern rather than by
modelling them. That is the right trade, but it means the generated project has
correctness properties the preview cannot demonstrate, and those need testing on
the C++ side.</p>
<hr>
<h2>Open questions</h2>
<p><strong>Who owns the parameter list?</strong> Faust already declares every parameter, so
harvesting them by walking the Phausto DSP's UI is possible and avoids declaring
the same thing twice. The alternative is declaring parameters in Pharo and
generating the Faust code from them. Harvesting is less work and keeps Faust as
the source of truth for the DSP, which seems right, but it means the UI cannot
introduce a control the DSP does not already have.</p>
<p><strong>Does <code>JuParameter</code> also drive layout?</strong> Faust's <code>hgroup</code> and <code>vgroup</code> carry
structure that maps to both <code>AudioProcessorParameterGroup</code> and to a visual
arrangement. Using them for both would give a default UI for free, which is what
<code>faust2juce</code> already does. The risk is coupling the interface's structure to the
DSP's, which is the thing this project exists to break.</p>
<p><strong>Discrete parameters.</strong> <code>AudioParameterChoice</code> has no clean Faust counterpart
beyond an <code>nentry</code> with an integer step, and the string list has to come from
somewhere. Probably Faust metadata, probably needing a convention.</p></body></html>