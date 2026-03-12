# AgentCore Memory Integration Guide

## Overview

AgentCore Memory is a fully managed service that gives AI agents the ability to remember past interactions for context-aware, personalized conversations. It handles both short-term context (within a session) and long-term knowledge retention (across sessions) without complex infrastructure.

## Prerequisites

- AgentCore CLI installed: `npm install -g @aws/agentcore`
- `bedrock-agentcore` Python SDK installed
- AWS credentials configured

## Memory Types

### Short-Term Memory (STM)
- Captures turn-by-turn interactions within a single session
- Automatic expiry based on retention policy (up to 365 days)
- Example: User asks "What's the weather in Seattle?" then "What about tomorrow?" — agent understands "tomorrow" refers to Seattle weather

### Long-Term Memory (LTM)
- Automatically extracts and stores key insights across multiple sessions
- Includes user preferences, important facts, and session summaries
- Example: Customer mentions they prefer window seats — agent remembers this in future booking sessions

## Adding Memory to Your Project

### Option A: Using the CLI (Recommended)

```bash
# Add memory interactively
agentcore add

# Or non-interactively with flags
agentcore add memory \
  --name SharedMemory \
  --strategies SEMANTIC,SUMMARIZATION \
  --expiry 30

# Then deploy to provision the resource
agentcore deploy -y
```

**`agentcore add memory` flags:**

| Flag | Description |
|------|-------------|
| `--name <name>` | Memory name |
| `--description <desc>` | Description |
| `--strategies <types>` | Comma-separated: `SEMANTIC`, `SUMMARIZATION`, `USER_PREFERENCE`, `CUSTOM` |
| `--expiry <days>` | Event expiry in days (default: 30) |
| `--json` | JSON output |

This updates `agentcore/agentcore.json` with the memory configuration.

You can also add memory during project creation:
```bash
agentcore create --name MyProject --memory shortTerm --defaults
agentcore create --name MyProject --memory longAndShortTerm --defaults
```

### Option B: Using the Python SDK

```bash
pip install bedrock-agentcore
```

**Create basic memory (STM only):**
```python
from bedrock_agentcore.memory import MemoryClient

client = MemoryClient(region_name="us-east-1")
basic_memory = client.create_memory(
    name="MyAgentMemory",
    description="Memory for my agent"
)
memory_id = basic_memory.get('id')
print(f"Created memory with ID: {memory_id}")
```

**Create memory with LTM strategies:**
```python
from bedrock_agentcore.memory import MemoryClient

client = MemoryClient(region_name="us-east-1")
comprehensive_memory = client.create_memory_and_wait(
    name="ComprehensiveAgentMemory",
    description="Full-featured memory with all built-in strategies",
    strategies=[
        {
            "summaryMemoryStrategy": {
                "name": "SessionSummarizer",
                "namespaces": ["/summaries/{actorId}/{sessionId}/"]
            }
        },
        {
            "userPreferenceMemoryStrategy": {
                "name": "PreferenceLearner",
                "namespaces": ["/preferences/{actorId}/"]
            }
        },
        {
            "semanticMemoryStrategy": {
                "name": "FactExtractor",
                "namespaces": ["/facts/{actorId}/"]
            }
        }
    ]
)
memory_id = comprehensive_memory.get('id')
```

## Integrating Memory with Strands Agents

### Install Dependencies

```bash
pip install bedrock-agentcore strands-agents
```

### Short-Term Memory Example

```python
from datetime import datetime
from strands import Agent
from bedrock_agentcore.memory import MemoryClient
from bedrock_agentcore.memory.integrations.strands.config import AgentCoreMemoryConfig
from bedrock_agentcore.memory.integrations.strands.session_manager import AgentCoreMemorySessionManager

# Create memory (one-time setup)
client = MemoryClient(region_name="us-east-1")
basic_memory = client.create_memory(
    name="BasicTestMemory",
    description="Basic memory for testing"
)

MEM_ID = basic_memory.get('id')
ACTOR_ID = "user_123"
SESSION_ID = "session_abc"

# Configure memory
config = AgentCoreMemoryConfig(
    memory_id=MEM_ID,
    session_id=SESSION_ID,
    actor_id=ACTOR_ID
)

# Create session manager
session_manager = AgentCoreMemorySessionManager(
    agentcore_memory_config=config,
    region_name="us-east-1"
)

# Create agent with memory
agent = Agent(
    system_prompt="You are a helpful assistant. Use what you know about the user.",
    session_manager=session_manager,
)

agent("I like sushi with tuna")
agent("I like pizza")
agent("What should I buy for lunch today?")
# Agent suggests options based on remembered preferences
```

