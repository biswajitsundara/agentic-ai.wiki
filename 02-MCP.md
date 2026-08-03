MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems consistently.
* MCP was developed by Anthropic in 2024.
* Anthropic donated this to Linux Foundations in 2025 so now its vendor neutral and community driven.
* Using MCP, AI applications (such as Claude and ChatGPT) can connect to:
    * Data sources (e.g. local files, databases)
    * Tools (e.g. search engines, calculators)
    * Workflows (e.g. specialized prompts)


## 1. Scenario
Lets say we are building an AI agent that needs to connect to tools like databases, CRM systems, and Slack
* **The problem** is it needs a custom integration for every agent-tool pair.
* Each one has to be written, tested, and maintained separately.
* Now, if we scale this to 10 agents and 100 tools, we will end up maintaining 1,000 custom integrations.
* It's like having a different charging cable for every phone brand.
<br><br>
* **MCP solves** this by giving each tool a standard interface.
* Using MCP, we build the connector once per tool, and then any MCP-compatible AI application can use it.
* This turns the problem from roughly N × M integrations into N + M.
* N = the number of agents (10 in our case), M = the number of tools (100 in our case).
* So, instead of 1,000 connections, it becomes 110.
* The maintenance shifts to whoever owns the tool rather than being duplicated across every agent that uses it.
* So it's like a USB-C cable that can connect to any device with a USB-C port.

## 2. The Architecture
MCP follows a client-server architecture and there are three participants - Host, Client, Server

### MCP Host
* The AI application/Agent like Claude, ChatGPT
* Coordinates and manages one or multiple MCP clients
* The user interacts to the application/Agent -> Triggers a conversation with LLM -> LLM decides which tool to call

### MCP Client
* Maintains a connection to an MCP server and obtains context, tools, and resources from MCP server for the MCP host to use
* Lives inside the host, with one MCP client instance created for each MCP server connection
* Handles the actual protocol communication: sending requests, receiving responses, keeping the connection alive
* Whenever the host connects to a new MCP server, it creates a dedicated MCP client for that server.
* Each MCP client maintains a dedicated connection with its corresponding MCP server.

