# A19 – AI Agents and Tool Calling

**Student ID:** 74091
**Author:** Mark Munyawarara (sole author)
**Course:** Team Project IT, Technical Presentation
**Track:** Basic (theoretical presentation, grade 3.0), approved for solo work
**Duration:** 40 minutes

## Overview

This presentation explains how a language model moves from generating text to triggering real software actions. It covers the limits of standalone LLMs, the agent loop, the ReAct reasoning pattern, JSON Schema tool definitions, the message flow of a tool call, parallel calls, error handling, architecture choices, security and evaluation.

## Presentation Structure

|Section|Slides|Time|
|-|-|-|
|Introduction and learning objectives|2–4|5 min|
|Main technology and theory|5–16|20 min|
|Architecture and design choices|17–21|10 min|
|Testing, summary, references and questions|22–25|5 min|

## Slide List

1. Title
2. Roadmap (40 minutes)
3. Why plain LLMs are not enough
4. Learning objectives
5. What is an AI agent?
6. Core components of an agentic system
7. Plain LLM vs workflow vs agent
8. Reasoning paradigms
9. Inside the ReAct loop: example
10. How tool calling works
11. Anatomy of a tool definition
12. Example: declaring a tool
13. Example: message trace
14. Parallel tool calls and correlation IDs
15. Error handling and validation
16. Architecture diagram
17. Single-agent vs multi-agent design
18. Deterministic workflow or open agent?
19. Model Context Protocol (MCP)
20. Security: prompt injection and least privilege
21. Cost, latency and reliability
22. Testing and evaluating agents
23. Summary
24. References
25. Questions

## Key Concepts

* **Agent:** an LLM that chooses the next step at runtime and calls tools in a loop until a goal is met or a limit is reached.
* **Tool calling:** the model produces a structured JSON request; the host validates it, runs the real function and returns the result with role `tool`.
* **ReAct:** the model alternates Thought, Action and Observation, grounding each answer in real results.
* **JSON Schema:** describes each tool's name, description, parameters and required fields, with `additionalProperties: false` to reject extra fields.
* **Correlation IDs:** each tool request has a unique ID, so results match the right call, even in parallel.
* **Guardrails:** argument validation, iteration caps, timeouts, least-privilege permissions and human approval for irreversible actions.

## Diagrams

* `agent-loop-architecture.svg`: architecture diagram (slide 16)
* `tool-calling-sequence.svg`: end-to-end tool-calling sequence diagram (slide 13)

## Files

* `A19-AI-Agents-and-Tool-Calling-74091.pptx`: the 25-slide presentation with speaker notes
* `README.md`: this file
* `agent-loop-architecture.svg` and `tool-calling-sequence.svg`: diagrams

## Links

* GitHub repository: https://github.com/vistula-team-project-74091/Technical-Presentation
* YouTube recording (unlisted): https://youtu.be/LtOYO3Z35cI
* PowerPoint presentation: https://github.com/vistula-team-project-74091/Technical-Presentation/blob/main/A19-AI-Agents-and-Tool-Calling-74091.pptx

These three links are also submitted individually in Platon.

## References

* Yao, S. et al. (2022). ReAct: Synergizing Reasoning and Acting in Language Models. arXiv:2210.03629. \[add URL]
* Wei, J. et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. arXiv:2201.11903. \[add URL]
* Russell, S. and Norvig, P. Artificial Intelligence: A Modern Approach. \[add edition and publisher]
* Anthropic (2024). Building Effective Agents. \[add URL, anthropic.com/engineering]
* Model Context Protocol documentation. https://modelcontextprotocol.io
* JSON Schema specification. https://json-schema.org

