---
name: how
description: "Explain how a piece of code or a system works: its parts, the path a request or action takes at runtime, and where new code belongs. Use for 'how does X work', walkthroughs before a change, or 'where should this go'."
---

# How

## Steps

1. Identify the entry point: the file, function, route, or command where the behavior starts.
2. Follow the path forward, noting each part that handles data, makes a decision, or talks to storage or a network.
3. Describe the data as it moves: what comes in, what changes, what comes out.
4. Note ownership: which module or layer is responsible for each decision.
5. Explain in plain language, from the big picture to the details. Use a short list or a simple diagram when it helps.
6. If the user is about to change something, say where the change fits and what nearby parts it touches.

Cite files and line ranges for key claims. Use `why` when the question is about the reason behind a design.
