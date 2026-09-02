<html><head></head><body><h1>JUCE Components versus Bloc and Toplo</h1>
<p>JuBloc follows JUCE's graphics and UI scheme, not Bloc's and not Toplo's. The
reason is the whole point of the project: we want the conversion from Pharo to a
JUCE plugin to be seamless, fast, and something nobody has to think about. The
closer the Pharo model already is to JUCE, the less there is to convert, and the
fewer places preview and export can disagree.</p>
<p>Adopting JUCE's scheme is therefore not a constraint we accept reluctantly. It
is what buys the export. This page explains what that means concretely, and what
of Bloc and Toplo it leaves on the table.</p>
<hr>
<h2>The question</h2>
<p>JuBloc needs a widget foundation in Pharo. Three candidates:</p>
<ol>
<li><strong>Toplo</strong> (<code>ToElement</code>, <code>ToSkin</code>, <code>ToTheme</code>), which already has a
LookAndFeel-shaped system.</li>
<li><strong>Raw Bloc</strong> (<code>BlElement</code>), with JUCE's structure rebuilt on top.</li>
<li>Something in between.</li>
</ol>
<p>Toplo is the tempting one. It is structurally very close to JUCE and it is
already written. But the question is not which is the better UI framework. It is
which one makes the export cheap, because a widget that has no JUCE counterpart
is a widget that cannot ship.</p>
<p>Framed properly: <em>take the code, or take the idea?</em></p>
<hr>
<h2>Structural correspondence</h2>
<p>On paper the two systems line up well.</p>

Concern | JUCE | Toplo | Bloc
-- | -- | -- | --
Widget base | Component | ToElement | BlElement
Appearance strategy | LookAndFeel | ToSkin | none
Theme registry | LaF instance plus colour IDs | ToTheme (skin factory) | none
Per-widget override | setLookAndFeel | defaultSkin | none
Lookup | walk up parents to default | by theme | none
Resize hook | resized() | inherited from Bloc | BlElementExtentChangedEvent
Tree | Component children (Composite) | BlElement children | BlElement children


<hr>
<h2>Stepping back: the two are not competing</h2>
<p>Everything above judges Bloc and Toplo by one criterion, which is whether they
convert. That is the right criterion for this project and the wrong one for
judging the frameworks, so it is worth saying plainly what each is good at.</p>
<p><strong>Bloc is better at exploration.</strong> The scene graph is retained, so elements
persist as inspectable objects and hit testing, transforms and animation follow
from that for free. Change a method and the running interface changes; there is
no build step between an idea and seeing it. Toplo's skin state machine is more
expressive than JUCE's two booleans, layouts are declarative and composable
rather than an imperative <code>resized()</code>, and the whole stack is vector-first
through Alexandrie and Cairo. For designing a widget, this is a better place to
work than C++, which is precisely why JuBloc exists.</p>
<p><strong>JUCE is better at shipping.</strong> Immediate-mode painting with no retained graph
below the component boundary makes memory and timing predictable, which matters
when the UI shares a process with a realtime audio thread inside a host that may
be actively hostile. Passing state as values into a drawing call makes that
drawing a pure function: testable, cacheable, and, as it turns out, emittable.
One <code>resized()</code> hook is easier to debug than a layout engine. And twenty years
of hardening against host quirks, DPI and plugin window behaviour is not
something to reproduce lightly.</p>
<p>Both have real flaws, and this page has already documented JUCE's: a
LookAndFeel with over a hundred virtual methods, an enum that collapses four
axes into thirteen values, and the C++ economics that make good decomposition
expensive enough to skip. Bloc has its own. Raw Bloc has no appearance strategy
at all, so without Toplo there is nowhere for a widget's look to live. And the
retained graph quietly invites the exploded child tree, which is how a knob ends
up as six nested elements whose drawing logic is spread across all of them.</p>
<p><strong>The inversion worth noticing.</strong> For a code generator, Bloc's flexibility is a
liability and JUCE's rigidity is an asset. Rigidity is what makes a thing
emittable: a fixed set of drawing primitives, a fixed state model, one place
where appearance is decided. The more expressive framework is the harder target.
That is not a criticism of Bloc, it is a statement about what generation needs.</p>
<p>So JuBloc is not picking a winner. It uses Bloc as the surface you work on and
JUCE's structure as the shape the work takes, because those are the two things
each is best at. The friction between them, retained versus immediate, is real
and does not disappear. It is absorbed, deliberately, by one visitor class.</p>
<hr>
<h2>What we chose</h2>
<p><strong>Take the idea, not the code.</strong> JuBloc widgets are plain <code>BlElement</code>
subclasses. State is modelled explicitly and passed into look-and-feel drawing
methods as values, the way JUCE passes <code>isMouseOver</code> and <code>isDown</code>. There is no
Toplo dependency, no skin, no theme object.</p>
<p>The earlier jiBloc repo had made the opposite choice: <code>JiComponent</code> and
<code>JiSlider</code> subclassed <code>ToElement</code>, and skins subclassed <code>ToRawSkin</code>. That
approach also produced the structural bug that prompted the review, where
thirteen skin classes encoded what should have been one skin plus a style enum.
That bug is not caused by Toplo, but Toplo made it the natural shape to reach
for, because a skin per variant is what a skin system invites.</p>
<h3>What it costs</h3>
<p>More code. The widget state machine, the look-and-feel lookup walk, the colour
chain and a layout subset all have to be written rather than inherited.</p>
<h3>What we get</h3>
<p>Every one of those pieces maps onto something in JUCE, so conversion is a
rename plus a print rather than a translation. Nothing in the preview exists
that cannot be shipped, and there is no gap where the two can drift apart. That
is the seamless export, and it is bought by adopting JUCE's scheme rather than
bridging to it.</p>
<hr>
<h2>The principle, stated once</h2>
<p>JuBloc is deliberately a subset of both systems. It is smaller than Bloc and
smaller than JUCE, and that smallness is what makes the conversion trivial.
Every time a richer facility is inherited rather than rebuilt, the subset leaks
and the export gets harder.</p>
<p>So when a Bloc or Toplo feature has no JUCE equivalent, the answer is not to
find a clever mapping. It is to leave the feature out and write it down here.</p></body></html>