<html><head></head><body><h1>JuBloc: Architecture and Implementation Notes</h1>
<p><strong>Status:</strong> Phase 0 spike, linear slider only.
<strong>Package:</strong> <code>JuBloc</code>
<strong>Repo:</strong> <code>lucretiomsp/jiBloc</code></p>
<hr>
<h2>Objective: a plugin without leaving the image</h2>
<p>The end goal is a three-step workflow that never leaves Pharo:</p>
<ol>
<li><strong>Write the DSP in Phausto.</strong> Faust code, live, in the image.</li>
<li><strong>Build the interface in Bloc</strong>, from JuBloc widgets, previewed live against
the running DSP.</li>
<li><strong>Export a JUCE plugin project.</strong> A <code>PluginProcessor</code> wrapping the
Faust-generated C++, a <code>PluginEditor</code> built from the JuBloc element tree, and
a <code>LookAndFeel</code> subclass emitted from the JuBloc look-and-feel.</li>
</ol>
<h3>What is missing today</h3>
<p><code>faust2juce</code> already produces a working plugin, and Faust's <code>UI</code> class hierarchy
(<code>JuceUI</code>, <code>QTUI</code>, <code>GTKUI</code>, <code>APIUI</code>) already retargets one DSP description to
several toolkits. But those backends generate the interface from the Faust UI
declarations alone, so every plugin gets the same generic stack of sliders. To
ship a designed interface you leave the image, open Projucer and write C++ by
hand. From that point the Pharo prototype and the shipped plugin are two
artifacts that drift apart, and only one of them is live.</p>
<p>JuBloc closes that gap by making appearance part of the model. The interface
designed and previewed in Pharo is the interface that ships, because both come
from the same <code>drawLinearSlider</code>.</p>
<h3>Division of labour</h3>
<p>Phausto owns the DSP. JuBloc owns the interface. The joint between them is
parameter binding, and it is not designed yet.</p>
<p>A Faust declaration such as <code>hslider("cutoff", 1000, 20, 20000, 1)</code> carries a
label, a default, a range and a step. A <code>JuSlider</code> needs exactly those four. In
the emitted plugin the same binding has to become an
<code>AudioProcessorValueTreeState</code> attachment. Designing that binding is what turns
two working halves into one workflow, and it is the first task after the drawing
model is proven.</p>
<h3>Where this document stops</h3>
<p>Everything below describes the drawing model, which is Phase 0 and partially
built. Nothing about DSP integration, parameter binding, plugin scaffolding or
the emitter itself exists yet.</p>
<hr>
<h2>What this is</h2>
<p>JuBloc is a Pharo/Bloc widget library shaped after JUCE's component and
LookAndFeel architecture. The goal is not a Bloc widget set that happens to look
like JUCE. It is a single widget model with two consumers:</p>
<ul>
<li>an <strong>interpreter</strong>, which renders the model live in Bloc;</li>
<li>a <strong>model-to-text transformation</strong>, which emits compilable JUCE C++.</li>
</ul>
<p>In model-driven engineering terms JuBloc is a UI metamodel with two backends.
It is not a transpiler: no C++ is ever parsed, and no Pharo AST is translated.
The widget definition <em>is</em> the model, authored directly in Pharo.</p>
<p>The load-bearing property of the whole design: <strong>a drawing method must not know
which consumer it is serving.</strong> Everything below follows from that.</p>
<hr>
<h2>Design position</h2>
<h3>One skin, several axes</h3>
<p>JUCE's <code>LookAndFeel</code> separates <em>what is drawn</em> from <em>how it looks</em>. That
separation is the organizing principle here.</p>
<p>The existing jiBloc repo got this wrong: slider style and theme were collapsed
into one axis, producing 13 skin classes where the correct shape is one skin
plus a style enum. CoypuIDE has the same problem at larger scale: 23
slider-family classes, roughly 520 methods, representing exactly two actual
drawings (<code>drawRotarySlider</code> and <code>drawLinearSlider</code>) with three parallel
copy-paste forks of each. Ten of its knob subclasses differ only by colour
palette and collapse cleanly into colour scheme instances.</p>
<p>JuBloc does not repeat this. One look-and-feel draws; style and palette are
separate, composed axes.</p>
<h3>JUCE's SliderStyle enum, decomposed</h3>
<p><code>Slider::SliderStyle</code> has 13 values. They are not one axis:</p>

Family | Values | Axes involved
-- | -- | --
Linear | 8 | orientation (2) x variant (plain, bar, two-value, three-value)
Rotary | 4 | one shape x drag mode (circular, horizontal, vertical, both)
IncDecButtons | 1 | not a shape at all: two child buttons, no track, no thumb


