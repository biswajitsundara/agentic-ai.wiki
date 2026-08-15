Agentic memory is an architecture that allows AI agents to store, actively manage, and retrieve information across different sessions.

## 1. Problems without Memory
* **Context Blindness**: Forgetting everything discussed as soon as a chat session ends.
* **Repetitive Questioning**: Forcing users to re-enter preferences, names, and business rules every single time.
* **Infinite Loops**: Repeating identical failed actions because the AI cannot remember that a specific approach just failed.
* **Broken Workflows**: Failing to complete multi-step projects that require tracking progress across days or weeks.
* **Context Window Bloat**: Cramming massive text histories into current prompts, driving up processing costs and latency.

## 2. Type of Memories
Without a memory layer, Large Language Models (LLMs) are completely stateless—they only process the text currently inside their context window. Memory acts as an external persistence layer that mimics cognitive memory structures.

* **Short-Term Memory (Working Memory)**: 
     Retains recent context within the current active session or turn window (e.g., immediate chat history, tool parameters).
* **Long-Term Memory**: 
     Retains information across multiple sessions and days using external storage.
* **Episodic Memory**: 
     Stores past sequences of events ("In session #42, the agent failed to execute API call X due to a timeout").
* **Semantic Memory**: 
     Stores learned facts, preferences, and world knowledge ("The user prefers Python over JavaScript").

## 3. The core architecture

### 1. Agent orchestrator
