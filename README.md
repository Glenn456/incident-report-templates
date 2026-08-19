# Incident Report Templates

Report templates that survive scrutiny from an executive, a regulator, and an auditor reading it six months later.

---

## Templates

| Template | Audience | Length |
|---|---|---|
| [Executive summary](templates/executive-summary.md) | Board, C-suite | One page, no jargon |
| [Technical report](templates/technical-report.md) | Security team, IR firm | As long as it needs to be |
| [Regulatory notification](templates/regulatory-notification.md) | ODPC, CBK | Structured, factual |
| [Customer notification](templates/customer-notification.md) | Affected data subjects | Plain language |
| [Lessons learned](templates/lessons-learned.md) | Internal | Actions with owners and dates |

---

## The rule that governs all of them

**Write what you know, mark what you do not, and never fill a gap with a guess.**

Reports get read under pressure by people making expensive decisions. A confident statement that later turns out wrong costs more credibility than an honest "not yet determined."

Use three explicit confidence levels and apply them consistently:

- **Confirmed** — direct evidence exists and is preserved
- **Assessed** — inference from available evidence, reasoning stated
- **Unknown** — not established, with what would be needed to establish it

---

## The executive summary

One page. If it runs longer, it will not be read by the people it is for.

Answer five questions in this order:

1. **What happened**, in one sentence a non-technical director understands
2. **What was affected** — systems, data, customers, with numbers
3. **What we have done** — containment and current status
4. **What it means** — financial, regulatory, reputational exposure
5. **What we need** — decisions or funding required, with a deadline

No technique names. No tool names. No CVEs. Those belong in the technical report.

---

## Regulatory notification in Kenya

Under the Data Protection Act, notification to the ODPC is required where a breach poses a real risk of harm to data subjects, **within 72 hours of becoming aware.**

The clock starts at awareness, not at resolution. Organisations routinely lose days deciding whether they need to notify. Decide the process in advance:

- Who makes the call
- What the threshold is
- Who drafts it
- Who signs it

Those four questions take hours to answer in advance and days under pressure.

---

## License

MIT. Maintained by [Ongalo Glenn](https://glenn456.github.io) — security analyst, Nairobi.
