# Live Weather AI Agent using LangChain

## Project Overview

Built a Live Weather AI Agent that retrieves current weather information for different cities using LangChain, Groq LLM, and Open-Meteo APIs.

The agent understands user queries, selects the appropriate custom Python tool, fetches live weather data, and generates a structured weather report.

## Technologies & Frameworks

- **Programming Language:** Python
- **Agent Framework:** LangChain
- **LLM Provider:** Groq
- **LLM Model:** `openai/gpt-oss-20b`
- **API Integration:** Open-Meteo Geocoding API and Weather API
- **HTTP Library:** Requests
- **Environment:** Google Colab

## Key Features

- Created an AI agent using LangChain's `create_agent`.
- Developed custom Python tools for weather retrieval.
- Integrated live weather data using Open-Meteo APIs.
- Implemented city geocoding to retrieve latitude and longitude.
- Retrieved temperature, humidity, wind speed, weather conditions, and feels-like temperature.
- Tested the agent with multiple cities.

## Prompt Engineering Techniques Used

1. **Role-Based Prompting:** Defined the agent as a professional weather assistant.
2. **Instruction-Based Prompting:** Instructed the agent to use the weather tool for current weather queries.
3. **Output Formatting:** Specified a structured weather report with headings and bullet points.
4. **Constraint-Based Prompting:** Instructed the agent not to invent missing information, avoid tables, and keep responses concise.

## Example Queries

- What's the current weather in Hyderabad?
- What's the current weather in Kakinada?
- What's the current weather in Chennai?

## Key Learnings

- Understanding LLMs and AI Agents.
- Creating agents and custom tools using LangChain.
- Integrating external APIs with Python.
- Understanding tool calling and agent workflows.
- Applying prompt-engineering techniques to control agent responses.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Add your Groq API key to Google Colab Secrets as `GROQ_API_KEY`.
4. Execute the notebook cells.
5. Ask the agent for current weather information.

**Note:** Never expose API keys or credentials in public repositories.
