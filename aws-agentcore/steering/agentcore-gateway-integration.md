# AgentCore Gateway Integration Guide

## Overview

AgentCore Gateway provides a managed MCP endpoint that lets agents access external tools securely at scale. It converts APIs, Lambda functions, and existing services into MCP-compatible tools with built-in authentication, semantic search, and 1-click integrations for popular services (Salesforce, Slack, Jira, Asana, Zendesk).

## Prerequisites

- AgentCore CLI installed: `npm install -g @aws/agentcore`
- Existing Strands agent deployed or ready to deploy
- `bedrock-agentcore` Python SDK installed
- AWS credentials configured

## Key Capabilities

- **Centralized Tool Access** — Single MCP endpoint for multiple tool sources
- **Comprehensive Authentication** — Inbound (agent identity) and outbound (tool credentials) auth
- **Multiple Target Types** — Lambda, OpenAPI, Smithy models, MCP servers, API Gateway
- **1-Click Integrations** — Salesforce, Slack, Jira, Asana, Zendesk
- **Semantic Tool Selection** — Agents search across tools to find the right ones for their task
- **Serverless** — Fully managed, auto-scaling infrastructure

## Architecture

```
Your Agent (Strands / LangGraph / etc.)
    ↓ (OAuth2 Bearer Token)
AgentCore Gateway (MCP Endpoint)
    ↓ (IAM Role / API Key / OAuth2)
├── Lambda Functions
├── OpenAPI Services
├── Smithy Models (AWS Services)
├── MCP Servers
├── API Gateway REST APIs
└── 1-Click Integrations (Slack, Jira, etc.)
```

## Step 1: Add a Gateway to Your Project

```bash
# No authorization (development/testing)
agentcore add gateway --name MyGateway

# With CUSTOM_JWT authorization (production)
agentcore add gateway \
  --name MyGateway \
  --authorizer-type CUSTOM_JWT \
  --discovery-url https://idp.example.com/.well-known/openid-configuration \
  --allowed-audience my-api \
  --allowed-clients my-client-id \
  --agent-client-id agent-client-id \
  --agent-client-secret agent-client-secret
```

**`agentcore add gateway` flags:**

| Flag | Description |
|------|-------------|
| `--name <name>` | Gateway name |
| `--description <desc>` | Gateway description |
| `--authorizer-type <type>` | `NONE` (default) or `CUSTOM_JWT` |
| `--discovery-url <url>` | OIDC discovery URL (required for CUSTOM_JWT) |
| `--allowed-audience <values>` | Comma-separated allowed audiences (required for CUSTOM_JWT) |
| `--allowed-clients <values>` | Comma-separated allowed client IDs (required for CUSTOM_JWT) |
| `--allowed-scopes <scopes>` | Comma-separated allowed scopes (optional for CUSTOM_JWT) |
| `--agent-client-id <id>` | Agent OAuth client ID for Bearer token auth (CUSTOM_JWT) |
| `--agent-client-secret <secret>` | Agent OAuth client secret (CUSTOM_JWT) |
| `--json` | JSON output |

## Step 2: Add Gateway Targets

Targets are backend tools exposed through a gateway. Five target types are supported:
`mcp-server`, `api-gateway`, `open-api-schema`, `smithy-model`, and `lambda-function-arn`.

### MCP Server Target

```bash
agentcore add gateway-target \
  --name WeatherTools \
  --type mcp-server \
  --endpoint https://mcp.example.com/mcp \
  --gateway MyGateway
```

### MCP Server with OAuth Outbound Auth

```bash
agentcore add gateway-target \
  --name SecureTools \
  --type mcp-server \
  --endpoint https://api.example.com/mcp \
  --gateway MyGateway \
  --outbound-auth oauth \
  --oauth-client-id my-client \
  --oauth-client-secret my-secret \
  --oauth-discovery-url https://auth.example.com/.well-known/openid-configuration
```

### API Gateway REST API Target

```bash
agentcore add gateway-target \
  --name PetStore \
  --type api-gateway \
  --rest-api-id abc123 \
  --stage prod \
  --tool-filter-path '/pets/*' \
  --tool-filter-methods GET,POST \
  --gateway MyGateway
```

### OpenAPI Schema Target

```bash
agentcore add gateway-target \
  --name PetStoreAPI \
  --type open-api-schema \
  --schema specs/petstore.json \
  --gateway MyGateway \
  --outbound-auth oauth \
  --credential-name MyOAuth
```

### Smithy Model Target

```bash
agentcore add gateway-target \
  --name MyService \
  --type smithy-model \
  --schema models/service.json \
  --gateway MyGateway
```

### Lambda Function ARN Target

```bash
agentcore add gateway-target \
  --name MyLambdaTools \
  --type lambda-function-arn \
  --lambda-arn arn:aws:lambda:us-east-1:123456789012:function:my-func \
  --tool-schema-file tools.json \
  --gateway MyGateway
```

