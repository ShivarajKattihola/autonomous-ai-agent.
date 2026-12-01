# autonomous-ai-agent.
# Goal-Driven Autonomous AI Agent

A small Python agent that **observes**, **reasons**, and **acts** in a bounded workspace to complete a user-defined goal with limited supervision.

## Features

- **Perception:** lists files, reads text files, and searches workspace content.
- **Reasoning and planning:** asks an LLM to choose the next action based on the goal and tool results.
- **Action:** creates and appends files and performs safe arithmetic.
- **Autonomous loop:** repeats observe → decide → act until completion or a configurable step limit.
- **Human oversight:** asks before overwriting an existing file.
- **Safety boundaries:** no shell execution, no arbitrary code execution, no network tools, and no file access outside `agent_workspace`.

## Architecture

1. `main.py` receives the user's goal.
2. `agent.py` sends the goal and observations to the language model and manages the agent loop.
3. `tools.py` implements the available environment tools and validates file paths.
4. `config.py` loads model and workspace settings from environment variables.

## Requirements

- Python 3.10+
- An API key for an OpenAI-compatible chat-completions endpoint
- Internet access for model API calls

## Installation

### Windows (PowerShell)

```powershell
# 1. Extract the ZIP and open the project folder
cd autonomous_ai_agent

# 2. Create and activate a virtual environment
py -m venv .venv
.\\.venv\\Scripts\\Activate.ps1

# 3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# 4. Create your environment file
Copy-Item .env.example .env
```

Open `.env` and replace `your_api_key_here` with your API key.

### macOS / Linux

```bash
cd autonomous_ai_agent
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and add your API key.

## Run

```bash
python main.py
```

Example goal:

```text
Create a project plan in a file named study_plan.txt for learning Python in 30 days.
Include weekly milestones and a daily practice routine.
```

The agent will inspect its workspace, decide what to do, and create the requested file. If it needs to overwrite an existing file, it will ask for approval.

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `OPENAI_API_KEY` | API authentication | Required |
| `OPENAI_MODEL` | Model name | `gpt-4.1-mini` |
| `OPENAI_BASE_URL` | Optional compatible API endpoint | Empty |
| `AGENT_WORKSPACE` | Permitted working directory | `./agent_workspace` |
| `MAX_STEPS` | Maximum agent actions per run | `12` |

## Example use cases

- Generate a study or project plan and save it as a file.
- Inspect notes in the workspace and summarize missing items into a new file.
- Search existing project notes for a keyword.
- Perform basic calculations and record results.

## Safety and limitations

This is a bounded educational prototype, not an unrestricted computer-control agent. It cannot browse the web, send emails, run terminal commands, or modify files outside its workspace. The model may make mistakes, so review generated files. Keep API keys in `.env`; never commit `.env` to GitHub. The step limit prevents an endless action loop.

## Suggested submission structure

```text
autonomous_ai_agent/
├── agent.py
├── config.py
├── main.py
├── tools.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
└── agent_workspace/
```

## GitHub submission

Create a new GitHub repository, then run:

```bash
git init
git add .
git commit -m "Build goal-driven autonomous AI agent"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/autonomous-ai-agent.git
git push -u origin main
```

Do not upload your `.env` file or expose your API key.
