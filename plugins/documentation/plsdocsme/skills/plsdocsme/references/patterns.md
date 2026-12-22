# Document patterns

Choose the smallest set of pages and sections that serves the agreed reader goal. Treat these as starting points. For a longer set, give readers a starting page, reading order, and links to details.

| Reader's goal | Shape | Information to consider |
| --- | --- | --- |
| Run a first working example | Quickstart or tutorial | Prerequisites, prepared inputs, steps, checkpoints, expected result, next step. |
| Complete a real task | How-to or integration guide | Scope and responsibilities, access and setup, numbered steps, one end-to-end example, validation, failure handling. |
| Look up a contract | API, CLI, or SDK reference | Version, operation or method, authentication where applicable, input and output types, required fields, defaults, example, errors. Derive details from the contract or implementation. |
| Understand a system or decision | Architecture guide or decision record | Context, components and ownership, one main flow, constraints, trade-offs, and current status. A decision record can focus on one decision and its consequences. |
| Evaluate or specify behavior | Product spec or use cases | Goal, scope, actors, rules, main and alternate scenarios, outcomes, acceptance criteria, open decisions. Distinguish shipped behavior from proposed requirements. |
| Diagnose or recover | Troubleshooting guide or runbook | Symptoms and signals, access and prerequisites, diagnosis, safe mitigation or rollback, verification, escalation. |

## Flows and visuals

| Reader's question | Representation |
| --- | --- |
| What is the path, and where can it branch? | Flowchart. Label the trigger, decisions, branch conditions, and outcomes. |
| Who sends what, and in what order? | Sequence diagram. Show actors or services, calls and returns, and material failure, retry, or asynchronous branches. |
| What does a person do in this scenario? | User flow or use case. Show the actor and goal, trigger and preconditions, main steps, alternate or failure outcomes, and end state. |
| Where does ownership change? | System context or container diagram. Show the scope, neighboring systems, labeled connections, and responsibilities at one level of detail. |
| What changes an entity's status? | State diagram or transition table. Include the event or guard and resulting state. |
| What fields or options differ? | Table. Use consistent columns and include units, requiredness, or defaults where relevant. |

For a service integration, both an overview flowchart and a sequence diagram can be useful. The first helps readers orient themselves. The second explains the request and response details. Connect them with shared actor names and one concrete example. Place request parameters and responses in prose or a table when a sequence diagram would be crowded.

Use the target platform's diagram format. Prefer maintainable source such as Mermaid where supported and keep it editable. Add a concise title and a nearby text equivalent for meaningful relationships and outcomes. Use accessible labels and avoid color-only distinctions. For static output, render and inspect the diagram or include the text equivalent if rendering is unavailable. Keep screens authentic or clearly marked as illustrative and remove sensitive content.
