# MyFirstAgents Crew

Welcome to the MyFirstAgents Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

Ensure you have Python >=3.10 <3.13 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**No API key is needed.** All three agents run on a local model through [Ollama](https://ollama.com): `crew.py` sets `LLM(model="ollama/deepseek-r1:1.5b", base_url="http://localhost:11434")`. Before `crewai run`, install Ollama, pull the model and leave Ollama running:

```bash
ollama pull deepseek-r1:1.5b
```

To use a hosted model instead, change the `llm` in `src/my_first_agents/crew.py` and put that provider's key (for example `OPENAI_API_KEY`) in a `.env` file.

- Modify `src/my_first_agents/config/agents.yaml` to define your agents
- Modify `src/my_first_agents/config/tasks.yaml` to define your tasks
- Modify `src/my_first_agents/crew.py` to add your own logic, tools and specific args
- Modify `src/my_first_agents/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the my-first-agents Crew, assembling the agents and assigning them tasks as defined in your configuration.

Unmodified, it researches the topic set in `src/my_first_agents/main.py` ("Local LLMs with Ollama"), then writes `report.md` (reporting task) and `edited_report.md` (editing task) in this folder. The copies committed here are from an earlier run.

## Understanding Your Crew

The my-first-agents Crew has three agents (`researcher`, `reporting_analyst`, `editing_agent` in `config/agents.yaml`) that run three tasks in order (`research_task`, `reporting_task`, `editing_task` in `config/tasks.yaml`). The agents have no tools, so the "research" comes from what the local model already knows, not from the web.

## Support

For support, questions, or feedback regarding the MyFirstAgents Crew or crewAI.
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
