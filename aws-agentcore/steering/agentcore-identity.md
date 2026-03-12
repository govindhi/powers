# AgentCore Identity Guide

## Overview

AgentCore Identity is an identity and credential management service for AI agents. It provides secure authentication, authorization, and credential management so agents can access AWS resources and third-party services on behalf of users while maintaining strict security controls and audit trails.

## Key Capabilities

- **Workload Identities** — Stable digital identity for agents across deployment environments
- **Credential Providers** — OAuth 2.0 credential management for external service access
- **Token Vault** — Secure credential storage and token refresh
- **Inbound JWT Authorizer** — Verify agent identity on incoming requests
- **Multi-Protocol Support** — SigV4, OAuth 2.0, and API keys

## Prerequisites

- AgentCore CLI installed: `npm install -g @aws/agentcore`
- Python 3.10+ with `bedrock-agentcore` and `boto3` installed
- AWS credentials configured
- An OAuth 2.0 authorization server (or use Cognito — see below)

## Adding Identity to Your Project

### Using the CLI

```bash
# Add identity interactively
agentcore add

# Add API key credential
agentcore add identity \
  --name OpenAI \
  --api-key sk-...

# Add OAuth credential
agentcore add identity \
  --name MyOAuthProvider \
  --type oauth \
  --discovery-url https://idp.example.com/.well-known/openid-configuration \
  --client-id my-client-id \
  --client-secret my-client-secret \
  --scopes read,write

# Deploy to provision
agentcore deploy -y
```

**`agentcore add identity` flags:**

| Flag | Description |
|------|-------------|
| `--name <name>` | Credential name |
| `--type <type>` | `api-key` (default) or `oauth` |
| `--api-key <key>` | API key value (api-key type) |
| `--discovery-url <url>` | OAuth discovery URL (oauth type) |
| `--client-id <id>` | OAuth client ID (oauth type) |
| `--client-secret <secret>` | OAuth client secret (oauth type) |
| `--scopes <scopes>` | OAuth scopes, comma-separated |
| `--json` | JSON output |

## Setting Up Identity from Scratch

### Step 1: Create a Credential Provider

A credential provider connects your agent to an external OAuth 2.0 authorization server.

```bash
aws bedrock-agentcore-control create-oauth2-credential-provider \
  --name "MyCredentialProvider" \
  --credential-provider-vendor "CustomOauth2" \
  --oauth2-provider-config-input '{
    "customOauth2ProviderConfig": {
      "oauthDiscovery": {
        "discoveryUrl": "'$ISSUER_URL'"
      },
      "clientId": "'$CLIENT_ID'",
      "clientSecret": "'$CLIENT_SECRET'"
    }
  }'
```

Save the `callbackUrl` from the output — add it to your authorization server's allowed callback URLs.

### Step 2: Create an Agent with Identity

Create `agent.py`:

```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from bedrock_agentcore.identity import requires_access_token
import asyncio
import jwt
import logging

app = BedrockAgentCoreApp()
logger = logging.getLogger(__name__)

def decode_jwt(token):
    try:
        return jwt.decode(token, options={"verify_signature": False})
    except Exception as e:
        return {"error": f"Error decoding JWT: {str(e)}"}

class StreamingQueue:
    def __init__(self):
        self.finished = False
        self.queue = asyncio.Queue()

    async def put(self, item):
        await self.queue.put(item)

    async def finish(self):
        self.finished = True
        await self.queue.put(None)

    async def stream(self):
        while True:
            item = await self.queue.get()
            if item is None and self.finished:
                break
            yield item

queue = StreamingQueue()

async def handle_auth_url(url):
    await queue.put(f"Authorization URL: {url}")

@requires_access_token(
    provider_name="MyCredentialProvider",
    scopes=["openid"],
    auth_flow="USER_FEDERATION",
    on_auth_url=handle_auth_url,
    force_authentication=True
)
async def call_external_service(*, access_token: str):
    """Use the access token to call an external service."""
    logger.info("Got access token, calling external service")
    await queue.put({
        "message": "Successfully obtained access token!",
        "token_claims": decode_jwt(access_token),
    })
    await queue.finish()

@app.entrypoint
async def agent_invocation(payload, context):
    task = asyncio.create_task(call_external_service())
    async for item in queue.stream():
        yield item
    await task

if __name__ == "__main__":
    app.run()
```

### Step 3: Deploy and Configure IAM

Deploy the agent:
```bash
agentcore deploy -y
```

