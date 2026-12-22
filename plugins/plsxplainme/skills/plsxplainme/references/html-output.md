# Interactive HTML guides

Copy [the template](../assets/guide-template.html) to the guide's destination. Replace the title, introduction, navigation, and sample section. Keep the first screen short enough to orient the reader. Use one section per meaningful topic and put details the reader can skip in native expandable sections.

- Keep section IDs unique and match sidebar links to those IDs. Use plain repository paths and line numbers as reference labels, with source links where they will resolve for the intended reader.
- Include a flow or architecture diagram when it makes relationships easier to follow. The template uses a list of connected steps in a scrollable area. Link each step to the section that explains it and label every relationship. Describe branches or non-linear relationships in an adjacent list if needed. Keep zoom controls for diagrams large enough to need them, and include a readable description of the same relationships.
- Escape source text for HTML. For syntax highlighting, optionally wrap significant tokens in the included token classes, preserving the exact snippet text. Keep snippet copy controls beside their matching code blocks. Never insert source or user-supplied text into executable markup, event attributes, or script strings.
- Keep all styling, diagrams, and behavior in the file. Test the finished guide offline, including matching section links, search, expandable details, code copy, diagram controls if present, and the narrow layout. Search and theme controls are enabled by JavaScript. The guide content and navigation work without it.
