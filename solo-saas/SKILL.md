---
name: solo-saas
description: >
  Solo B2B SaaS operation playbook inspired by the "stop writing code" philosophy.
  Use this skill when the user wants to: (1) drive organic B2B traffic via technical
  content that targets exact error messages and pain points ("search intent hijacking"),
  (2) structure Claude Code-driven development with specs as context, or (3) operate
  a SaaS product solo without a support team.
---

# Solo SaaS Playbook

A workflow for running a B2B SaaS product completely solo using Claude Code for development
and search-intent hijacking for marketing. No employees, no ad spend, no CS queue.

---

## Philosophy

- **Code**: Stop writing code manually. Pass specs to Claude Code and let it build and maintain the system.
- **Marketing**: Target people who are already desperate. Find exact error messages and system failures your product solves, then become the top search result for those queries.
- **Support**: Do not build a CS function. Design the product so users can self-serve, or don't take those users.

---

## Workflow

Make a todo list for all tasks in this workflow and work through them one by one.

---

### Phase 1: Identify Search-Intent Targets

The goal is to find the exact phrases, error messages, and frustrated queries that your target users are typing into search engines at 2am when something is broken.

**Sources to mine:**
- GitHub Issues on related open-source projects (especially titles like "Error: ..." or "X not working with Y")
- Stack Overflow questions that have no accepted answers or poor answers
- Reddit threads in relevant subreddits (r/devops, r/sysadmin, niche subreddits for your domain)
- Hacker News "Ask HN" threads and comments
- Dev.to and Zenn comment sections
- Discord / Slack community archives (if public)

**What to look for:**
- Verbatim error messages: `ECONNREFUSED`, `TypeError: Cannot read properties of undefined`, `502 Bad Gateway after X`
- Frustration phrases: "spent 3 hours", "nothing works", "why does X not Y"
- Version-specific issues: "X not working with Node 20", "Y broken after upgrading to Z"

**Deliverable**: A list of 10–20 target queries with monthly search volume estimates (even 20 searches/month is fine — conversion rate will be high).

---

### Phase 2: Write Technical Content

For each target query, write a technical article or post that:

1. **Title = the exact query or error message** — do not be clever, be precise
   - Bad: "Solving Common API Gateway Issues"
   - Good: "Fixing '502 Bad Gateway' errors when proxying to ECS containers behind ALB"

2. **Body structure:**
   - Reproduce the exact scenario (environment, versions, config)
   - Explain *why* this happens (root cause, not just symptoms)
   - Give a working solution with copy-pasteable code or config
   - If the fix is painful/brittle, note that

3. **CTA at the end** — one short paragraph, no hard sell:
   > "If you're hitting this repeatedly in production, [Your Product] handles [the painful thing] as a managed service for $X/month. No config, no maintenance."

4. **Tone**: Write like a senior engineer explaining to another engineer. No marketing language. No "powerful", "seamless", "robust".

**Publishing targets** (in order of value for B2B):
- Dev.to (indexed quickly, technical audience)
- Zenn (for Japanese-speaking engineering audience)
- GitHub Gist (for shell scripts / config snippets — end the Gist with a comment linking to your product)
- Your own blog/docs site (for long-term SEO authority)

---

### Phase 3: Claude Code-Driven Development

When building or modifying the product itself, structure your Claude Code sessions as follows:

**Context to always include:**
- The relevant spec document or RFC (paste or attach as file)
- Current DB schema (e.g., Supabase schema dump)
- Any API contracts or OpenAPI specs for integrations
- The specific error or behavior you want changed

**Prompt structure:**
```
Context:
- [Attach: schema.sql]
- [Attach: stripe-webhook-spec.md]

Task:
Implement async payment lifecycle management triggered by Stripe webhooks.
Requirements:
1. Handle `payment_intent.succeeded`, `payment_intent.payment_failed`, `invoice.payment_failed`
2. Update subscription status in the `subscriptions` table
3. Send transactional email via Resend on state changes
4. All handlers must be idempotent (Stripe can send duplicate events)

Constraints:
- Use existing `db` client from `lib/db.ts`
- Do not add new dependencies unless necessary
- All new code must have unit tests
```

**Principles:**
- One task per session with clear success criteria
- Always specify constraints (existing patterns, no new deps, test coverage)
- Review the output diff before running — treat Claude Code like a senior contractor, not magic
- Commit working state frequently so you can roll back

---

### Phase 4: No-CS Operations

**Design for self-service:**
- Every error the user can hit should have a docs page (which can also double as SEO content — see Phase 2)
- Status page (e.g., Instatus or Betteruptime) handles "is it down?" questions automatically
- Automated onboarding emails triggered by lifecycle events (Stripe webhooks → Resend)

**If you must handle a support request:**
- Respond once with a complete answer or a fix
- If the same question comes up twice, write a docs page and reply with the link
- If the product needs hand-holding to use, that is a product problem, not a support problem — fix the product

**Do not:**
- Offer a shared Slack channel, Discord, or live chat
- Promise SLAs you cannot maintain solo
- Take on enterprise deals that require dedicated support

---

## Wrap Up

After completing the content creation phase, provide a summary:

- **Targets identified**: N queries / error messages
- **Content created**: List of articles/posts with their titles and publish locations
- **CTAs added**: Confirm each piece ends with a product mention
- **Next batch**: Suggest the next 5 targets to tackle based on patterns found during research

Sources:
- [コードを書くのをやめた。Claude Codeに月商300万のSaaSの全コードを書かせ、完全ソロ運用しているという話。](https://zenn.dev/nnze/articles/e3f648e335a947)
