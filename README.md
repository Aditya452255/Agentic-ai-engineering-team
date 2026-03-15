# Agentic AI Engineering Team

A multi-agent CrewAI project that turns high-level software requirements into working Python artifacts.

Given a requirement prompt, this crew orchestrates four agents to produce:
1. A backend design document
2. A backend Python module
3. A simple Gradio demo app
4. Unit tests for the backend module

## What This Project Does

The crew simulates an engineering team workflow:
1. Engineering Lead writes a detailed design.
2. Backend Engineer implements the backend module.
3. Frontend Engineer creates a minimal Gradio UI.
4. Test Engineer writes unit tests.

By default, the project uses a sample "trading simulation account management" requirement defined in [src/engineering_team/main.py](src/engineering_team/main.py).

## Tech Stack

- Python 3.10 to 3.13
- [CrewAI](https://docs.crewai.com/) (`crewai[litellm,tools]==1.10.1`)
- uv for dependency management
- Gradio (generated in output app code)

## Project Structure

```text
engineering_team/
|- src/engineering_team/
|  |- config/
|  |  |- agents.yaml      # Agent roles, goals, and model settings
|  |  \- tasks.yaml       # Task prompts, outputs, and dependencies
|  |- crew.py             # Crew definition and orchestration
|  \- main.py             # Entry point and sample requirements
|- output/                # Generated artifacts (default run location)
|- knowledge/             # Optional knowledge files
|- example_output_4o/     # Saved example outputs
|- example_output_mini/   # Saved example outputs
|- example_output_new/    # Saved example outputs
\- tests/
```

## Setup

1. Install Python 3.10-3.13.
2. Install uv.
3. Install project dependencies.
4. Configure environment variables.

```bash
pip install uv
uv sync
```

Create a `.env` file in the project root. This project's agents are configured to use Groq models, so set at least:

```env
GROQ_API_KEY=your_key_here
```

You can also set other provider keys if you change models in [src/engineering_team/config/agents.yaml](src/engineering_team/config/agents.yaml).

## Run The Crew

From the repository root:

```bash
crewai run
```

or

```bash
uv run engineering_team
```

Generated files are written to the `output/` directory using names from the runtime inputs (`module_name`, `class_name`, `requirements`).

## Default Outputs

For the default sample input in [src/engineering_team/main.py](src/engineering_team/main.py), expected outputs are:
- `output/accounts.py_design.md`
- `output/accounts.py`
- `output/app.py`
- `output/test_accounts.py`

## Customize Inputs

Edit [src/engineering_team/main.py](src/engineering_team/main.py):
- `requirements`: high-level product/feature requirement
- `module_name`: backend module filename
- `class_name`: primary backend class name

Then rerun `crewai run`.

## Customize Agent Behavior

- Agent personalities and LLM assignments: [src/engineering_team/config/agents.yaml](src/engineering_team/config/agents.yaml)
- Task prompts, outputs, and execution order: [src/engineering_team/config/tasks.yaml](src/engineering_team/config/tasks.yaml)
- Crew wiring and process: [src/engineering_team/crew.py](src/engineering_team/crew.py)

## Notes

- The backend and test agents have code execution enabled in safe (Docker) mode.
- The default process is sequential, so each task can use prior task outputs.


