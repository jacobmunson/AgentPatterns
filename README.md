# Agentic Patterns Lab

An interactive web application showcasing the **top 5 AI agent workflow patterns** in action. Inspired by the ByteByteGo article: [Top AI Agentic Workflow Patterns](https://blog.bytebytego.com/p/top-ai-agentic-workflow-patterns).

This project demonstrates how iterative reasoning, self-reflection, tool chaining, strategic planning, and agent cooperation produce quality, reliable outputs compared to simple single-turn prompts.

## Abstract
*As Generative AI moves beyond single-turn conversational chatbots, "Agentic Workflows" have emerged as a standard architecture for building reliable, autonomous systems. This project covers five core patterns in that space—Reflection, Tool Use, ReAct, Planning, and Multi-Agent Collaboration—through working simulations and live LLM API execution.*

---

## Key Features

1. **Reflection**: An agent critiques its first draft and outputs a revised version. Shows an inline diff-highlight of the changes.
2. **Tool Use**: Evaluates a prompt, identifies required tools (Web Search, Calculator, User Lookup, Weather API), executes them, and feeds the responses back to synthesize a final answer.
3. **Reason and Act (ReAct)**: Interleaves `Thought ➔ Action ➔ Observation` loops, illustrating how the agent navigates questions step-by-step.
4. **Planning**: Decomposes a complex task into discrete subtasks, displays a roadmap, and executes them sequentially.
5. **Multi-Agent**: Models a collaborative agent team, demonstrating message routing between a **Coordinator/Orchestrator**, a **Researcher**, a **Writer**, and a **Critic**.

---

## Execution Modes

### 1. Simulation Mode (Default)
No API keys or server setups are required. Click **Run** on any pattern to inspect preloaded traces of the workflows.

### 2. Live Mode (Ollama & Cerebras)
Configure LLM API calls in the settings panel:
- **Ollama**: Connect to a local or hosted Ollama instance (OpenAI-compatible `/v1/chat/completions` route) with custom endpoints and model configurations.
- **Cerebras**: Connect to the Cerebras API endpoint (`https://api.cerebras.ai/v1`) using your API key.

---

## How to Run Locally

Since this project uses pure static files without heavy Node.js dependencies, you can run it instantly using Python's built-in web server:

1. Open your terminal in the workspace directory.
2. Run the HTTP server command:
   ```bash
   python3 -m http.server 8000
   ```
3. Open your browser and navigate to:
   ```
   http://localhost:8000
   ```
