# Tasks: CodeRev Phase 1

## Task Assignments

### Margo (Orchestrator + Architecture)
- Architecture review and refinement
- PRD finalization
- Integration testing
- Code review

### Mori (Execution Lead)
- Core implementation
- GitHub integration
- Agent API
- Database schema

---

## Task 1.1: Project Setup
**Assignee:** Mori  
**Priority:** High  
**Estimate:** 4 hours

**Deliverables:**
- [ ] `~/project/coderev/mori-workspace/` initialized with:
  - `package.json` (Bun + Hono + dependencies)
  - `tsconfig.json`
  - `src/` directory structure
  - `tests/` directory
  - `docker-compose.yml` (Postgres + Redis)
- [ ] Database migrations (Drizzle ORM)
- [ ] README with setup instructions

**Acceptance Criteria:**
- `bun install` completes without errors
- `bun run dev` starts API server on port 3000
- `docker-compose up` starts Postgres and Redis
- `bun test` runs (empty test suite passes)

---

## Task 1.2: GitHub App Integration
**Assignee:** Mori  
**Priority:** High  
**Estimate:** 8 hours

**Deliverables:**
- [ ] GitHub App manifest (`github-app-manifest.json`)
- [ ] Webhook handler (`src/routes/webhook.ts`)
  - Verify webhook signature
  - Parse PR events (opened, synchronize)
- [ ] GitHub API client (`src/lib/github.ts`)
  - Fetch PR details
  - Fetch diff
  - Post comments
- [ ] Test with smee.io or ngrok

**Acceptance Criteria:**
- GitHub webhook received and verified
- PR diff fetched successfully
- Test comment posted to PR

---

## Task 1.3: Core Engine
**Assignee:** Mori  
**Priority:** High  
**Estimate:** 8 hours

**Deliverables:**
- [ ] PR state manager (`src/lib/pr-state.ts`)
  - Track PR status (pending, reviewing, completed)
  - Store in PostgreSQL
- [ ] Event router (`src/lib/router.ts`)
  - PR opened → create review request
  - Agent responds → update PR state
- [ ] Queue setup (`src/lib/queue.ts`)
  - BullMQ initialization
  - Review request producer
  - Review request consumer

**Acceptance Criteria:**
- PR state transitions correctly
- Review request queued and processed
- Failed reviews retried

---

## Task 1.4: Agent API
**Assignee:** Mori  
**Priority:** High  
**Estimate:** 8 hours

**Deliverables:**
- [ ] Outbound webhook (`src/lib/agent-client.ts`)
  - POST to agent webhook URL
  - Include PR context and diff
  - Handle timeouts
- [ ] Inbound API (`src/routes/agent-api.ts`)
  - POST /api/v1/reviews/:id/submit
  - Validate agent token
  - Store review results
- [ ] Agent authentication middleware
  - Token validation
  - Rate limiting per agent

**Acceptance Criteria:**
- Agent receives review request webhook
- Agent submits review successfully
- Invalid tokens rejected
- Timeout handling works

---

## Task 1.5: End-to-End Integration
**Assignee:** Margo + Mori (pair)  
**Priority:** Critical  
**Estimate:** 4 hours

**Deliverables:**
- [ ] Integration test script
- [ ] Mock agent webhook server
- [ ] Test: PR opened → review requested → agent responds → comment posted

**Acceptance Criteria:**
- Full flow works end-to-end
- No manual intervention needed
- Logs show each step

---

## Phase 1 Success Criteria

✅ GitHub App installed on test repo  
✅ PR opened triggers review request  
✅ Agent receives webhook with PR context  
✅ Agent responds with comments  
✅ Comments posted to GitHub PR  
✅ All tests pass

**Next:** Phase 2 (multi-agent) planning
