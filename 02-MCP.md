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
