---
name: "aws-agentcore"
displayName: "Build an agent with Amazon Bedrock AgentCore"
description: "Build, test, and deploy AI agents using Amazon Bedrock AgentCore with the agentcore CLI. AgentCore is an agentic platform for building, deploying, and operating effective agents with Runtime, Memory, Gateway, Identity, Observability, and Evaluations."
keywords: ["agentcore", "bedrock", "aws", "agents", "ai", "development", "agent", "memory", "gateway", "identity", "observability", "evaluations"]
author: "AWS"
---

# Amazon Bedrock AgentCore

## Overview

Build and deploy AI agents using Amazon Bedrock AgentCore with a complete local development workflow. This power provides access to AgentCore documentation, runtime management, memory operations, and gateway configuration through MCP tools, plus comprehensive guidance for the full agent lifecycle.

AgentCore supports multiple agent frameworks (Strands Agents, LangChain/LangGraph, Google ADK, OpenAI Agents) and model providers (Amazon Bedrock, Anthropic, Google Gemini, OpenAI), with infrastructure deployment via CDK.

## AgentCore Primitives

- **Runtime** — Managed execution environment for deploying and scaling agents
- **Memory** — Short-term and long-term memory for context-aware conversations
- **Gateway** — Centralized MCP endpoint for connecting agents to tools (Lambda, OpenAPI, Smithy, 1-click integrations like Slack, Jira, Salesforce)
- **Identity** — Workload identity, credential management, and OAuth 2.0 flows for agents
- **Observability** — OpenTelemetry-based tracing, debugging, and monitoring via CloudWatch
- **Evaluations** — Automated agent quality assessment with 13 built-in evaluators and custom evaluators (preview)

## When to Use This Power

- Building a new agent from scratch with `agentcore create`
- Deploying an existing agent to AgentCore Runtime
- Adding memory, identity, or gateway resources with `agentcore add`
- Starting local development servers with `agentcore dev`
- Deploying agents to AWS with `agentcore deploy`
- Integrating AgentCore primitives (Memory, Gateway, Identity) into agents
- Evaluating agent quality with built-in or custom evaluators (via AWS SDK)
- Setting up observability and monitoring for agents
- Searching AgentCore documentation

## Available MCP Tools

This power provides the agentcore-mcp-server:
- `search_agentcore_docs` — Search AgentCore documentation
- `fetch_agentcore_doc` — Retrieve specific documentation pages
- `manage_agentcore_runtime` — Manage agent runtime configuration
- `manage_agentcore_memory` — Handle agent memory operations
- `manage_agentcore_gateway` — Configure agent gateway settings

## Getting Started

**Install the CLI:**
```bash
npm install -g @aws/agentcore
```

> If you previously used `bedrock-agentcore-starter-toolkit`, uninstall it first:
> `pip uninstall bedrock-agentcore-starter-toolkit`

**For new users or building a new agent:** Use the getting-started steering file for the complete workflow.
Access it with `readPowerSteering("agentcore", "getting-started.md")`.

**For deploying existing agents:** Use the `manage_agentcore_runtime` MCP tool for deployment requirements.

## Steering Files

| File | Description |
|------|-------------|
| `getting-started.md` | Full project lifecycle: create, dev, deploy, invoke |
| `agentcore-memory-integration.md` | Memory setup with STM, LTM strategies, Strands integration |
| `agentcore-gateway-integration.md` | Gateway creation, targets, OAuth2, MCP tool access |
| `agentcore-identity.md` | Workload identity, credential providers, OAuth 2.0 flows |
| `agentcore-observability.md` | OpenTelemetry tracing, CloudWatch dashboards, monitoring |
| `agentcore-evaluations.md` | On-demand and online evaluations, built-in and custom evaluators |

## Using MCP Tools

### Search Documentation
```
usePower("agentcore", "agentcore-mcp-server", "search_agentcore_docs", {
  "query": "deployment configuration"
})
```

### Fetch Specific Documentation
```
usePower("agentcore", "agentcore-mcp-server", "fetch_agentcore_doc", {
  "doc_id": "getting-started"
})
```

### Manage AgentCore Runtime
```
usePower("agentcore", "agentcore-mcp-server", "manage_agentcore_runtime", {})
```

### Manage AgentCore Memory
```
usePower("agentcore", "agentcore-mcp-server", "manage_agentcore_memory", {})
```

### Manage AgentCore Gateway
```
usePower("agentcore", "agentcore-mcp-server", "manage_agentcore_gateway", {})
```

## Troubleshooting

### Dev Server Won't Start
- **`Could not find entrypoint module`** — Ensure `agentcore.json` exists or specify entrypoint manually
- **`Port 8080 already in use`** — The CLI auto-tries the next available port

### Deployment Issues
- **`AWS authentication failed`** — Run `aws configure` to set up credentials
- **`Model access denied`** — Enable the model in the Amazon Bedrock console

### Local Invoke Fails
- **`Connection refused`** — Ensure dev server is running with `agentcore dev`
- **`Invalid JSON payload`** — Use proper JSON format or plain text (auto-wrapped)

## Quick Reference

```bash
# Install CLI
npm install -g @aws/agentcore

# Create project
agentcore create

# Start dev server
agentcore dev

# Test locally (from within dev server)
agentcore dev --invoke "Hello" --stream

# Add resources
agentcore add    # memory, identity, gateway, gateway-target

# Deploy to AWS
agentcore deploy

# Test deployed agent
agentcore invoke "Hello"

# Check status
agentcore status

# Clean up
agentcore remove all --force
```
