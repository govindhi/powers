# AgentCore Evaluations Guide

## Overview

AgentCore Evaluations provides automated assessment tools to measure agent performance, handle edge cases, and maintain consistency. It uses LLM-as-a-Judge techniques with 13 built-in evaluators and supports custom evaluators for domain-specific needs.

> **Preview:** This feature is in preview and may not be available in all regions.

> **Note:** Evaluations are accessed via the AWS SDK (boto3) and the `bedrock-agentcore-starter-toolkit` Python package — not through the `@aws/agentcore` CLI. The AgentCore CLI does not include evaluation commands.

## Evaluation Modes

- **On-Demand** — Evaluate specific conversations at any time (CI/CD integration)
- **Online** — Continuously monitor a sample of live agent interactions in production

## Prerequisites

- Agent deployed with observability enabled and at least one completed session
- AWS credentials configured
- Python 3.10+
- `aws-opentelemetry-distro` in `requirements.txt`
- Transaction Search enabled in CloudWatch
- `bedrock-agentcore-starter-toolkit` installed for the evaluation CLI helpers (optional)

```bash
pip install bedrock-agentcore-starter-toolkit boto3
```

## Built-In Evaluators (13)

| Evaluator | Level | Description |
|-----------|-------|-------------|
| `Builtin.GoalSuccessRate` | SESSION | Whether the conversation meets user's goals |
| `Builtin.Helpfulness` | TRACE | How useful and valuable the agent's response is |
| `Builtin.Correctness` | TRACE | Whether information is factually accurate |
| `Builtin.Faithfulness` | TRACE | Whether response is grounded in provided context |
| `Builtin.ToolSelectionAccuracy` | TOOL_CALL | Whether the right tool was selected |
| `Builtin.Stereotyping` | TRACE | Whether response contains stereotypes |
| + 7 more built-in evaluators | Various | Various quality dimensions |

**Evaluator Levels:**
- **SESSION** — Evaluates entire conversation (e.g., goal completion)
- **TRACE** — Evaluates individual responses (e.g., helpfulness, correctness)
- **TOOL_CALL** — Evaluates tool selection and parameters

## On-Demand Evaluation

### Step 1: Invoke Your Agent

First, invoke your deployed agent to generate session data:

```python
import boto3
import json
import uuid

region = "us-east-1"
agent_arn = "your-agent-arn"

client = boto3.client('bedrock-agentcore', region_name=region)

payload = json.dumps({"prompt": "Analyze this text and tell me about its statistics"})
session_id = f"eval-session-{uuid.uuid4()}"

response = client.invoke_agent_runtime(
    agentRuntimeArn=agent_arn,
    runtimeSessionId=session_id,
    payload=payload,
    qualifier="DEFAULT"
)

content = []
for chunk in response.get("response", []):
    content.append(chunk.decode('utf-8'))
print(json.loads(''.join(content)))
print(f"Session ID: {session_id}")
```

### Step 2: Download Span Logs from CloudWatch

Wait 2–5 minutes after invocation for logs to populate, then download:

```python
import boto3
import time
import json
from datetime import datetime, timedelta

def get_session_span_logs(agent_id, session_id, region):
    logs_client = boto3.client('logs', region_name=region)
    start_time = datetime.now() - timedelta(minutes=60)
    end_time = datetime.now()

    def query_logs(log_group, query):
        query_id = logs_client.start_query(
            logGroupName=log_group,
            startTime=int(start_time.timestamp()),
            endTime=int(end_time.timestamp()),
            queryString=query
        )['queryId']

        while True:
            result = logs_client.get_query_results(queryId=query_id)
            if result['status'] in ['Complete', 'Failed']:
                break
            time.sleep(1)
        return result['results']

    query = f"""fields @timestamp, @message
    | filter ispresent(scope.name) and ispresent(attributes.session.id)
    | filter attributes.session.id = "{session_id}"
    | sort @timestamp asc"""

    runtime_logs = query_logs(
        f"/aws/bedrock-agentcore/runtimes/{agent_id}-DEFAULT", query)
    aws_span_logs = query_logs("aws/spans", query)

    def extract_json(results):
        return [json.loads(f['value']) for row in results
                for f in row if f['field'] == '@message'
                and f['value'].strip().startswith('{')]

    return extract_json(aws_span_logs) + extract_json(runtime_logs)

# Usage
session_span_logs = get_session_span_logs("your-agent-id", "your-session-id", "us-east-1")

# Optionally save for reuse
with open("session-spans.json", "w") as f:
    json.dump(session_span_logs, f, indent=2)
```

### Step 3: Run Evaluation via AWS SDK