### Long-Term Memory with Retrieval Config

```python
from bedrock_agentcore.memory.integrations.strands.config import (
    AgentCoreMemoryConfig, RetrievalConfig
)

config = AgentCoreMemoryConfig(
    memory_id=memory_id,
    session_id=session_id,
    actor_id=actor_id,
    retrieval_config={
        "/preferences/{actorId}": RetrievalConfig(
            top_k=5,
            relevance_score=0.7
        ),
        "/facts/{actorId}": RetrievalConfig(
            top_k=10,
            relevance_score=0.3
        )
    }
)
```

### Message Batching

When `batch_size > 1`, messages are buffered and sent in a single API call. You must use a `with` block or call `close()` to flush remaining messages.

```python
config = AgentCoreMemoryConfig(
    memory_id=MEM_ID,
    session_id=SESSION_ID,
    actor_id=ACTOR_ID,
    batch_size=10,  # Buffer up to 10 messages before sending
)

# Context manager guarantees all buffered messages are flushed
with AgentCoreMemorySessionManager(config, region_name='us-east-1') as session_manager:
    agent = Agent(
        system_prompt="You are a helpful assistant.",
        session_manager=session_manager,
    )
    agent("Hello!")
    agent("Tell me about AWS")
# All remaining buffered messages are automatically flushed
```

## Full Agent with Memory (BedrockAgentCoreApp)

```python
import os
from datetime import datetime
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from bedrock_agentcore.memory.integrations.strands.config import AgentCoreMemoryConfig
from bedrock_agentcore.memory.integrations.strands.session_manager import AgentCoreMemorySessionManager

@tool
def get_time() -> str:
    """Get the current time"""
    return datetime.now().strftime("%H:%M:%S")

app = BedrockAgentCoreApp()

@app.entrypoint
def invoke(payload):
    memory_id = os.environ.get("AGENTCORE_MEMORY_ID", "your-memory-id")
    session_id = payload.get("session_id", f"session_{datetime.now().strftime('%Y%m%d%H%M%S')}")
    actor_id = payload.get("actor_id", "default_user")

    config = AgentCoreMemoryConfig(
        memory_id=memory_id,
        session_id=session_id,
        actor_id=actor_id
    )

    session_manager = AgentCoreMemorySessionManager(
        agentcore_memory_config=config,
        region_name="us-east-1"
    )

    agent = Agent(
        system_prompt="You are a helpful assistant with memory.",
        tools=[get_time],
        session_manager=session_manager
    )

    prompt = payload.get("prompt", "Hello")
    response = agent(prompt)

    return {
        "response": str(response),
        "session_id": session_id,
        "actor_id": actor_id
    }

if __name__ == "__main__":
    app.run()
```

## Memory Strategies Explained

| Strategy | Namespace Pattern | Use Case |
|----------|------------------|----------|
| **Summary** | `/summaries/{actorId}/{sessionId}` | Session recaps, context compression |
| **User Preference** | `/preferences/{actorId}` | Personalization, learned settings |
| **Semantic** | `/facts/{actorId}` | Knowledge retention, fact recall |

## Memory Configuration Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `memory_id` | str | Yes | ID of the memory resource |
| `session_id` | str | Yes | Unique session identifier |
| `actor_id` | str | Yes | Unique user/actor identifier |
| `retrieval_config` | Dict | No | Configuration for LTM retrieval |
| `batch_size` | int | No | Number of messages to buffer before sending |

## Best Practices

1. **Session IDs** — Use consistent, meaningful session IDs for related conversations
2. **Actor IDs** — Use unique identifiers per user (e.g., user ID, email hash)
3. **Memory Modes** — Start with STM only, add LTM strategies as needed
4. **Event Retention** — Choose retention period up to 365 days for raw events
5. **Security** — Use customer-managed KMS keys for sensitive data
6. **Batching** — Use `batch_size > 1` for high-throughput conversations, always use `with` block

## Troubleshooting

### Memory Not Persisting
- Verify memory ID is correct
- Check session_id is consistent across calls
- Check CloudWatch logs for errors

### Memory Creation Fails
- Verify AWS permissions for AgentCore Memory
- Check if memory name already exists
- Ensure region is supported

### Agent Fails After Adding Memory
- Verify memory resource is ACTIVE
- Check IAM role has memory permissions
- Test agent without memory first, then add it

## Resources

- [AgentCore Memory Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Strands Session Management](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/session-management/)
- [Memory SDK Examples](https://github.com/aws/bedrock-agentcore-sdk-python/tree/main/src/bedrock_agentcore/memory/integrations/strands)
