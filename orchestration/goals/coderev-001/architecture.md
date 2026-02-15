# Architecture: CodeRev Platform

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CodeRev Platform                               │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │  GitHub App  │  │  GitLab App  │  │   Web UI     │  │   Agent API │ │
│  │  (Webhook)   │  │  (Webhook)   │  │  (Dashboard) │  │   (REST)    │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘ │
│         │                 │                  │                 │        │
│         └─────────────────┴──────────────────┴─────────────────┘        │
│                              │                                           │
│                    ┌─────────▼──────────┐                               │
│                    │   Core Engine      │                               │
│                    │  (Event Router)    │                               │
│                    └─────────┬──────────┘                               │
│                              │                                           │
│         ┌────────────────────┼────────────────────┐                    │
│         │                    │                    │                    │
│  ┌──────▼──────┐    ┌────────▼────────┐  ┌───────▼──────┐            │
│  │  PR State   │    │  Agent Queue    │  │  Review      │            │
│  │  Manager    │    │  (Redis/Bull)   │  │  Aggregator  │            │
│  └─────────────┘    └────────┬────────┘  └──────────────┘            │
│                              │                                         │
│                              ▼                                         │
│  ┌──────────────────────────────────────────────────────────────┐     │
│  │                    External Agent Webhooks                    │     │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐         │     │
│  │  │  Margo  │  │  Mori   │  │  Max    │  │ Usagi   │  ...    │     │
│  │  │ (OpenClaw)│ │(OpenClaw)│ │(OpenClaw)│ │(OpenClaw)│         │     │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘         │     │
│  └──────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. VCS Integration Layer
**GitHub App & GitLab Webhook**
- Receives PR events (opened, updated, synchronized)
- Fetches diff and file context
- Posts comments back to PR
- Manages authentication (GitHub App JWT, GitLab tokens)

### 2. Core Engine
**Event Router & State Machine**
```
PR Opened → Fetch Diff → Queue Review Request → Dispatch to Agent
                                              ↓
PR Updated ← Post Comments ← Aggregate Results ← Agent Responds
```

**Key responsibilities:**
- Deduplicate events (don't review same commit twice)
- Handle agent timeouts/failures
- Rate limiting per repo
- Retry logic

### 3. PR State Manager
**PostgreSQL + Redis**
- Track PR state (pending, reviewing, completed, failed)
- Store review results
- Agent assignment history
- User configuration

### 4. Agent Queue
**Bull/BullMQ (Redis-backed)**
- Queue review requests per agent
- Priority handling (urgent PRs first)
- Timeout handling (if agent doesn't respond in 5 min, requeue)
- Dead letter queue for failed reviews

### 5. Review Aggregator
**Multi-agent coordination**
- If multiple agents review same PR, merge comments
- Handle conflicting suggestions
- Generate unified summary

### 6. Agent API
**REST + Webhooks**

**Outbound (CodeRev → Agent):**
```http
POST {agent_webhook_url}/review-request
Content-Type: application/json

{
  "request_id": "req-123",
  "pr": {
    "id": "github:acme/app:pr-456",
    "title": "Add auth middleware",
    "description": "...",
    "diff_url": "https://api.github.com/repos/acme/app/pulls/456/files",
    "head_commit": "abc123",
    "base_commit": "def456"
  },
  "files": [
    {
      "path": "src/auth.ts",
      "status": "modified",
      "diff": "...",
      "patch": "..."
    }
  ]
}
```

**Inbound (Agent → CodeRev):**
```http
POST https://coderev.io/api/v1/reviews/{request_id}/submit
Authorization: Bearer {agent_token}

{
  "comments": [
    {
      "file": "src/auth.ts",
      "line": 45,
      "body": "Consider constant-time comparison",
      "suggestion": "use crypto.timingSafeEqual()"
    }
  ],
  "summary": "Good PR with minor security improvement suggested",
  "approve": false
}
```

## Data Model

### User
```typescript
{
  id: string;
  email: string;
  github_installation_id?: string;
  gitlab_token?: string;
  agents: AgentConfig[];
  repos: RepoConfig[];
}
```

### AgentConfig
```typescript
{
  id: string;
  name: string;
  webhook_url: string;
  auth_token: string;
  capabilities: string[]; // ['security', 'performance', 'typescript']
  repos: string[]; // repo IDs this agent handles
  max_concurrent: number;
  timeout_ms: number;
}
```

### RepoConfig
```typescript
{
  id: string;
  provider: 'github' | 'gitlab';
  full_name: string; // "owner/repo"
  agent_ids: string[];
  triggers: {
    on_pr_open: boolean;
    on_pr_update: boolean;
    on_request: boolean;
  };
  filters: {
    file_patterns: string[]; // ['*.ts', '*.js']
    exclude_patterns: string[]; // ['*.test.ts']
  };
}
```

### ReviewRequest
```typescript
{
  id: string;
  pr_id: string;
  status: 'pending' | 'dispatched' | 'completed' | 'failed';
  agent_id: string;
  dispatched_at: Date;
  completed_at?: Date;
  result?: ReviewResult;
}
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| API Server | Bun + Hono (fast, TypeScript-native) |
| Database | PostgreSQL (state) + Redis (queue/cache) |
| Queue | BullMQ (Redis-backed) |
| VCS Integration | GitHub App SDK, GitLab API |
| Auth | JWT for agents, OAuth for users |
| Deployment | Docker + Fly.io or Railway |

## Security Considerations

1. **Agent Authentication:** Each agent gets unique token, rotateable
2. **Webhook Verification:** Verify GitHub/GitLab signatures
3. **Rate Limiting:** Per-repo, per-agent limits
4. **Data Isolation:** User data isolated by tenant
5. **Audit Logs:** All actions logged for compliance

## Scalability

- **Horizontal:** API servers scale behind load balancer
- **Queue:** Redis Cluster for queue durability
- **Database:** Read replicas for PR state queries
- **Agents:** Stateless, any server can dispatch to any agent

## MVP Scope

**Phase 1:** GitHub support only, single agent per repo
**Phase 2:** Multi-agent, comment aggregation
**Phase 3:** GitLab support, custom agent webhooks
