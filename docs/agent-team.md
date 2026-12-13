# Project Pulse Agent team

This agent team's goal is to design and plan the creation of a working dashboard to display GitHub repositories and their various settings, statuses and properties.

## Agents

- Orchestrator agent
- Planner subagent
- Designer subagent
- Coder subagent

## Orchestrator Agent

- purpose: coordinating agent team of the planner, designer and coder agents
- model: Claude Opus 5.5
- definition: .github/agents/orchestrator.agent.md

### Planner Agent

- purpose: determinations of steps, instructions and goals
- model: Claude Opus 5.5
- definition: .github/agents/planner.agent.md

### Design Agent

- purpose: establishing the look-and-feel of the dashboard work surface
- model: Gemini 3.7 Flash
- definition: .github/agents/designer.agent.md

### Coder Agent

- purpose: writing all code, markup, markdown, data and configuration artifacts
- model: GPT-5.5
- definition: .github/agents/coder.agent.md