**`agentcore add gateway-target` flags:**

| Flag | Description |
|------|-------------|
| `--name <name>` | Target name |
| `--description <desc>` | Target description |
| `--type <type>` | `mcp-server`, `api-gateway`, `open-api-schema`, `smithy-model`, `lambda-function-arn` |
| `--endpoint <url>` | MCP server endpoint URL (mcp-server) |
| `--gateway <name>` | Gateway to attach target to |
| `--outbound-auth <type>` | `oauth`, `api-key`, or `none` |
| `--credential-name <name>` | Existing credential name for outbound auth |
| `--oauth-client-id <id>` | OAuth client ID (creates credential inline) |
| `--oauth-client-secret <secret>` | OAuth client secret |
| `--oauth-discovery-url <url>` | OAuth discovery URL |
| `--oauth-scopes <scopes>` | OAuth scopes, comma-separated |
| `--rest-api-id <id>` | API Gateway REST API ID (api-gateway) |
| `--stage <stage>` | API Gateway stage name (api-gateway) |
| `--tool-filter-path <path>` | Filter API paths, supports wildcards (api-gateway) |
| `--tool-filter-methods <methods>` | Comma-separated HTTP methods to expose (api-gateway) |
| `--schema <path>` | Path to schema file (open-api-schema, smithy-model) |
| `--lambda-arn <arn>` | Lambda function ARN (lambda-function-arn) |
| `--tool-schema-file <path>` | Tool schema file (lambda-function-arn) |
| `--json` | JSON output |

> **Auth notes:** `smithy-model` and `lambda-function-arn` use IAM role auth (no `--outbound-auth`).
> `open-api-schema` requires `--outbound-auth` (`oauth` or `api-key`). `api-gateway` supports `api-key` or `none`.
> `mcp-server` supports `oauth` or `none`.

## Step 3: Deploy

After adding gateway and targets, deploy to provision them in AWS:

```bash
agentcore deploy -y
```

## Step 4: Update Agent Code

### Install Dependencies

```bash
pip install 'bedrock-agentcore>=1.0.3' 'httpx>=0.27.0' 'strands-agents>=1.13.0'
```

### Create MCP Client with OAuth2

Create `src/mcp_client/client.py`:

```python
import os
import httpx
from datetime import datetime, timedelta
from mcp.client.streamable_http import streamablehttp_client
from strands.tools.mcp.mcp_client import MCPClient

GATEWAY_MCP_URL = os.environ.get("GATEWAY_MCP_URL")
GATEWAY_CLIENT_ID = os.environ.get("GATEWAY_CLIENT_ID")
GATEWAY_CLIENT_SECRET = os.environ.get("GATEWAY_CLIENT_SECRET")
GATEWAY_TOKEN_ENDPOINT = os.environ.get("GATEWAY_TOKEN_ENDPOINT")
GATEWAY_SCOPE = os.environ.get("GATEWAY_SCOPE")

_token_cache = {"token": None, "expires_at": None}

def get_oauth_token():
    """Get OAuth2 token with caching."""
    if _token_cache["token"] and _token_cache["expires_at"] and datetime.now() < _token_cache["expires_at"]:
        return _token_cache["token"]

    response = httpx.post(
        GATEWAY_TOKEN_ENDPOINT,
        data={
            "grant_type": "client_credentials",
            "client_id": GATEWAY_CLIENT_ID,
            "client_secret": GATEWAY_CLIENT_SECRET,
            "scope": GATEWAY_SCOPE
        },
        headers={"Content-Type": "application/x-www-form-urlencoded"}
    )

    if response.status_code == 200:
        data = response.json()
        token = data["access_token"]
        expires_in = data.get("expires_in", 3600) - 300
        _token_cache["token"] = token
        _token_cache["expires_at"] = datetime.now() + timedelta(seconds=expires_in)
        return token
    else:
        raise Exception(f"Failed to get OAuth token: {response.status_code} - {response.text}")

def get_streamable_http_mcp_client() -> MCPClient:
    """Returns an MCP Client configured for AgentCore Gateway."""
    access_token = get_oauth_token()
    return MCPClient(
        lambda: streamablehttp_client(
            GATEWAY_MCP_URL,
            headers={"Authorization": f"Bearer {access_token}"}
        )
    )
```

### Update Main Agent Code

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from mcp_client.client import get_streamable_http_mcp_client

@tool
def local_calculator(a: int, b: int) -> int:
    """Add two numbers locally"""
    return a + b

app = BedrockAgentCoreApp()

@app.entrypoint
def invoke(payload):
    mcp_client = get_streamable_http_mcp_client()

    with mcp_client:
        gateway_tools = mcp_client.list_tools_sync()

        agent = Agent(
            tools=[local_calculator] + gateway_tools,
            system_prompt="You are a helpful assistant with local and remote tools."
        )

        prompt = payload.get("prompt", "Hello")
        response = agent(prompt)
        return {"response": str(response)}

