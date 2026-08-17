# AI System Prompts

| File | Used for | Wired into workflow? |
|---|---|---|
| [`lead-scoring-system-prompt.md`](lead-scoring-system-prompt.md) | Scores a lead 1-100 and returns structured JSON (score, department, reasoning) | Yes — the **AI: Extract & Score Lead** node in [`../lead-routing-workflow.json`](../lead-routing-workflow.json) |
| [`lead-interview-agent-prompt.md`](lead-interview-agent-prompt.md) | Runs a bounded 3-question interview to densify terse WhatsApp messages before scoring | No — documented as an optional extension, see the file for why |

## Design notes

- **Low temperature (0.2) + forced JSON output** on the scoring prompt.
  Routing logic downstream (`score > 80` → Slack, else → Mailchimp) needs
  consistent, parseable output far more than it needs creative phrasing.
- **`null` over guessing.** Both prompts are explicit that missing
  information should come back as `null`, not a fabricated value — a
  hallucinated company size silently breaking the routing threshold is
  worse than an honest "unknown."
- **`department` is derived by the model but cross-checked in n8n.** The
  prompt asks the model to set `department` consistently with `score`, but
  the actual routing decision in the workflow is a real IF node on `score`,
  not a trust-the-model branch on `department` — the field is kept mainly
  for logging/audit readability in Slack/Mailchimp.
