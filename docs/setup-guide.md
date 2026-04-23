# Setup Guide

## Prerequisites

- **n8n** v1.30+ (self-hosted or cloud)
- **Anthropic API key** for Claude-powered workflows (alert triage, daily digest)
- **Slack app** with bot token and channel posting permissions
- **SIEM** with REST API access (for alert stats and webhook integration)
- **Identity provider** with API access (Okta, Azure AD, etc.)
- **VirusTotal API key** (free tier works for low volume)
- **AbuseIPDB API key** (free tier: 1000 checks/day)

## Importing Workflows

1. Open n8n at your instance URL (default: `http://localhost:5678`)
2. Navigate to **Workflows** in the left sidebar
3. Click **Add Workflow**
4. Click the three-dot menu (top right) and select **Import from File**
5. Select the `.json` file from the `workflows/` directory
6. The workflow will appear with all nodes pre-configured
7. Repeat for each workflow you want to use

## Configuring Credentials

Each workflow references credentials by placeholder IDs. You need to create matching credentials in n8n and update the node references.

### Anthropic API (Claude)

Used by: `alert-triage-ai.json`, `daily-security-digest.json`

1. Go to **Settings > Credentials > Add Credential**
2. Search for "Anthropic" (requires `@n8n/n8n-nodes-langchain` community node)
3. Enter your Anthropic API key
4. Name it "Anthropic API"
5. Save and update the Claude nodes in each workflow to use this credential

### Slack

Used by: all workflows

1. Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps)
2. Add bot scopes: `chat:write`, `channels:read`
3. Install the app to your workspace
4. Copy the Bot User OAuth Token
5. In n8n: **Settings > Credentials > Add Credential > Slack API**
6. Paste the bot token
7. Name it "Slack Security Bot"

### HTTP Header Auth (SIEM, Identity Provider, Ticketing)

Used by: `alert-triage-ai.json`, `daily-security-digest.json`, `new-user-audit.json`

For each service that uses API token authentication:

1. Go to **Settings > Credentials > Add Credential > Header Auth**
2. Set the header name (typically `Authorization`)
3. Set the header value (typically `Bearer YOUR_TOKEN` or `Token YOUR_TOKEN`)
4. Name it according to the service (e.g., "SIEM API Token", "Identity Provider API")

### VirusTotal

Used by: `threat-intel-enrichment.json`

1. Create a Header Auth credential
2. Header name: `x-apikey`
3. Header value: your VirusTotal API key
4. Name it "VirusTotal API Key"

### AbuseIPDB

Used by: `threat-intel-enrichment.json`

1. Create a Header Auth credential
2. Header name: `Key`
3. Header value: your AbuseIPDB API key
4. Name it "AbuseIPDB API Key"

### SMTP (Email)

Used by: `certificate-expiry-monitor.json`

1. Go to **Settings > Credentials > Add Credential > SMTP**
2. Enter your SMTP server, port, username, and password
3. Name it "SMTP Credentials"

## Environment Variables

Set these environment variables in your n8n instance (via `.env` file, Docker environment, or n8n settings):

```bash
# SIEM
SIEM_API_URL=https://your-siem.example.com

# Identity Provider
IDENTITY_PROVIDER_URL=https://your-idp.example.com

# Ticketing System
TICKETING_URL=https://your-tickets.example.com

# Slack Channels
SLACK_SECURITY_CHANNEL=#security-alerts
SLACK_THREAT_INTEL_CHANNEL=#threat-intel

# Certificate Monitoring
MONITORED_DOMAINS=example.com,app.example.com,api.example.com

# Email (for certificate alerts)
SECURITY_EMAIL=security@example.com
```

### Setting Environment Variables in Docker

```bash
docker run -it --rm \
  -p 5678:5678 \
  -e SIEM_API_URL=https://your-siem.example.com \
  -e IDENTITY_PROVIDER_URL=https://your-idp.example.com \
  -e TICKETING_URL=https://your-tickets.example.com \
  -e SLACK_SECURITY_CHANNEL=#security-alerts \
  -e MONITORED_DOMAINS=example.com,app.example.com \
  n8nio/n8n
```

## Activating Workflows

After importing and configuring credentials:

1. Open each workflow
2. Click the toggle in the top right to activate it
3. Webhook-based workflows will display their URL (copy this to configure your SIEM/IdP)
4. Schedule-based workflows will start running at the configured time

## Testing

### Webhook Workflows

Send a test request using curl:

```bash
# Alert Triage
curl -X POST http://localhost:5678/webhook/alert-triage \
  -H "Content-Type: application/json" \
  -d '{
    "alert_id": "TEST-001",
    "title": "Failed login from known IP",
    "severity": "low",
    "source": "okta",
    "description": "User failed login attempt from office IP range"
  }'

# Threat Intel Enrichment
curl -X POST http://localhost:5678/webhook/enrich-ioc \
  -H "Content-Type: application/json" \
  -d '{
    "ioc": "8.8.8.8",
    "type": "ip"
  }'

# New User Audit
curl -X POST http://localhost:5678/webhook/new-user-audit \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test-user-001",
    "username": "jdoe",
    "email": "jdoe@example.com",
    "department": "Engineering"
  }'
```

### Schedule Workflows

Use n8n's "Execute Workflow" button to trigger a manual run and verify the output before waiting for the scheduled time.