if __name__ == "__main__":
    app.run()
```

## Step 5: Configure Environment Variables

Add to `agentcore/.env.local`:
```bash
GATEWAY_MCP_URL=https://your-gateway-id.gateway.bedrock-agentcore.us-west-2.amazonaws.com/mcp
GATEWAY_CLIENT_ID=your-client-id
GATEWAY_CLIENT_SECRET=your-client-secret
GATEWAY_TOKEN_ENDPOINT=https://your-cognito-domain.auth.us-west-2.amazoncognito.com/oauth2/token
GATEWAY_SCOPE=YourGatewayName/invoke
AWS_REGION=us-west-2
```

> Never commit secrets to version control. `agentcore/.env.local` is gitignored by default.

## Step 6: Deploy and Test

```bash
agentcore deploy -y
agentcore invoke "Use the my_tool function with param1 set to test"
```

## Managing Gateways and Targets

```bash
# Remove a gateway target
agentcore remove gateway-target --name WeatherTools

# Remove a gateway (and its targets)
agentcore remove gateway --name MyGateway --force

# Deploy after changes
agentcore deploy -y
```

## Target Types

| Type | Use Case | Auth | Example |
|------|----------|------|---------|
| **mcp-server** | Existing MCP services | `oauth` or `none` | Custom MCP servers |
| **api-gateway** | API Gateway REST APIs | `api-key` or `none` | Internal APIs |
| **open-api-schema** | External REST APIs | `oauth` or `api-key` (required) | Weather APIs, payment gateways |
| **smithy-model** | AWS services | IAM role (automatic) | DynamoDB, S3 operations |
| **lambda-function-arn** | Custom business logic | IAM role (automatic) | Data processing, DB queries |

## Lambda Function Requirements

```python
import json

def lambda_handler(event, context):
    tool_name = event.get('tool_name')
    arguments = event.get('arguments', {})

    if tool_name == 'my_tool':
        param1 = arguments.get('param1')
        return {"status": "success", "data": f"Processed {param1}"}

    return {"error": f"Unknown tool: {tool_name}"}
```

## Combining Gateway with Memory

```python
from bedrock_agentcore.memory.integrations.strands.config import AgentCoreMemoryConfig
from bedrock_agentcore.memory.integrations.strands.session_manager import AgentCoreMemorySessionManager

@app.entrypoint
def invoke(payload):
    # Memory setup
    memory_config = AgentCoreMemoryConfig(
        memory_id=os.environ.get("AGENTCORE_MEMORY_ID"),
        session_id=payload.get("session_id", "default"),
        actor_id=payload.get("actor_id", "user")
    )
    session_manager = AgentCoreMemorySessionManager(
        agentcore_memory_config=memory_config,
        region_name="us-west-2"
    )

    # Gateway setup
    mcp_client = get_streamable_http_mcp_client()
    with mcp_client:
        gateway_tools = mcp_client.list_tools_sync()

        agent = Agent(
            tools=gateway_tools,
            session_manager=session_manager,
            system_prompt="You are a helpful assistant."
        )

        response = agent(payload.get("prompt"))
        return {"response": str(response)}
```

## Best Practices

1. **Token Caching** — Always cache OAuth tokens to avoid rate limits
2. **Error Handling** — Implement retry logic for gateway calls
3. **Tool Naming** — Use descriptive, unique tool names
4. **Schema Validation** — Ensure tool schemas match Lambda expectations
5. **Security** — Never commit credentials to version control
6. **Monitoring** — Check CloudWatch logs for gateway errors

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Gateway tools not available | Verify gateway URL, check OAuth token, ensure gateway status is READY |
| Authentication errors | Check client ID/secret, verify token endpoint URL, ensure scope matches gateway name |
| Tool execution fails | Verify Lambda permissions, check CloudWatch logs, ensure schema matches |
| Gateway creation fails | Check AWS permissions, verify region support, ensure unique name |

## Gateway Setup Quick Reference

```bash
# Add gateway
agentcore add gateway --name MyGateway

# Add MCP server target
agentcore add gateway-target \
  --name WeatherTools \
  --type mcp-server \
  --endpoint https://mcp.example.com/mcp \
  --gateway MyGateway

# Add Lambda target
agentcore add gateway-target \
  --name MyLambdaTools \
  --type lambda-function-arn \
  --lambda-arn arn:aws:lambda:us-east-1:123456789012:function:my-func \
  --tool-schema-file tools.json \
  --gateway MyGateway

# Deploy
agentcore deploy -y

# Remove
agentcore remove gateway-target --name WeatherTools
agentcore remove gateway --name MyGateway --force
```

## Resources

- [AgentCore Gateway Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [Strands MCP Tools](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/tools/mcp-tools/)
