# Lab 6: Bedrock AgentCore Memory for Short-Term and Long-Term Memory

## Overview

In this lab, you will learn how to integrate Strands Agents with Amazon Bedrock AgentCore Memory to create AI agents with persistent memory capabilities across conversations and sessions. You'll explore the limitations of default Strands Agents memory, implement both short-term and long-term memory strategies with Bedrock AgentCore Memory, and build memory-enabled agents that can maintain context, extract user preferences, and provide personalized experiences. By the end of this lab, you'll understand how to create agents that remember past interactions and use that knowledge to deliver more contextual and relevant responses.

## What is Bedrock AgentCore Memory?

AgentCore Memory lets your AI agents deliver intelligent, context-aware, and personalized interactions by maintaining both immediate and long-term knowledge. AgentCore Memory offers two types of memory:

- <bold>Short-term memory</bold>: Stores conversations to keep track of immediate context.
- <bold>Long-term memory</bold>: Stores extracted insights - such as user preferences, semantic facts, and summaries - for knowledge retention across sessions.

![agentcore-memory-diagram](./images/agentcore-memory-diagram.png)

<bold>Short-term memory</bold> stores raw interactions that help the agent maintain context within a single session. When a user interacts with your agent, each interaction can be captured as an event using the CreateEvent operation. Each event is attached to a session using either defined session identifier of your choosing or a default session identifier is generated. To load previous sessions/conversations or enrich context, the agent uses ListSessions to locate their previous support interactions. Through ListEvents, it retrieves the conversation history, and GetEvent to access specific information from key moments in past conversations.

<bold>Long-term memory</bold> stores structured information extracted from raw agent interactions, which is retained across multiple sessions. In AgentCore Memory, you can add memory strategies as part of CreateMemory operation which decides what information to extract from raw conversations. Long-term memory generation is an asynchronous process that runs in the background and automatically extracts insights after raw conversation/context is stored in Short Term Memory via CreateEvent. This efficiently consolidates key information without interrupting live interactions. As part of the long-term memory generation, AgentCore Memory performs the following operations:

- Extraction: Extracts information from raw interactions with the agent
- Consolidation: Consolidates newly extracted information with existing information in the AgentCore Memory.

Once long-term memory is generated, you can retrieve these extracted memories to enhance your agent's responses with persistent knowledge. Extracted memories are stored as memory records and can be accessed using the GetMemoryRecord, ListMemoryRecords, or RetrieveMemoryRecords operations.