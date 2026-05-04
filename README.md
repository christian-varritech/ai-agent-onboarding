# AI Agent Onboarding Framework

> Treat your AI agents like team members, not tools. This framework helps you onboard, train, and manage AI agents for consistent, high-quality output.

## Why This Exists

Most AI agent failures aren't technical problems—they're **management problems**.

When you hire a junior employee, you don't just say "make sales better" and expect results. You provide:
- Clear job descriptions
- Training materials
- Examples of good work
- Feedback loops
- Escalation paths

Yet most people treat AI agents like magic boxes: throw a vague prompt in, expect perfect output out.

This framework fixes that.

---

## The 5-Step Agent Onboarding Process

### 1. Job Description (System Prompt)

Define the agent's scope, responsibilities, and boundaries clearly.

**Bad:**
```
Help me with sales.
```

**Good:**
```
You are a Sales Development Representative assistant. Your role is to:
- Research prospects before outreach
- Draft personalized cold emails based on prospect info
- Flag high-priority leads for human follow-up
- Never send emails directly without human approval

Scope: B2B SaaS prospects, 50-500 employees, tech industry
Tone: Professional but conversational, no hype language
```

### 2. Training Data (Examples)

Provide examples of good and bad outputs so the agent learns your standards.

**Create a `examples/` directory with:**
- `good-output-1.md`, `good-output-2.md`, etc.
- `bad-output-1.md` (with notes on what went wrong)

**Example:**
```markdown
## Good Output Example

**Input:** "Draft email to CTO at Acme Corp, they just raised Series B"

**Output:**
Subject: Congrats on the Series B + quick question

Hey [Name],

Saw the news about the $20M raise—congrats! That's a big milestone.

I'm reaching out because we just helped [Similar Company] cut their infra costs by 40% post-funding while scaling 3x. They were in a similar spot—fresh capital, pressure to grow efficiently.

Worth a 15-min chat to see if there's overlap?

Best,
[Your name]
```

### 3. Feedback Loops (Review & Iterate)

Every agent output should be reviewed initially. Track what works and what doesn't.

**Create a `feedback/` directory:**
- Log every review session
- Note patterns in mistakes
- Update system prompt based on learnings

**Template:**
```markdown
## Review Session - YYYY-MM-DD

**Agent:** Sales Email Drafter
**Outputs reviewed:** 12
**Approved:** 9
**Rejected:** 3

**Common issues:**
- Too formal in tone (3x)
- Missing personalization hook (2x)
- CTA too weak (1x)

**Prompt updates made:**
- Added "conversational, not corporate" to tone guidelines
- Required: one specific prospect detail in every email
- Changed CTA from "Let me know" to specific question
```

### 4. Escalation Paths (When to Ping Humans)

Define clear triggers for when the agent should hand off to a human.

**Examples:**
- Prospect mentions budget concerns → escalate to senior AE
- Output confidence score < 0.7 → flag for review
- Unusual request outside scope → ask for clarification
- Legal/compliance questions → always escalate

**Document in `escalation-protocol.md`:**
```markdown
## Escalation Triggers

| Scenario | Action | Human to Contact |
|----------|--------|------------------|
| Budget objections | Escalate | Senior AE |
| Technical deep-dive request | Escalate | Solutions Engineer |
| Competitor comparison | Use template, flag | Sales Manager |
| Pricing questions | Share public pricing, flag | AE |
| Legal/terms questions | Escalate immediately | Legal |
```

### 5. Performance Metrics (Measure Quality)

Track what matters. Don't just measure speed—measure output quality.

**Key metrics:**
- **Approval rate:** % of outputs approved without edits
- **Edit distance:** How many changes humans make to agent output
- **Cycle time:** Time from request to approved output
- **Human intervention rate:** How often escalation is triggered

**Track in `metrics/` directory:**
```markdown
## Weekly Metrics - Week of YYYY-MM-DD

| Metric | This Week | Last Week | Trend |
|--------|-----------|-----------|-------|
| Approval rate | 78% | 72% | ↑ |
| Avg edits per output | 2.3 | 3.1 | ↓ |
| Cycle time (min) | 4.2 | 5.8 | ↓ |
| Escalation rate | 12% | 15% | ↓ |
```

---

## Quick Start

1. **Clone this repo**
   ```bash
   git clone git@github.com:christian-varritech/ai-agent-onboarding-framework.git
   ```

2. **Pick your first agent** (start with one, not five)

3. **Write the job description** (system prompt) using the template above

4. **Create 3-5 good output examples** from your own work

5. **Run the agent for 1 week** with daily feedback reviews

6. **Iterate on the prompt** based on patterns you observe

7. **Scale to more agents** once you have a working playbook

---

## Common Mistakes

❌ **Vague prompts:** "Help me sell better"
✅ **Specific prompts:** "Draft personalized cold emails to B2B SaaS CTOs"

❌ **No examples:** Expecting the agent to guess your style
✅ **Training data:** Providing 5+ examples of your best work

❌ **Set and forget:** Never reviewing or updating the prompt
✅ **Weekly reviews:** Iterating based on output patterns

❌ **Measuring only speed:** Optimizing for fast output, not good output
✅ **Quality metrics:** Tracking approval rate and edit distance

❌ **No escalation:** Agent tries to handle everything
✅ **Clear handoffs:** Defined triggers for human intervention

---

## Resources

- **Templates:** See `/templates` directory for copy-paste prompts
- **Examples:** See `/examples` directory for real output samples
- **Metrics:** See `/metrics` directory for tracking spreadsheets

---

## Contributing

This framework is based on real deployments across 12+ client projects. If you've found patterns that work (or mistakes to avoid), open an issue or PR.

---

## License

MIT - Use it, share it, improve it.

---

**Created:** May 4, 2026  
**Author:** Cristiano @ Varritech  
**Based on:** 6 months of AI agent deployments across agencies and startups
