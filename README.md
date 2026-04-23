# n8n Security Workflows

Ready-to-import n8n workflow templates for security operations automation. Built from real-world SOC experience reducing alert volume from 8,000 to 3,000 per week (65% reduction) and cutting mean triage time from 45 minutes to 5 minutes.

These workflows demonstrate how to combine n8n's visual automation with Claude API for intelligent alert triage, threat enrichment, and security reporting.

## Workflows

### 1. AI-Powered Alert Triage (`alert-triage-ai.json`)

Receives SIEM alerts via webhook, uses Claude API to classify them as False Positive, True Positive, or Needs Investigation, then routes accordingly. False positives are auto-closed via ticketing API. True positives trigger Slack escalation with enrichment context.

**Integrations:** SIEM (webhook), Claude API, Ticketing system (HTTP), Slack, Identity provider (HTTP)

**Required credentials:**
- Anthropic API key (Claude)
- Slack OAuth token
- Ticketing system API token
- Identity provider API token

---

### 2. Threat Intel Enrichment (`threat-intel-enrichment.json`)

Accepts IOCs (IP, domain, hash) via webhook, queries VirusTotal and AbuseIPDB in parallel, merges the results, and returns a unified enrichment report. Optionally posts findings to a Slack channel.

**Integrations:** VirusTotal API, AbuseIPDB API, Slack

**Required credentials:**
- VirusTotal API key
- AbuseIPDB API key
- Slack OAuth token (optional)

---

### 3. Daily Security Digest (`daily-security-digest.json`)

Runs daily at 8 AM, queries the SIEM for the last 24 hours of alert statistics, sends the data to Claude API for natural language summarization, and posts the digest to a Slack security channel. Includes total alerts, auto-closed count, escalated count, and top alert types.

**Integrations:** SIEM (HTTP), Claude API, Slack

**Required credentials:**
- SIEM API token
- Anthropic API key (Claude)
- Slack OAuth token

---

### 4. Certificate Expiry Monitor (`certificate-expiry-monitor.json`)

Runs daily, checks SSL certificates for a configurable list of domains, filters for certificates expiring within 30 days, and sends alerts to Slack and/or email.

**Integrations:** HTTP (certificate check), Slack, Email (SMTP)

**Required credentials:**
- Slack OAuth token
- SMTP credentials (optional)

---

### 5. New User Audit (`new-user-audit.json`)

Triggered by webhook from an identity provider on new user creation. Waits 24 hours, then verifies MFA enrollment and checks for privileged group membership. Alerts the security team if MFA is missing or if the user was added to privileged groups without an associated approval ticket.

**Integrations:** Identity provider (webhook + API), Ticketing system (HTTP), Slack

**Required credentials:**
- Identity provider API token
- Ticketing system API token
- Slack OAuth token

---

## Architecture

```
                           +------------------+
                           |   SIEM / IdP     |
                           |   (Webhooks)     |
                           +--------+---------+
                                    |
                                    v
                           +------------------+
                           |      n8n         |
                           |  (Orchestrator)  |
                           +--------+---------+
                                    |
              +---------------------+---------------------+
              |                     |                     |
              v                     v                     v
     +--------+--------+  +--------+--------+  +---------+-------+
     |   Claude API    |  |  Threat Intel   |  |   Ticketing     |
     |  (Classify /    |  |  (VirusTotal,   |  |   System        |
     |   Summarize)    |  |   AbuseIPDB)    |  |   (Auto-close)  |
     +-----------------+  +-----------------+  +-----------------+
              |                     |                     |
              +---------------------+---------------------+
                                    |
                                    v
                           +------------------+
                           |     Slack        |
                           |  (Alerts &       |
                           |   Digests)       |
                           +------------------+
```

n8n acts as the central orchestrator. Alerts flow in from SIEM webhooks, get classified by Claude API, enriched against threat intel sources, and routed to the appropriate destination -- auto-closure for false positives, Slack escalation for true positives.

## Installation

1. **Install n8n** (if not already running):
   ```bash
   npx n8n
   # or via Docker:
   docker run -it --rm -p 5678:5678 n8nio/n8n
   ```

2. **Import a workflow:**
   - Open n8n at `http://localhost:5678`
   - Go to Workflows > Add Workflow
   - Click the three-dot menu > Import from File
   - Select the desired `.json` file from the `workflows/` directory

3. **Configure credentials:**
   - Go to Settings > Credentials
   - Add credentials for each integration (Anthropic, Slack, VirusTotal, etc.)
   - Update the credential references in the imported workflow nodes

4. **Activate the workflow** once credentials are configured.

See [docs/setup-guide.md](docs/setup-guide.md) for detailed configuration instructions.

## Documentation

- [Setup Guide](docs/setup-guide.md) -- Prerequisites, import steps, credential configuration
- [Architecture](docs/architecture.md) -- System design, Claude API usage, integration points

## Blog Posts

These workflows are based on techniques described in:

- [Building an AI-Powered Alert Triage System with n8n and Claude](https://javiermorales.tech/blog/ai-alert-triage-n8n-claude/) -- How Claude API classifies and routes security alerts
- [The Autonomous SOC: AI Agents for Security Operations](https://javiermorales.tech/blog/autonomous-soc-ai-agents/) -- Multi-agent architecture for SOC automation

## Author

**Javier Morales** -- Staff Security Engineer

- Website: [javiermorales.tech](https://javiermorales.tech)
- GitHub: [@JAvito-GC](https://github.com/JAvito-GC)
- LinkedIn: [Javier Morales](https://linkedin.com/in/javier-morales-gc)

## License

MIT License. See [LICENSE](LICENSE) for details.
