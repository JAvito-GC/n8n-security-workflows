# Architecture

## Overview

n8n serves as the central orchestration layer, connecting security tools and AI capabilities into automated workflows. Each workflow is self-contained and can be deployed independently.

## System Diagram

```
+------------------------------------------------------------------+
|                        DATA SOURCES                               |
|                                                                   |
|  +--------+   +-----------+   +----------+   +----------------+  |
|  |  SIEM  |   | Identity  |   | Ticketing|   | DNS/SSL        |  |
|  | (alerts,|   | Provider  |   | System   |   | (certificates) |  |
|  |  stats) |   | (users,   |   | (tickets)|   |                |  |
|  |         |   |  groups,  |   |          |   |                |  |
|  |         |   |  MFA)     |   |          |   |                |  |
|  +----+----+   +-----+-----+   +----+-----+   +-------+--------+  |
|       |              |              |                  |           |
+-------+--------------+--------------+------------------+-----------+
        |              |              |                  |
        v              v              v                  v
+------------------------------------------------------------------+
|                          n8n                                      |
|                    (Orchestrator)                                 |
|                                                                   |
|  +--------------------+  +--------------------+                   |
|  | Webhook Triggers   |  | Schedule Triggers  |                   |
|  | - Alert ingestion  |  | - Daily digest     |                   |
|  | - IOC enrichment   |  | - Cert monitoring  |                   |
|  | - New user events  |  |   (cron-based)     |                   |
|  +--------+-----------+  +--------+-----------+                   |
|           |                       |                               |
|           v                       v                               |
|  +--------------------------------------------+                  |
|  |          Processing Pipeline                |                  |
|  |                                             |                  |
|  |  1. Data extraction (Set nodes)             |                  |
|  |  2. Enrichment (HTTP requests)              |                  |
|  |  3. AI classification (Claude API)          |                  |
|  |  4. Conditional routing (IF nodes)          |                  |
|  |  5. Action execution (HTTP/Slack/Email)     |                  |
|  +--------------------------------------------+                  |
|           |                                                       |
+------------------------------------------------------------------+
            |
            v
+------------------------------------------------------------------+
|                       OUTPUTS                                     |
|                                                                   |
|  +---------+   +----------+   +--------+   +------------------+  |
|  |  Slack  |   | Ticketing|   | Email  |   | Webhook Response |  |
|  | (alerts,|   | (auto-   |   | (cert  |   | (enrichment     |  |
|  |  digest)|   |  close)  |   |  expiry)|   |  results)       |  |
|  +---------+   +----------+   +--------+   +------------------+  |
+------------------------------------------------------------------+
```

## Claude API Integration

Claude (via Anthropic API) is used in two workflows:

### Alert Triage Classification

The alert triage workflow sends alert data to Claude with a system prompt that defines the classification categories (FALSE_POSITIVE, TRUE_POSITIVE, NEEDS_INVESTIGATION). Claude responds with structured JSON containing the classification, confidence score, reasoning, and recommended action.

```
Alert payload  -->  Claude API  -->  JSON response
                    (system prompt       |
                     defines SOC         +-- classification
                     analyst role)       +-- confidence (0-100)
                                         +-- reasoning
                                         +-- recommended_action
```

Key design decisions:
- Temperature set to 0.1 for consistent, deterministic classifications
- Max tokens capped at 500 to keep responses focused
- System prompt explicitly requests JSON output format
- Identity enrichment data is included in the prompt for context

### Daily Digest Summarization

The daily digest workflow sends raw SIEM statistics to Claude with a prompt requesting a natural language summary suitable for Slack. Claude transforms numbers into actionable insights.

```
SIEM stats  -->  Claude API  -->  Natural language summary
                 (system prompt       |
                  defines analyst     +-- Executive summary
                  writing style)      +-- Key metrics
                                      +-- Trends/concerns
                                      +-- Recommended focus
```

Key design decisions:
- Temperature set to 0.3 for slight variation in writing style
- Max tokens set to 800 to allow comprehensive summaries
- Output formatted for Slack (bold, bullets, plain text)

## Integration Points

| Integration | Protocol | Auth Method | Used By |
|-------------|----------|-------------|---------|
| SIEM | REST API (webhook out, HTTP in) | API token (Header Auth) | Alert triage, Daily digest |
| Claude (Anthropic) | REST API | API key | Alert triage, Daily digest |
| Slack | REST API (Bot) | OAuth token | All workflows |
| Identity Provider | REST API | API token (Header Auth) | Alert triage, New user audit |
| Ticketing System | REST API | API token (Header Auth) | Alert triage, New user audit |
| VirusTotal | REST API | API key (Header) | Threat intel enrichment |
| AbuseIPDB | REST API | API key (Header) | Threat intel enrichment |
| SMTP | SMTP | Username/Password | Certificate monitor |

## Data Flow Patterns

### Event-Driven (Webhook)

```
External event --> n8n webhook --> process --> act --> respond
```

Used by: Alert triage, Threat intel enrichment, New user audit

### Scheduled (Cron)

```
Timer fires --> n8n queries data --> process --> notify
```

Used by: Daily security digest, Certificate expiry monitor

### Parallel Enrichment

```
Input --> split --> [API 1] --> merge --> process
                --> [API 2] -->
```

Used by: Threat intel enrichment (VirusTotal + AbuseIPDB), New user audit (MFA + Groups)

## Error Handling

- HTTP request nodes use `continueOnFail: true` where appropriate (certificate checks)
- Timeouts are set on all external API calls (10-30 seconds)
- Workflows can be configured with n8n's built-in retry and error handling settings
- Failed executions are logged in n8n's execution history for debugging
