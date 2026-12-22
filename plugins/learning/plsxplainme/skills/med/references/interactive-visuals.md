# Interactive visuals

Choose the interaction that teaches the relationship:

| Topic | Component |
| --- | --- |
| Anatomy or image interpretation | Labeled schematic with selectable regions and a visible legend |
| Physiology or disease mechanism | Stepper showing cause, change and consequence |
| Variables affecting an outcome | Slider or toggle with a clearly stated model and units |
| Similar conditions | Side by side comparison with selectable findings |
| Recall | Reveal or one question with feedback after the attempt |

Use the host's supported UI renderer if available. A2UI style components require a compatible host; do not assume one exists or emit an unsupported schema. Otherwise use the [offline template](../assets/visual-template.html) as a starting point for a standalone HTML file. Provide the file link and a short explanation in chat. If files cannot be created, use a text diagram and conversational steps.

Adapt the template's content and controls to the topic. Keep one learning objective per component. Use native keyboard controls, visible labels, readable contrast and a text equivalent. For sliders, show the current value and explain assumptions and limits; never simulate patient specific advice. For image hotspots, retain the original image and label only what is supported. Keep sources near the visual and distinguish schematic from observed evidence.

Keep HTML self contained. Insert supplied text as text, never executable markup. Respect the learner's language and direction. Keep answers hidden until an attempt when using recall. Avoid storing or transmitting patient data.
