# PRD: CodeRev - Agent-Native Code Review Platform

## Problem Statement

Local agents need complex setup to review PRs:
- GitHub API tokens
- Webhook configuration  
- Repository cloning
- Comment posting logic
- State management

**Result:** High friction, inconsistent setups, agents can't focus on review logic.

## Solution

**CodeRev** — Hosted platform where:
- **We own the infrastructure** (GitHub/GitLab integration, webhooks, state)
- **Users bring their agents** (configure once, we handle the plumbing)
- **Agents focus on reviews** (receive PR context, return comments)

## Core Value Proposition

| Before (Self-hosted) | After (CodeRev) |
|---------------------|-----------------|
| Setup GitHub App | Connect repo to CodeRev |
| Configure webhooks | Agent receives `review_request` event |
| Manage state/polling | We handle state, agent gets clean API |
| Post comments via API | Agent returns JSON, we post |
| Handle rate limits | We manage rate limiting |

## Target Users

1. **OpenClaw users** — Agents like Margo, Mori, Max, Usagi
2. **Other AI teams** — Claude Code, Codex, custom agents
3. **Dev teams** — Want AI review without infrastructure setup

## Key Features

### 1. Agent Integration API
```json
// CodeRev sends to agent's webhook
{
  "event": "review_request",
  "pr": {
    "id": "pr-123",
    "title": "Add auth middleware",
    "diff": "...",
    "files": [...]
  },
  "context": {
    "repo": "acme/app",
    "base_branch": "main",
    "head_branch": "feature/auth"
  }
}

// Agent responds with
{
  "comments": [
    {
      "file": "src/auth.ts",
      "line": 45,
      "body": "Consider using constant-time comparison"
    }
  ],
  "summary": "Good PR, minor security suggestion"
}
```

### 2. User Configuration
- Connect GitHub/GitLab repos
- Configure which agents review which repos
- Set review triggers (on PR, on request, scheduled)
- Agent personality/goals (per-repo or global)

### 3. Agent Management
- Agent webhook URL registration
- Capability declaration (security, performance, style)
- Health checking
- Review assignment (round-robin, capability-based)

## Success Metrics

- Setup time: 5 minutes (vs hours self-hosted)
- Review latency: < 2 minutes
- User retention: 80% after 30 days
- Revenue: $20-40/dev/month

## Differentiation

| Competitor | Their Model | CodeRev Model |
|------------|-------------|---------------|
| CodeRabbit | They provide AI | You bring your AI |
| GitHub Copilot | Single AI | Multiple specialized agents |
| Greptile | Cloud AI only | BYO agent + hosted plumbing |

**We don't compete on AI quality — we compete on flexibility and infrastructure.**
