## The five slider styles

| Pharo | JUCE style | Preview size |
|---|---|---|
| `JuSlider linearHorizontal` | `Slider::LinearHorizontal` | 200 x 24 |
| `JuSlider linearVertical` | `Slider::LinearVertical` | 24 x 200 |
| `JuSlider linearBar` | `Slider::LinearBar` | 200 x 24 |
| `JuSlider linearBarVertical` | `Slider::LinearBarVertical` | 24 x 200 |
| `JuSlider rotaryHorizontalVerticalDrag` | `Slider::RotaryHorizontalVerticalDrag` | 80 x 80 |

None of them has a text box yet (`Slider::NoTextBox`). A `juce::Slider` starts at 0 x 0 and its parent sizes it, so the preview sizes only give each style a usable shape.

```smalltalk
JuSlider rotaryHorizontalVerticalDrag openInSpace
```

Linear sliders and bars jump to the mouse, as JUCE's do by default. The knob drags relatively: right and up both increase the value, over 250 pixels for the whole range.

## Poking a slider while it is open

Evaluate the first two lines, then the others one at a time. Leave `slider` undeclared, so the Playground keeps it between evaluations.

```smalltalk
slider := JuSlider linearHorizontal.
slider openInSpace.
slider onValueChange: [ slider value traceCr ].
slider value: 7.5.
slider range: (JuNormalisableRange start: 0 end: 1 interval: 0.1).
slider setColour: #sliderThumb to: Color orange.
slider lookAndFeel: (JuLookAndFeelV4 colourScheme: JuColourScheme light).
slider lookAndFeel: nil
```

- `traceCr` prints each new value to the Transcript.
- `lookAndFeel: nil` goes back to the inherited default.
- The colour schemes are JUCE's four: `dark`, `midnight`, `grey` and `light`.

## Several sliders in one window

The container is a `JuComponent`: in JUCE terms, the plugin editor. Its background is the colour JUCE editors fill with (`ResizableWindow::backgroundColourId`), and a look and feel set on it restyles every slider inside:

```smalltalk
editor lookAndFeel: (JuLookAndFeelV4 colourScheme: JuColourScheme light)
```

### A row

```smalltalk
| editor |
editor := JuComponent new.
editor
	layout: (BlLinearLayout horizontal
		cellSpacing: 20;
		alignCenter;
		yourself);
	padding: (BlInsets all: 20);
	constraintsDo: [ :c |
		c horizontal fitContent.
		c vertical fitContent ];
	background: (editor findColour: #resizableWindowBackground);
	addChildren: {
		JuSlider linearHorizontal.
		JuSlider linearVertical.
		JuSlider rotaryHorizontalVerticalDrag }.
editor openInSpace
```

Each slider keeps its own size, `fitContent` sizes the editor around them, and `alignCenter` centres the short ones on the tall vertical fader.

### A ring of knobs that fans open

Eight knobs sit on a circle around a vertical fader. Drag the fader and the knobs open like a fan: knob `i` follows `i / 8` of the fader.

```smalltalk
| panel fader knobs |
panel := JuComponent new extent: 400 @ 400; yourself.
panel background: (panel findColour: #resizableWindowBackground).
knobs := (1 to: 8) collect: [ :i |
	| angle |
	angle := (i - 1) * Float twoPi / 8.
	JuSlider rotaryHorizontalVerticalDrag
		position: (200 @ 200) + ((angle cos @ angle sin) * 140) - (40 @ 40);
		yourself ].
fader := JuSlider linearVertical position: 188 @ 100; yourself.
fader onValueChange: [ knobs doWithIndex: [ :knob :i | knob value: fader value * i / 8 ] ].
panel addChildren: knobs; addChild: fader.
panel openInSpace
```

### A mixing desk

Eight channel strips, each a knob above a fader.

```smalltalk
| desk |
desk := JuComponent new
	layout: (BlLinearLayout horizontal cellSpacing: 10; yourself);
	padding: (BlInsets all: 20);
	constraintsDo: [ :c | c horizontal fitContent. c vertical fitContent ];
	yourself.
desk background: (desk findColour: #resizableWindowBackground).
8 timesRepeat: [
	desk addChild: (JuComponent new
		layout: (BlLinearLayout vertical cellSpacing: 10; alignCenter; yourself);
		constraintsDo: [ :c | c horizontal fitContent. c vertical fitContent ];
		addChildren: { JuSlider rotaryHorizontalVerticalDrag . JuSlider linearVertical };
		yourself) ].
desk openInSpace
```

Each strip is a `JuComponent` of its own, as it would be in JUCE: one `ChannelStrip` component per column.

### A rainbow grid

Sixteen knobs in a 4 x 4 grid, each with its own colours and a value from 0 to 10.

```smalltalk
| grid |
grid := JuComponent new
	layout: (BlGridLayout new columnCount: 4; cellSpacing: 10; yourself);
	padding: (BlInsets all: 20);
	constraintsDo: [ :c | c horizontal fitContent. c vertical fitContent ];
	yourself.
grid background: (grid findColour: #resizableWindowBackground).
0 to: 15 do: [ :i |
	grid addChild: (JuSlider rotaryHorizontalVerticalDrag
		setColour: #sliderThumb to: (Color h: i * 22.5 s: 0.8 v: 1.0);
		setColour: #rotarySliderFill to: (Color h: i * 22.5 s: 0.8 v: 0.5);
		value: i * 10 / 15;
		yourself) ].
grid openInSpace
```

## What will reach the plugin

The panel export is planned (roadmap, phase 2). Here is how these examples will map:

- **Layouts.** Bloc's layouts have no direct JUCE counterpart: JUCE positions components with `setBounds` in `resized()`, or with `FlexBox` and `Grid`. They don't need one, because the export reads each component's measured bounds after `forceLayout` and writes them as `setBounds`. The ring is the closest to JUCE: a plain `BlElement` positions its children absolutely, which is exactly what `setBounds` does.
- **Colours** set with `setColour:to:` become `setColour` calls, so the rainbow grid survives the export.
- **Nested `JuComponent`s**, such as the desk's strips, become child components.
- **`onValueChange:` wiring** between sliders is preview only. In a plugin, each slider is attached to its own parameter.
