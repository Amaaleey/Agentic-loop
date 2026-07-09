# AgenticLoop

A minimal demonstration of an **agentic loop** — an LLM that plans its own steps using a todo-list tool, executes them one at a time, and keeps working autonomously until the task is solved, with no human in the loop.

Rather than asking the model for a single-shot answer, this project gives it a small set of function tools to **plan, track, and check off its own steps**, then lets it call those tools repeatedly until it decides it's done.

## Why this matters

Most LLM calls are one-shot: prompt in, answer out. An **agentic loop** is different — the model is given tools that let it break a problem into steps, track its own progress, and iterate until the task is actually complete. This is the same underlying pattern used in more complex agent frameworks, just stripped down to its simplest possible form: a todo list.

## How it works

```
User message
     │
     ▼
System prompt instructs the model to:
  1. Create a plan using create_todos
  2. Work through each step
  3. Mark each step complete using mark_complete
  4. Reply only once everything is done
     │
     ▼
   Agent loop (loop())
     │
     ├─▶ Model calls create_todos  ──▶ todo list is populated
     ├─▶ Model calls mark_complete ──▶ step marked done, notes logged
     ├─▶ ...repeats until no more tool calls...
     ▼
Final answer printed to console
```

### Components

- **`todos` / `completed`** — simple in-memory lists tracking task descriptions and their completion state.
- **`create_todo(descriptions)`** — adds one or more steps to the todo list.
- **`mark_complete(index, completion_notes)`** — marks a step done and records a note on how it was completed.
- **`get_todo_report()`** — renders the current state of the list (completed items shown with strikethrough) using [`rich`](https://github.com/Textualize/rich) console markup.
- **`handle_tool_calls(tool_calls)`** — dispatches each tool call from the model to the matching Python function via `globals()`.
- **`loop(messages)`** — the core agentic loop: keeps calling the OpenAI API and executing any requested tool calls until the model stops calling tools and returns a final answer.

## Example run

**Prompt:**
> A train leaves Boston at 2pm traveling 60mph. Another train leaves New York at 3pm traveling 80mph towards Boston. When do they meet?

**What happens:**
1. The model calls `create_todos` to lay out a step-by-step plan.
2. It works through the math step by step, calling `mark_complete` after each one with notes explaining its reasoning.
3. Once every step is marked complete, it stops calling tools and returns the final answer:
   > The trains will meet at 3:45 PM.

## Requirements

```bash
pip install openai python-dotenv rich
```

You'll also need an OpenAI API key set as an environment variable (or in a `.env` file):

```
OPENAI_API_KEY=your-openai-api-key
```

## Running it

This is currently structured as notebook-style cells. To run it as a standalone script:

```bash
python agentic_loop.py
```

Or drop the cells into a Jupyter notebook and run them in order — the last cell (`loop(messages)`) kicks off the full plan → execute → complete cycle and prints the final answer.

## Customizing it

- Swap out `user_message` for any other problem that benefits from being broken into steps.
- Adjust `system_prompt` to change how strict or exploratory the planning behavior is.
- Add more tools (e.g. a calculator, a search tool) to `tools` and `handle_tool_calls` to give the agent more capabilities per step.

## Notes

- The model, not the developer, decides how many steps the plan needs — this example produced a 3–4 step plan for a word problem, but more complex prompts will naturally produce longer plans.
- `rich` is used purely for nicer console output (strikethrough on completed todos); it's not required for the agentic logic itself and can be swapped for plain `print` if preferred.

## License

MIT — feel free to build on this for your own agent experiments.
