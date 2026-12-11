# Halcyon Air Data Agent: Code Guide

## How a question flows
The browser sends the question to `/api/chat`. The agent then **plans** (writes a structured step list),
**acts** (a ReAct loop that calls tools until it can answer), gets **judged** (a second LLM call checks
every claim against the tool results), and returns the **answer** with a full trace.

## Files

### app/main.py
The FastAPI web server with 3 endpoints: `/` serves the chat page, `/api/health` checks the server is
alive, and `/api/chat` runs the agent graph and returns the answer, plan, tool calls, verdict and trace.
Errors are caught and shown in the chat instead of crashing.

### app/graph.py
The agent as a small graph of 4 nodes sharing one `AgentState`:
- **plan**: the LLM fills in a `Plan` (structured output) before touching data.
- **act**: the ReAct loop. Each round the LLM either requests tools (we run them and append the results
  to the conversation) or answers in plain text. It's capped at 6 rounds so it can never loop forever.
- **judge**: LLM-as-a-judge returns a `Verdict`. If the answer isn't grounded, it sends the agent back
  to `act` once (`MAX_REVISIONS = 1`).
- **answer**: copies the draft into the final answer.

### app/tools.py
The 5 tools the LLM can call: `list_tables`, `describe_table`, `read_rows`, `compute` and
`predict_sentiment`. `run_tool` validates the LLM's arguments with Pydantic and returns errors as data
so the agent never crashes. `compute` exists because LLMs are unreliable at arithmetic: the model only
*describes* the calculation (derive → group_by → aggregate) and Python does it deterministically.

### app/llm.py
The only file that talks to the LLM API (`respond` for tool-calling turns, `parse` for structured
output). I pointed the OpenAI SDK at OpenRouter by changing `base_url` and the API key. That works
because OpenRouter's API is OpenAI-compatible.

### app/schemas.py
Pydantic models for every data shape: tool arguments (e.g. `Filter`, `ComputeArgs`), LLM outputs
(`Plan`, `Verdict`) and the shared `AgentState`. If the LLM sends bad data, Pydantic rejects it with a
clear error instead of letting it flow deeper.

### app/predict.py
Labels passenger comments POSITIVE/NEGATIVE using a DistilBERT model through the Hugging Face Inference
API. With no `HF_TOKEN`, or if the call fails, it falls back to an offline keyword model and reports
`model_source = "fallback"` so you always know which model produced the numbers.

### app/static/index.html
The chat page. Users type a question and see the answer, plus a "How I got this answer" panel showing
the plan, every tool call and the judge's verdict.

## What I'd improve next
- Tighten the judge prompt: it accepted "there were no March 2025 flights" when the truth is the data
  only covers September 2026.
- Deploy it (e.g. Render) and add an eval set of questions with known answers to measure accuracy.