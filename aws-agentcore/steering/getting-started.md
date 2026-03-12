# Getting Started with AgentCore

## Prerequisites

- **Node.js 20.x or later** (required for the CLI)
- **uv** for Python agents ([install](https://docs.astral.sh/uv/getting-started/installation/))
- **AWS credentials** configured (`aws configure`)
- **Model access** enabled in the Amazon Bedrock console

## Install the AgentCore CLI

```bash
npm install -g @aws/agentcore
```

> **Migration note:** If you previously used `bedrock-agentcore-starter-toolkit`, uninstall it first:
> ```bash
> pip uninstall bedrock-agentcore-starter-toolkit
> ```

Verify installation:
```bash
agentcore --help
```

## Getting Additional Steering Files

When working with AgentCore primitives, retrieve the specialized steering files:

- **Memory:** `readPowerSteering("agentcore", "agentcore-memory-integration.md")`
- **Gateway:** `readPowerSteering("agentcore", "agentcore-gateway-integration.md")`
- **Identity:** `readPowerSteering("agentcore", "agentcore-identity.md")`
- **Observability:** `readPowerSteering("agentcore", "agentcore-observability.md")`
- **Evaluations:** Evaluations are accessed via the AWS SDK (boto3), not the AgentCore CLI. See `readPowerSteering("agentcore", "agentcore-evaluations.md")`

## Two Paths: New Project vs Existing Agent

### Path 1: Create a New Project from Scratch

Use `agentcore create` to initialize a new agent project.

**Interactive mode (recommended for humans):**
```bash
agentcore create
```

The wizard guides you through:
- Choosing a framework (Strands Agents, LangChain/LangGraph, Google ADK, OpenAI Agents)
- Providing a project name
- Selecting a model provider (Amazon Bedrock, Anthropic, Google Gemini, OpenAI)
- Optionally adding memory (shortTerm or longAndShortTerm)

**Non-interactive mode (for scripting / AI assistants):**
```bash
# Use all defaults (Python, Strands, Bedrock, no memory)
agentcore create --name MyProject --defaults

# Custom configuration
agentcore create \
  --name MyProject \
  --framework Strands \
  --model-provider Bedrock \
  --memory shortTerm

# Preview without creating
agentcore create --name MyProject --defaults --dry-run
```

**`agentcore create` flags:**

| Flag | Description |
|------|-------------|
| `--name <name>` | Project name (alphanumeric, max 23 chars) |
| `--defaults` | Use defaults (Python, Strands, Bedrock, no memory) |
| `--no-agent` | Skip agent creation |
| `--language <lang>` | `Python` or `TypeScript` |
| `--framework <fw>` | `Strands`, `LangChain_LangGraph`, `GoogleADK`, `OpenAIAgents` |
| `--model-provider <p>` | `Bedrock`, `Anthropic`, `OpenAI`, `Gemini` |
| `--build <type>` | `CodeZip` (default) or `Container` |
| `--api-key <key>` | API key for non-Bedrock providers |
| `--memory <opt>` | `none`, `shortTerm`, `longAndShortTerm` |
| `--output-dir <dir>` | Output directory |
| `--skip-git` | Skip git initialization |
| `--skip-python-setup` | Skip venv setup |
| `--dry-run` | Preview without creating |
| `--json` | JSON output |

**What it creates:**
```
my-project/
├── agentcore/
│   ├── .env.local          # API keys (gitignored)
│   ├── agentcore.json      # Resource specifications
│   ├── aws-targets.json    # Deployment targets
│   └── cdk/                # CDK infrastructure
├── app/
│   └── <AgentName>/        # Agent directory
│       ├── main.py         # Agent entry point
│       ├── pyproject.toml  # Python dependencies
│       └── model/          # Model configuration
```

**Supported frameworks and default models:**

| Framework | Notes |
|-----------|-------|
| Strands Agents | AWS-native, streaming support |
| LangChain/LangGraph | Graph-based workflows |
| Google ADK | Gemini models only |
| OpenAI Agents | OpenAI models only |

| Provider | API Key Required | Default Model |
|----------|-----------------|---------------|
| Amazon Bedrock | No (uses AWS credentials) | claude-sonnet-4-5-20250929-v1 |
| Anthropic | Yes | claude-sonnet-4-5-20250929 |
| Google Gemini | Yes | gemini-2.5-flash |
| OpenAI | Yes | gpt-4o |

### Path 2: Deploying an Existing Agent

**If you already have an agent**, DO NOT use `agentcore create`. Instead:

1. Use the `manage_agentcore_runtime` MCP tool to get deployment requirements
2. Wrap your agent with `BedrockAgentCoreApp` and `@app.entrypoint` decorator
3. Include `bedrock-agentcore` in your dependencies
4. Add the agent to a project with `agentcore add agent --type byo`
5. Use `agentcore deploy` to deploy

**Adding an existing agent (BYO):**
```bash
agentcore add agent \
  --name MyAgent \
  --type byo \
  --code-location ./my-agent \
  --entrypoint main.py \
  --language Python \
  --framework Strands \
  --model-provider Bedrock
```

**Key requirements for existing agents:**
```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from strands import Agent

app = BedrockAgentCoreApp()

@app.entrypoint
def invoke(payload):
    agent = Agent(system_prompt="You are a helpful assistant.")
    prompt = payload.get("prompt", "Hello")
    response = agent(prompt)
    return {"response": str(response)}

if __name__ == "__main__":
    app.run()
```

---

## Development Workflow

### 1. Start Development Server

```bash
cd my-project
agentcore dev
```

- Auto-detects entrypoint from project configuration
- Starts uvicorn server with hot reloading
- Default URL: `http://localhost:8080/invocations`
- Auto-finds next available port if 8080 is taken

**Options:**
```bash
agentcore dev --agent MyAgent --port 3000    # Specific agent, custom port
agentcore dev --logs                          # Non-interactive stdout logging
agentcore dev --invoke "Hello" --stream       # Direct invoke with streaming
```

**`agentcore dev` flags:**

| Flag | Description |
|------|-------------|
| `-p, --port <port>` | Port (default: 8080) |
| `-a, --agent <name>` | Agent to run |
| `-i, --invoke <prompt>` | Invoke running server |
| `-s, --stream` | Stream response (with `--invoke`) |
| `-l, --logs` | Non-interactive stdout logging |

### 2. Test Locally

While the dev server is running, invoke it directly:

```bash
# Invoke from within the dev command
agentcore dev --invoke "What is AWS?" --stream

# Or use the invoke command against a running dev server
agentcore invoke "Hello, how are you?"

# With session ID for conversation continuity
agentcore invoke --session-id abc123 "Continue our chat"

# Start a fresh session
agentcore invoke --new-session "Start over"

# Stream response
agentcore invoke "Tell me a story" --stream
```

**`agentcore invoke` flags:**

| Flag | Description |
|------|-------------|
| `--prompt <text>` | Prompt text |
| `--agent <name>` | Specific agent |
| `--session-id <id>` | Continue specific session |
| `--new-session` | Start fresh session |
| `--stream` | Stream response |
| `--json` | JSON output |

### 3. Add Resources

Use `agentcore add` to add resources to your project:

```bash
agentcore add    # Interactive wizard — choose from agent, memory, identity, gateway, gateway-target
```

**Add memory:**
```bash
agentcore add memory \
  --name SharedMemory \
  --strategies SEMANTIC,SUMMARIZATION \
  --expiry 30
```

**Add identity (API key):**
```bash
agentcore add identity --name OpenAI --api-key sk-...
```

**Add identity (OAuth):**
```bash
agentcore add identity \
  --name MyOAuthProvider \
  --type oauth \
  --discovery-url https://idp.example.com/.well-known/openid-configuration \
  --client-id my-client-id \
  --client-secret my-client-secret \
  --scopes read,write
```

**Add gateway:**
```bash
agentcore add gateway --name MyGateway
```

**Add gateway target:**
```bash
agentcore add gateway-target \
  --name WeatherTools \
  --type mcp-server \
  --endpoint https://mcp.example.com/mcp \
  --gateway MyGateway
```

This modifies `agentcore/agentcore.json` with the resource specifications. Run `agentcore deploy` after adding resources to provision them in AWS.

### 4. Deploy to AWS

```bash
agentcore deploy
agentcore deploy -y --progress        # Auto-confirm with real-time progress
agentcore deploy -v --json            # Verbose JSON output
```

**`agentcore deploy` flags:**

| Flag | Description |
|------|-------------|
| `-y, --yes` | Auto-confirm prompts |
| `--progress` | Real-time progress |
| `-v, --verbose` | Resource-level events |
| `--json` | JSON output |

This command:
- Builds your agent using AWS CodeBuild (default CodeZip, no Docker required locally)
- Creates necessary AWS resources (IAM roles, etc.)
- Deploys your agent to AgentCore Runtime
- Configures CloudWatch logging
- Provisions any added resources (memory, identity, gateway, targets)

### 5. Check Status

```bash
agentcore status
agentcore status --agent MyAgent
```

### 6. Test Deployed Agent

```bash
agentcore invoke "Tell me a joke"
agentcore invoke --agent MyAgent --stream "Hello"
```

### 7. Remove Resources / Clean Up

```bash
# Remove specific resources
agentcore remove agent --name MyAgent --force
agentcore remove memory --name SharedMemory
agentcore remove identity --name OpenAI
agentcore remove gateway --name MyGateway
agentcore remove gateway-target --name WeatherTools

# Remove everything
agentcore remove all --force

# Preview what would be removed
agentcore remove all --dry-run
```

---

## CLI Command Reference

### Project Lifecycle

| Command | Description |
|---------|-------------|
| `agentcore create` | Create a new AgentCore project |
| `agentcore dev` | Start local development server |
| `agentcore deploy` | Deploy infrastructure to AWS |
| `agentcore invoke` | Invoke local or deployed agents |
| `agentcore status` | Check deployment status |
| `agentcore validate` | Validate configuration files |
| `agentcore package` | Package agent artifacts without deploying |
| `agentcore update` | Check for CLI updates |

### Resource Management

| Command | Description |
|---------|-------------|
| `agentcore add agent` | Add an agent to the project |
| `agentcore add memory` | Add a memory resource |
| `agentcore add identity` | Add a credential (API key or OAuth) |
| `agentcore add gateway` | Add a gateway |
| `agentcore add gateway-target` | Add a gateway target |
| `agentcore remove <type> --name <name>` | Remove a resource |
| `agentcore remove all --force` | Remove all resources |

> Run `agentcore deploy` after `add` or `remove` to update resources in AWS.

### Configuration Files

| File | Description |
|------|-------------|
| `agentcore/agentcore.json` | Agent specs, memory, identity, remote tools |
| `agentcore/aws-targets.json` | Deployment targets (account, region) |
| `agentcore/.env.local` | API keys (gitignored) |
| `agentcore/cdk/` | CDK infrastructure |

---

## Development Best Practices

### Testing Changes
After every code change, test locally:
- The dev server auto-reloads on file save
- Use `agentcore dev --invoke "test message" --stream` to verify

### Typical Development Loop
1. Make code changes to your agent
2. Save the file (dev server auto-reloads)
3. Run `agentcore dev --invoke "test message" --stream`
4. Verify the response
5. Repeat until satisfied

### CI/CD Pipeline
```bash
agentcore validate
agentcore deploy -y --json
```

### Scripted Project Setup
```bash
agentcore create --name MyProject --defaults
cd MyProject
agentcore add memory --name SharedMemory --strategies SEMANTIC
agentcore deploy -y
```

---

## Troubleshooting

**Dev server won't start:**
- Verify entrypoint file exists (default: `app/<AgentName>/main.py`)
- Check for syntax errors in your code
- Ensure dependencies are installed

**Invoke fails:**
- Ensure dev server is running
- Check the server URL (default: `http://localhost:8080`)
- Verify payload format is valid JSON

**Deployment fails:**
- Verify AWS credentials: `aws sts get-caller-identity`
- Check you have required IAM permissions
- Ensure model access is enabled in Bedrock console
- Check CodeBuild logs in AWS console

**Port conflicts:**
- Dev server automatically finds next available port
- Check console output for actual port being used

---

## Quick Reference

```bash
# Install CLI
npm install -g @aws/agentcore

# Create project (interactive wizard)
agentcore create
cd my-project

# Create project (non-interactive with defaults)
agentcore create --name MyProject --defaults

# Start dev server
agentcore dev

# Test locally
agentcore dev --invoke "Hello" --stream

# Add resources
agentcore add memory --name MyMemory --strategies SEMANTIC
agentcore add gateway --name MyGateway
agentcore add identity --name OpenAI --api-key sk-...

# Deploy to AWS
agentcore deploy -y

# Check status
agentcore status

# Test deployed agent
agentcore invoke "Hello"

# Clean up
agentcore remove all --force
```
