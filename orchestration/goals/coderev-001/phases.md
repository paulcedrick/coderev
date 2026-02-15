# Phases: CodeRev Development

## Phase 1: Foundation (Week 1-2)
**Goal:** Core infrastructure working, single agent can review PR

### 1.1 Project Setup
- [ ] Initialize repo with Bun + TypeScript
- [ ] Setup Hono API framework
- [ ] Setup PostgreSQL schema
- [ ] Setup Redis for queue
- [ ] Setup test framework (Bun test)

### 1.2 GitHub Integration
- [ ] Create GitHub App manifest
- [ ] Webhook handler for PR events
- [ ] Fetch PR diff and file list
- [ ] Post comments to PR
- [ ] Handle installation events

### 1.3 Core Engine
- [ ] Event router (PR opened → review request)
- [ ] PR state manager (track review status)
- [ ] Basic agent queue (BullMQ)
- [ ] Review result storage

### 1.4 Agent API
- [ ] POST /review-request (outbound to agent)
- [ ] POST /reviews/:id/submit (inbound from agent)
- [ ] Agent authentication middleware
- [ ] Request timeout handling

**Deliverable:** Single repo, single agent, PR → review → comment flow works

---

## Phase 2: Multi-Agent & Aggregation (Week 3-4)
**Goal:** Multiple agents can review same PR, results merged

### 2.1 Multi-Agent Support
- [ ] Assign multiple agents per repo
- [ ] Parallel review dispatch
- [ ] Agent capability matching

### 2.2 Review Aggregation
- [ ] Merge comments from multiple agents
- [ ] Handle duplicate suggestions
- [ ] Generate unified summary
- [ ] Conflict resolution (if agents disagree)

### 2.3 Configuration
- [ ] User registration/login
- [ ] Repo connection UI
- [ ] Agent configuration (webhook URL, capabilities)
- [ ] Review trigger settings

**Deliverable:** Multiple agents, aggregated reviews, user dashboard

---

## Phase 3: Advanced Features (Week 5-6)
**Goal:** Production-ready with advanced features

### 3.1 GitLab Support
- [ ] GitLab webhook handler
- [ ] GitLab API integration
- [ ] Unified abstraction for GitHub/GitLab

### 3.2 Performance
- [ ] Caching (diff cache, file cache)
- [ ] Rate limiting
- [ ] Review request prioritization
- [ ] Dead letter queue for failed reviews

### 3.3 Observability
- [ ] Dashboard (review stats, agent health)
- [ ] Audit logs
- [ ] Error alerting

### 3.4 Billing
- [ ] Usage tracking
- [ ] Stripe integration
- [ ] Team/organization support

**Deliverable:** Production-ready platform

---

## Phase 4: Scale & Ecosystem (Week 7+)
**Goal:** Scale infrastructure, build ecosystem

### 4.1 Scale
- [ ] Horizontal scaling (multiple API servers)
- [ ] Database read replicas
- [ ] CDN for static assets

### 4.2 Ecosystem
- [ ] Agent marketplace (pre-built agent configs)
- [ ] Review templates
- [ ] Community plugins

### 4.3 Enterprise
- [ ] SSO/SAML
- [ ] On-premise deployment option
- [ ] Advanced audit/compliance
