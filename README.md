# AI Developer Tools Research Agent

An AI research agent built with LangChain and LangGraph that autonomously discovers, researches, and evaluates developer tools from the web.

### How it works

The agent follows a three-stage workflow orchestrated by LangGraph:

- Extract: Searches the web and scrapes articles to identify candidate developer tools.
- Research: Scrapes official websites and uses Pydantic structured outputs to extract information about pricing, technology stacks, and key features.
- Analyze: Evaluates the collected information and generates a final recommendation.

### Requirements

To use the agent, you need a Firecrawl API key and an OpenAI API key (the default model is GPT-4o-mini), or you can modify the model configuration to use a free model from Google Gemini.

### Project setup

This project was initialized using `uv init`. Therefore, files such as `pyproject.toml`, `uv.lock`, and `.python-version` are included to manage dependencies, the project environment, and Python version consistency.