![alt](https://github.com/biswajitsundara/agentic-ai/blob/master/assets/Screenshot%202026-08-02%20130222.png)

### MCP Server
* A program that provides context to MCP clients
* A separate process that exposes capabilities: tools (functions to call), resources (data to read), and prompts (reusable templates). 
* It doesn't know or care what LLM is using it.

The flow: `Host ↔ Client ↔ Server`, using JSON-RPC messages, typically over stdio (local) or HTTP/SSE (remote).


## 3. Build MCP Server
Lets build a MCP Server
* FastMCP is a popular framework for building production-ready MCP servers. It provides features such as authentication, schema validation, lifecycle management, and standard ASGI deployment options.
* FastMCP is bundled with the official Python MCP SDK, making it the easiest way to build Python-based MCP servers.
* However, many teams build MCP servers without FastMCP by using the native Python SDK directly. This approach provides greater flexibility for implementing custom transport behavior, non-standard authentication flows, or integrating MCP into an existing large service without adding another framework layer.
* For example, the Slack MCP server is implemented using custom code, while the GitHub MCP server is written in Go rather than Python.

#### Example
* We will use the MCP servers with an AI agent (lang chain/lang graph)
* Install `langchain-mcp-adapters langgraph langchain-openai`

```python
//weather_server.py
from mcp.server.fastmcp import FastMCP
import httpx

# Create the server
mcp = FastMCP("weather-server")

@mcp.tool()
async def get_weather(city: str) -> str:
    """Get the current weather for a given city."""
    async with httpx.AsyncClient() as client:
        # Example: using Open-Meteo (no API key needed) via geocoding + forecast
        geo = await client.get(
            "https://geocoding-api.open-meteo.com/v1/search",
            params={"name": city, "count": 1}
        )
        geo_data = geo.json()
        if not geo_data.get("results"):
            return f"Couldn't find location: {city}"

        lat = geo_data["results"][0]["latitude"]
        lon = geo_data["results"][0]["longitude"]

        forecast = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={"latitude": lat, "longitude": lon, "current_weather": True}
        )
        weather = forecast.json()["current_weather"]

    return (
        f"Weather in {city}: {weather['temperature']}°C, "
        f"wind {weather['windspeed']} km/h"
    )

if __name__ == "__main__":
    # Runs over stdio by default
    mcp.run(transport="stdio")
```

```python
//lang_chain_mcp.py

import asyncio

from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

async def main():
    # This IS the "host" — it spawns and manages the MCP client connection
    client = MultiServerMCPClient(
        {
            "weather": {
                "command": "python",
                "args": ["weather_server.py"],
                "transport": "stdio",
            }
        }
    )

    # Pulls tool list from the server and wraps them as LangChain tools
    tools = await client.get_tools()

    # OpenAI model
    model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    # LangGraph's prebuilt ReAct agent
    agent = create_agent(
        model=model,
        tools=tools,
    )


    response = await agent.ainvoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": "What's the weather in Bengaluru?",
                }
            ]
        }
    )

    print(response["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main())
```

## 4. MCP Servers (Real time)
* Go to `claude.ai` -> Settings -> Connectors
* We will see pre-built MCP servers like Github/Slack/Gmail
* Now lets create and add our own MCP server
* Since the weather MCP server runs in our local, we will have to deploy to connect to claude.ai web

#### MCP Server Code
```python
# weather_server_remote.py

from mcp.server.fastmcp import FastMCP
import httpx

# Set host/port here, not in run()
mcp = FastMCP("weather-server", host="0.0.0.0", port=8000)

@mcp.tool()
async def get_weather(city: str) -> str:
    """Get the current weather for a given city."""
    async with httpx.AsyncClient() as client:
        geo = await client.get(
            "https://geocoding-api.open-meteo.com/v1/search",
            params={"name": city, "count": 1}
        )
        geo_data = geo.json()
        if not geo_data.get("results"):
            return f"Couldn't find location: {city}"
        lat = geo_data["results"][0]["latitude"]
        lon = geo_data["results"][0]["longitude"]
        forecast = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={"latitude": lat, "longitude": lon, "current_weather": True}
        )
        weather = forecast.json()["current_weather"]
    return f"Weather in {city}: {weather['temperature']}°C, wind {weather['windspeed']} km/h"

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

#### Start the MCP server
```python
# Run the weather API
python weather_server_remote.py          # running locally on port 8000


# ngrock so we can forward the local call to remote (dev environment only)
ngrok http 8000                   # gives you https://xxxx.ngrok-free.app

We will see a message like below
Forwarding                    https://cheek-overtone-guidable.ngrok-free.dev -> http://localhost:8000  

Now go to claude-> settings -> connector -> add -> 
give a name, URL = https://cheek-overtone-guidable.ngrok-free.dev/mcp
Make sure to include `/mcp`
```
![alt](https://github.com/biswajitsundara/agentic-ai/blob/master/assets/custom_mcp.jpg)

#### Test the MCP
* Go to claude
* Ask the question: `Using weather_api, what's the weather in Bengaluru?`
* The answer would come similar to this.
```console
Weather in Bengaluru: 23.6°C, wind 12.3 km/h — via weather_api:get_weather, your MCP server.
```


***

## 5. MCP Primitives
MCP primitives are the three core capability types that a server can expose to an AI client: Resources, Tools, and Prompts.
* They provide a standardized way to supply data, execute actions, and structure user interactions.

### Tools (actions the LLM can invoke)
* These are functions with side effects or computation — the LLM decides when to call them based on the conversation.
```python
@mcp.tool()
async def get_weather(city: str) -> str:
    """Get the current weather for a given city."""
    ...
```
* who decides to use it: the model decides during run time based on the user prompt
* This is nothing but executable, parameterized functions controlled and invoked by the model
* In our example, `get_weather(city)` is a tool

### Resources — data the host can read
* These are more like files or data sources — read-only content the host application fetches and can attach as context, similar to a GET request. 
* The model doesn't call these on its own the way it calls tools; the host (or user) decides to attach them.
```python
@mcp.resource("weather://history/{city}")
async def weather_history(city: str) -> str:
    """Return the last 7 days of temperature readings for a city."""
    return "Day1: 24°C\nDay2: 23°C\nDay3: 25°C..."
```
* Who decides to use it: typically the user/host picks a resource to attach (like picking a file to include), though some hosts let models request resources too
* Analogy: a document, file, or database row exposed via URI
* Example use case: exposing a config file, a log, a document, or in your case — cached historical weather data at a stable URI like weather://history/bengaluru

### Prompts — reusable templates
* These are pre-written prompt templates the server offers, often parameterized, that a user can select (usually via a slash-command-like UI) rather than something triggered by model reasoning.
```python
@mcp.prompt()
def weather_report_prompt(city: str) -> str:
    """Generate a formatted weather report for a city."""
    return f"Please provide a detailed weather report for {city}, including temperature, wind conditions, and a recommendation on what to wear."
```
* Who decides to use it: the user explicitly picks it (e.g. /weather_report_prompt in a host that supports slash commands)
* Analogy: a canned message template, like a saved snippet
* Example use case: standardizing how your team asks for a "full weather briefing" instead of typing it out each time

### 5.1 MCP Server with primitives
```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("weather-server", host="0.0.0.0", port=8000)

# In-memory cache to back the "resource" example below
_history_cache: dict[str, list[str]] = {}


# -----------------------------------------------------------------
# TOOL — model calls this autonomously when it decides to check weather
# -----------------------------------------------------------------
@mcp.tool()
async def get_weather(city: str) -> str:
    """Get the current weather for a given city."""
    async with httpx.AsyncClient() as client:
        geo = await client.get(
            "https://geocoding-api.open-meteo.com/v1/search",
            params={"name": city, "count": 1},
        )
        geo_data = geo.json()
        if not geo_data.get("results"):
            return f"Couldn't find location: {city}"

        lat = geo_data["results"][0]["latitude"]
        lon = geo_data["results"][0]["longitude"]

        forecast = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={"latitude": lat, "longitude": lon, "current_weather": True},
        )
        weather = forecast.json()["current_weather"]

    reading = f"{weather['temperature']}°C, wind {weather['windspeed']} km/h"

    # log it into the cache so the resource below has something to show
    _history_cache.setdefault(city.lower(), []).append(reading)
    _history_cache[city.lower()] = _history_cache[city.lower()][-7:]  # keep last 7

    return f"Weather in {city}: {reading}"


# -----------------------------------------------------------------
# RESOURCE — read-only data the host/user can attach as context
# URI pattern: weather://history/{city}
# -----------------------------------------------------------------
@mcp.resource("weather://history/{city}")
async def weather_history(city: str) -> str:
    """Return recent cached temperature readings for a city."""
    readings = _history_cache.get(city.lower())
    if not readings:
        return f"No cached history yet for {city}. Call get_weather first to populate it."
    lines = [f"Reading {i+1}: {r}" for i, r in enumerate(readings)]
    return f"Recent weather history for {city}:\n" + "\n".join(lines)


# -----------------------------------------------------------------
# PROMPT — reusable template a user can pick, e.g. via a slash command
# -----------------------------------------------------------------
@mcp.prompt()
def weather_report_prompt(city: str) -> str:
    """Generate a full weather-report request for a given city."""
    return (
        f"Please provide a detailed weather report for {city}. "
        f"Include current temperature, wind conditions, and a practical "
        f"recommendation on what to wear or bring (e.g. umbrella, jacket)."
    )


if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

### 5.2 AI Agent (Lang Chain)
```python
import asyncio
import os

from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI

load_dotenv()


async def main():
    client = MultiServerMCPClient(
        {
            "weather": {
                "url": "https://cheek-overtone-guidable.ngrok-free.dev/mcp",
                "transport": "streamable_http",
            }
        }
    )

    # -----------------------------------------------------------------
    # 1) TOOLS
    # -----------------------------------------------------------------
    tools = await client.get_tools()
    print("Available tools:", [tool.name for tool in tools])

    model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    agent = create_agent(
        model=model,
        tools=tools,
    )

    response = await agent.ainvoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": "What's the weather in Bengaluru?",
                }
            ]
        }
    )

    print(response["messages"][-1].content)

    # -----------------------------------------------------------------
    # 2) RESOURCES
    # -----------------------------------------------------------------
    async with client.session("weather") as session:
        resources = await session.list_resources()
        print("Available resources:")
        for resource in resources.resources:
            print(f"  - {resource.uri}")

        result = await session.read_resource("weather://history/bengaluru")
        history_text = result.contents[0].text

        print("\nWeather History:")
        print(history_text)

    response = await agent.ainvoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": f"""
Here is the recent weather history:

{history_text}

Based on this history, is the temperature trend increasing or decreasing in Bengaluru?
""",
                }
            ]
        }
    )

    print("\nTrend Analysis:")
    print(response["messages"][-1].content)

    # -----------------------------------------------------------------
    # 3) PROMPTS
    # -----------------------------------------------------------------
    async with client.session("weather") as session:
        prompt = await session.get_prompt(
            "weather_report_prompt",
            arguments={"city": "Bengaluru"},
        )

        generated_prompt = prompt.messages[0].content.text

    print("\nGenerated Prompt:")
    print(generated_prompt)

    response = await agent.ainvoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": generated_prompt,
                }
            ]
        }
    )

    print("\nPrompt Response:")
    print(response["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main())
```