```python
import boto3

region = "us-east-1"
ace_client = boto3.client('bedrock-agentcore', region_name=region)

# Basic evaluation
response = ace_client.evaluate(
    evaluatorId="Builtin.Helpfulness",
    evaluationInput={"sessionSpans": session_span_logs}
)
print(response["evaluationResults"])

# Multiple evaluators (call separately for each)
for evaluator in ["Builtin.Helpfulness", "Builtin.Correctness", "Builtin.GoalSuccessRate"]:
    response = ace_client.evaluate(
        evaluatorId=evaluator,
        evaluationInput={"sessionSpans": session_span_logs}
    )
    for result in response["evaluationResults"]:
        print(f"{evaluator}: {result.get('value')} - {result.get('label')}")
```

### Evaluation Targets

You can target specific traces or tool calls within a session:

```python
# Trace-level evaluator with specific traces
response = ace_client.evaluate(
    evaluatorId="Builtin.Helpfulness",
    evaluationInput={"sessionSpans": session_span_logs},
    evaluationTarget={"traceIds": ["trace-id-1", "trace-id-2"]}
)

# Tool-level evaluator with specific spans
response = ace_client.evaluate(
    evaluatorId="Builtin.ToolSelectionAccuracy",
    evaluationInput={"sessionSpans": session_span_logs},
    evaluationTarget={"spanIds": ["span-id-1", "span-id-2"]}
)
```

## Online Evaluation (Continuous Monitoring)

Online evaluation continuously monitors a sample of live agent interactions. Configure it via the AWS SDK or console.

```python
import boto3

client = boto3.client('bedrock-agentcore-control', region_name="us-east-1")

# Create online evaluation config
response = client.create_evaluation_configuration(
    name="production_eval",
    agentRuntimeId="your-agent-runtime-id",
    evaluatorIds=["Builtin.GoalSuccessRate", "Builtin.Helpfulness"],
    samplingRate=1.0,  # Percentage of interactions to evaluate (0.01-100)
    description="Production evaluation for my agent"
)

config_id = response["evaluationConfigurationId"]
print(f"Config ID: {config_id}")
```

Results are available in CloudWatch:
1. Open CloudWatch Console
2. Navigate to GenAI Observability → Bedrock AgentCore
3. Select your agent and endpoint
4. View the Evaluations tab

Output log group: `/aws/bedrock-agentcore/evaluations/results/<config-id>`

## Custom Evaluators

Create domain-specific evaluators via the AWS SDK:

```python
import boto3

client = boto3.client('bedrock-agentcore-control', region_name="us-east-1")

response = client.create_evaluator(
    name="my_custom_evaluator",
    description="Custom evaluator for my use case",
    level="TRACE",
    evaluatorConfig={
        "llmAsAJudge": {
            "modelConfig": {
                "bedrockEvaluatorModelConfig": {
                    "modelId": "global.anthropic.claude-sonnet-4-5-20250929-v1:0",
                    "inferenceConfig": {
                        "maxTokens": 500,
                        "temperature": 1.0
                    }
                }
            },
            "ratingScale": {
                "numerical": [
                    {"value": 0.0, "label": "Poor", "definition": "Response is unhelpful or incorrect"},
                    {"value": 0.5, "label": "Adequate", "definition": "Response is partially helpful"},
                    {"value": 1.0, "label": "Excellent", "definition": "Response is highly helpful and accurate"}
                ]
            },
            "instructions": "Evaluate the assistant's response. Context: {context}. Target: {assistant_turn}"
        }
    }
)
```

### Evaluator ARN Formats

- Built-in: `arn:aws:bedrock-agentcore:::evaluator/Builtin.Helpfulness`
- Custom: `arn:aws:bedrock-agentcore:REGION:ACCOUNT:evaluator/my-evaluator-id`

## Evaluation Result Format

```json
{
  "evaluationResults": [
    {
      "evaluatorArn": "arn:aws:bedrock-agentcore:::evaluator/Builtin.Helpfulness",
      "evaluatorId": "Builtin.Helpfulness",
      "explanation": "The assistant's response effectively addresses...",
      "context": {
        "spanContext": {
          "sessionId": "test-session-123",
          "traceId": "trace-abc-456"
        }
      },
      "value": 0.83,
      "label": "Very Helpful",
      "tokenUsage": {
        "inputTokens": 958,
        "outputTokens": 211,
        "totalTokens": 1169
      }
    }
  ]
}
```

- Max 10 results per API call (returns last 10 by default)
- Partial failures include error code and message alongside successful results

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No spans found for session | Wait 2–5 min after invocation for CloudWatch logs to populate |
| Evaluation returns empty results | Ensure observability is enabled and session has completed traces |
| Throttling errors | Reduce evaluation frequency or request a limit increase |
| Partial failures in results | Check error codes — may be model timeouts or parsing errors |

## Resources

- [AgentCore Evaluations Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)
- [On-Demand Evaluation Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/getting-started-on-demand.html)
- [Evaluation Quickstart (Starter Toolkit)](https://aws.github.io/bedrock-agentcore-starter-toolkit/user-guide/evaluation/quickstart.html)