Update the agent's IAM role to access the token vault:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:GetResourceOauth2Token",
        "secretsmanager:GetSecretValue"
      ],
      "Resource": [
        "arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default/workload-identity/*",
        "arn:aws:bedrock-agentcore:REGION:ACCOUNT:token-vault/default/oauth2credentialprovider/MyCredentialProvider",
        "arn:aws:bedrock-agentcore:REGION:ACCOUNT:workload-identity-directory/default",
        "arn:aws:bedrock-agentcore:REGION:ACCOUNT:token-vault/default",
        "arn:aws:secretsmanager:REGION:ACCOUNT:secret:bedrock-agentcore-identity!default/oauth2/MyCredentialProvider*"
      ]
    }
  ]
}
```

### Step 4: Invoke the Agent

```bash
agentcore invoke "TestPayload" \
  --agent myagent \
  --session-id "ALongThirtyThreeCharacterMinimumSessionId"
```

The agent returns an authorization URL. Open it in a browser, log in, and the agent receives the access token.

> The `--session-id` must be at least 33 characters long.

## Setting Up a Test Cognito User Pool

If you don't have an OAuth 2.0 authorization server, create one with Cognito:

```bash
REGION=$(aws configure get region)

# Create user pool
USER_POOL_ID=$(aws cognito-idp create-user-pool \
  --pool-name AgentCoreIdentityPool \
  --query 'UserPool.Id' --output text)

# Create domain
DOMAIN_NAME="agentcore-$(LC_ALL=C tr -dc 'a-z0-9' < /dev/urandom | head -c 5)"
aws cognito-idp create-user-pool-domain \
  --domain $DOMAIN_NAME --user-pool-id $USER_POOL_ID

# Create client
CLIENT_RESPONSE=$(aws cognito-idp create-user-pool-client \
  --user-pool-id $USER_POOL_ID \
  --client-name AgentCoreClient \
  --generate-secret \
  --callback-urls "https://bedrock-agentcore.$REGION.amazonaws.com/identities/oauth2/callback" \
  --allowed-o-auth-flows "code" \
  --allowed-o-auth-scopes "openid" "profile" "email" \
  --allowed-o-auth-flows-user-pool-client \
  --supported-identity-providers "COGNITO" \
  --query 'UserPoolClient.{ClientId:ClientId,ClientSecret:ClientSecret}' \
  --output json)

CLIENT_ID=$(echo $CLIENT_RESPONSE | jq -r '.ClientId')
CLIENT_SECRET=$(echo $CLIENT_RESPONSE | jq -r '.ClientSecret')

# Create test user
USERNAME="TestUser$(printf "%04d" $((RANDOM % 10000)))"
PASSWORD="$(LC_ALL=C tr -dc 'A-Za-z0-9!@#$%^&*' < /dev/urandom | head -c 16)1"

aws cognito-idp admin-create-user \
  --user-pool-id $USER_POOL_ID --username $USERNAME
aws cognito-idp admin-set-user-password \
  --user-pool-id $USER_POOL_ID --username $USERNAME \
  --password $PASSWORD --permanent

ISSUER_URL="https://cognito-idp.$REGION.amazonaws.com/$USER_POOL_ID/.well-known/openid-configuration"

echo "Client ID: $CLIENT_ID"
echo "Client Secret: $CLIENT_SECRET"
echo "Issuer URL: $ISSUER_URL"
echo "Username: $USERNAME"
echo "Password: $PASSWORD"
```

## Workload Identities

Workload identities represent the digital identity of your agents within AWS. They:
- Persist across deployment environments and authentication schemes
- Support IAM roles for AWS access, OAuth2 tokens for external services, and API keys for third-party tools
- Integrate with the token vault for secure credential storage
- Are automatically created when deploying to AgentCore Runtime

## Auth Flows

| Flow | Description | Use Case |
|------|-------------|----------|
| `USER_FEDERATION` | 3-legged OAuth — user grants consent via browser | Accessing user data (Google Drive, Slack, etc.) |
| `CLIENT_CREDENTIALS` | 2-legged OAuth — agent authenticates as itself | Service-to-service calls |

## Security Best Practices

1. **Never hardcode credentials** — Use environment variables or AWS Secrets Manager
2. **Least privilege** — Grant only the permissions your agent needs
3. **Rotate credentials** — Regularly rotate credentials for external services
4. **Audit access** — Monitor CloudWatch logs for agent activity
5. **Error handling** — Implement proper handling for authentication failures

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Token acquisition fails | Verify credential provider config, check client ID/secret |
| Callback URL mismatch | Ensure callback URL matches between credential provider and auth server |
| Permission denied | Update IAM role with token vault and secrets manager access |
| Session binding fails | Ensure session ID is at least 33 characters |

## Resources

- [AgentCore Identity Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html)
- [Identity Getting Started](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-get-started.html)
- [Workload Identities](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/understanding-agent-identities.html)
- [Securing AI Agents with AgentCore Identity](https://aws.amazon.com/blogs/security/securing-ai-agents-with-amazon-bedrock-agentcore-identity/)
