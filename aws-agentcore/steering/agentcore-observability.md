# AgentCore Observability Guide

## Overview

AgentCore Observability helps you trace, debug, and monitor agent performance in production. It provides detailed visualizations of each step in the agent workflow, real-time dashboards via Amazon CloudWatch, and telemetry in standardized OpenTelemetry (OTEL) format for integration with your existing monitoring stack.

## Key Metrics

- Session count, latency, duration
- Token usage and error rates
- Rich metadata tagging and filtering
- Built-in metrics for agents, gateway, and memory resources

## Prerequisites

- AWS account with credentials configured
- Python 3.10+
- CloudWatch Transaction Search enabled (one-time setup)
- `aws-opentelemetry-distro` (ADOT) in your `requirements.txt`
- Agent framework configured to emit traces (e.g., `strands-agents[otel]`)

## One-Time Setup: Enable Transaction Search

### Option 1: Using the API

```bash
# Create resource policy for span ingestion
aws logs put-resource-policy \
  --policy-name AgentCoreSpanPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Sid": "TransactionSearchXRayAccess",
      "Effect": "Allow",
      "Principal": {"Service": "xray.amazonaws.com"},
      "Action": "logs:PutLogEvents",
      "Resource": [
        "arn:aws:logs:REGION:ACCOUNT:log-group:aws/spans:*",
        "arn:aws:logs:REGION:ACCOUNT:log-group:/aws/application-signals/data:*"
      ],
      "Condition": {
        "ArnLike": {"aws:SourceArn": "arn:aws:xray:REGION:ACCOUNT:*"},
        "StringEquals": {"aws:SourceAccount": "ACCOUNT"}
      }
    }]
  }'

# Configure trace destination
aws xray update-trace-segment-destination --destination CloudWatchLogs

# Optional: Configure sampling percentage
aws xray update-indexing-rule --name "Default" \
  --rule '{"Probabilistic": {"DesiredSamplingPercentage": 100}}'
```

### Option 2: Using the CloudWatch Console

1. Open CloudWatch console → Setup → Settings
2. Select X-Ray traces tab
3. In Transaction Search section, choose View settings → Edit
4. Enable Transaction Search
5. Select "For X-Ray users" and set sampling percentage
6. Save and wait for "Ingest OpenTelemetry spans" to show Enabled

## For AgentCore Runtime-Hosted Agents

Agents deployed to AgentCore Runtime get automatic instrumentation with minimal configuration.

### Create Agent with Observability

```python
from strands import Agent, tool
from strands_tools import calculator
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from strands.models import BedrockModel

app = BedrockAgentCoreApp()

@tool
def weather():
    """Get weather"""
    return "sunny"

model = BedrockModel(model_id="us.anthropic.claude-sonnet-4-5-20250929-v1:0")
agent = Agent(
    model=model,
    tools=[calculator, weather],
    system_prompt="You're a helpful assistant."
)

@app.entrypoint
def invoke(payload):
    user_input = payload.get("prompt")
    response = agent(user_input)
    return response.message['content'][0]['text']

if __name__ == "__main__":
    app.run()
```

### Deploy and Invoke

```bash
agentcore deploy -y
agentcore invoke "How is the weather now?"
```

Traces are automatically sent to CloudWatch. View them in the GenAI Observability dashboard.

## For Non-Runtime-Hosted Agents

For agents running outside AgentCore Runtime, configure OTEL environment variables manually.

### Configure Environment Variables

```bash
# AWS config
export AWS_REGION=us-east-1

# OpenTelemetry config
export AGENT_OBSERVABILITY_ENABLED=true
export OTEL_PYTHON_DISTRO=aws_distro
export OTEL_PYTHON_CONFIGURATOR=aws_configurator
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_LOGS_HEADERS=x-aws-log-group=YOUR-LOG-GROUP,x-aws-log-stream=YOUR-LOG-STREAM,x-aws-metric-namespace=YOUR-NAMESPACE
export OTEL_RESOURCE_ATTRIBUTES=service.name=YOUR-AGENT-NAME
```

### Install Dependencies

```bash
pip install 'strands-agents[otel]' aws-opentelemetry-distro
```

### Create and Run Agent

```python
from strands import Agent
from strands_tools import http_request

agent = Agent(
    system_prompt="You are a weather assistant with HTTP capabilities.",
    tools=[http_request],
)

response = agent("What's the weather like in Seattle?")
print(response)
```

Run with automatic instrumentation:
```bash
opentelemetry-instrument python agent.py
```

### Session Correlation

To correlate traces across multiple agent runs:
```python
from opentelemetry import baggage, context

ctx = baggage.set_baggage("session.id", "user-session-123")
```

Run:
```bash
opentelemetry-instrument python agent.py --session-id "user-session-123"
```

## Viewing Observability Data

### GenAI Observability Dashboard

1. Open CloudWatch console
2. Navigate to GenAI Observability → Bedrock AgentCore
3. Views available:
   - **Agents View** — All agents (on and off runtime), runtime metrics, sessions, traces
   - **Sessions View** — All sessions across agents
   - **Trace View** — Traces, spans, trajectory, and timeline

### CloudWatch Logs

- **Standard logs:** `/aws/bedrock-agentcore/runtimes/<agent_id>-<endpoint_name>/[runtime-logs]`
- **OTEL structured logs:** `/aws/bedrock-agentcore/runtimes/<agent_id>-<endpoint_name>/runtime-logs`

### Traces and Spans

1. CloudWatch console → Transaction Search
2. Location: `/aws/spans/default`
3. Filter by service name or other criteria
4. Select a trace to view the execution graph

### Metrics

1. CloudWatch console → Metrics
2. Browse to `bedrock-agentcore` namespace

## Best Practices

1. **Start simple** — Default observability captures most critical metrics automatically
2. **Configure for stage** — Tailor observability to your development phase
3. **Consistent naming** — Establish naming conventions for services, spans, and attributes
4. **Filter sensitive data** — Prevent exposure of confidential information in attributes
5. **Set up alerts** — Configure CloudWatch alarms for potential issues

## Find Your Resources

| Resource | Location |
|----------|----------|
| Agent Logs | CloudWatch → Log groups → `/aws/bedrock-agentcore/runtimes/{agent-id}-DEFAULT` |
| Container Images | ECR → Repositories → `bedrock-agentcore-{agent-name}` |
| Build Logs | CodeBuild → Build history |
| IAM Role | IAM → Roles → Search for "BedrockAgentCore" |

## Resources

- [AgentCore Observability Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Get Started with Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-get-started.html)
- [View Observability Data](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-view-data.html)