<p>The rule: a method returning a scalar or a font is fine, since it emits as a C++
expression. A method returning a <code>Component</code> is forbidden, since the emitter
would have to generate object construction.</p>
<p><code>getSliderLayout</code> is different from the other five and should not be lumped with
them mentally. It returns a <code>SliderLayout</code> struct of two rectangles, not a
component, so it is emittable. It is deferred, not excluded on principle.</p>
<p>The text box is a child <code>BlTextElement</code> on <code>JuSlider</code>. In JUCE it is a <code>Label</code>
built by <code>createSliderTextBox</code>, outside the drawing recorder, so it has no
emission path in v1.</p>
<hr>
<h2>Open questions</h2>
<p><strong>Drag behaviour.</strong> JUCE-faithful style conditionals inside <code>JuSlider</code>, versus
an orthogonal <code>JuSliderDragMode</code> strategy. The enum decomposition above argues
for the strategy: drag mode is already an independent axis in JUCE's own enum,
visible in the four rotary variants.</p>
<p><strong>Instance versus class emission.</strong> Instance emission generates a straight-line
body per slider actually used, keeping the polymorphic design and resolving it
away before the C++. Class emission keeps the conditionals in the model and
emits a reusable <code>drawLinearSlider</code> handling all styles, at the cost of writing
the JUCE-shaped flat body with its duplication. Instance emission is sufficient
for a generated plugin whose sliders are known at generation time. Class
emission is needed only to ship a reusable <code>JuLookAndFeel.cpp</code> for others to
subclass.</p>
<p>Note that the generated C++ lives under JUCE's constraints even though the Pharo
does not. Instance emission is what makes the polymorphism dissolve before it
reaches the plugin, rather than shipping the virtual calls JUCE was right to
avoid.</p>
<p><strong>Emission metadata.</strong> A <code>&lt;juceSignature:&gt;</code> pragma carrying the C++ types was
considered and dropped. With symbolic arguments a <code>JuParamRef</code> already knows its
own C++ name, so the earlier binding-table pragma became redundant. The
remaining case for a signature pragma is table-driven emission, which is not
worth it at six methods, where one small hand-written emit method per drawing is
more debuggable. Revisit past roughly fifteen.</p>
<hr>
<h2>Related work</h2>
<ul>
<li>Verhaeghe, Etien, Anquetil, Seriai, Deruelle, Ducasse, Derras. <em>GUI migration
using MDE from GWT to Angular 6: an industrial case study.</em> SANER 2019.
Same lab, opposite direction: they recover a GUI model from legacy code and
regenerate. Their metamodel is Page / Widget (Composite) / Attribute / Action,
with a Visitor exporter. Two things transfer directly (Composite for the tree,
Visitor for export) and one should not: their untyped <code>Attribute</code> bag is a
reverse-engineering compromise for not knowing the widget's real API. JuBloc
knows JUCE's API and uses typed accessors.</li>
<li>Verhaeghe. <em>Modeling and Migration of Software Architectures.</em> PhD thesis,
Inria Lille, 2021. The long version, with the GUI metamodel and exporter.</li>
<li>Calvary, Coutaz, Thevenin, Limbourg, Bouillon, Vanderdonckt. <em>A unifying
reference framework for multi-target user interfaces.</em> Interacting with
Computers 15(3), 2003. CAMELEON. Its four levels map onto JuBloc closely:
<code>JuComponent</code> is the concrete UI, Bloc render and JUCE C++ are two final UIs.</li>
<li>Vanderdonckt. <em>Model-Driven Engineering of User Interfaces: Promises,
Successes, and Failures.</em> ROCHI 2008. Why model-based UI development largely
failed: generated interfaces looked generic. This is the argument for putting
appearance inside the model rather than delegating it to the target toolkit.</li>
<li>Parr. <em>Enforcing strict model-view separation in template engines.</em> WWW 2004.
The emitter must not compute.</li>
<li>Czarnecki, Helsen. <em>Feature-based survey of model transformation approaches.</em>
IBM Systems Journal 45(3), 2006. Places this work as a visitor-based
generator.</li>
</ul>
<h3>Position</h3>
<p>Faust's <code>UI</code> backends and the MBUID literature above share one property: both
model <em>structure</em> and delegate appearance to the target toolkit, whether through
native widgets or CSS. That is exactly where Verhaeghe et al. report their
failures: the pages that broke, broke visually.</p>
<p>JuBloc's difference is that appearance is part of the model. <code>drawLinearSlider</code>
is authored once and consumed twice. No prior work found generates a
<code>LookAndFeel</code> implementation rather than widget structure.</p>
<p>One further asymmetry worth stating in any writeup: extraction-based approaches
have an inherent recall problem (93% of widgets modelled, in the SANER paper).
Forward generation from a constrained authoring subset has none, because the
source language <em>is</em> the metamodel. Nothing can exist that cannot be modelled.</p></body></html>