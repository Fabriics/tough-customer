# Tough Customer

A Claude skill for practising your product pitch. Claude plays a demanding customer who asks the questions you were hoping to avoid, then steps out of character and coaches you until you can answer them.

## How it works

1. **Meeting.** You present. The customer asks about numbers, technical details, edge cases and real situations, building on what you just said. No help is given.
2. **Debrief.** The verdict, the answer that lost the customer, your strongest answer, and whether each problem is the product, the evidence or the pitch.
3. **Coaching.** You answer the weakest question again in your own words, then compare the two attempts.

## Install in Claude Code

```bash
git clone https://github.com/Fabriics/tough-customer.git ~/.claude/skills/tough-customer
```

Start a new session, then:

```text
/tough-customer Here is my product: <link or two lines>. Play a CTO.
```

## During the meeting

- `hint` pauses and tells you what the customer is really worried about
- `stop` ends the meeting and starts the debrief
- Ask for a "quick round" if you only have time for five questions

You can ask for a CTO, CFO, head of operations, small business owner, a rival's current user, a consumer, or a committee. The customer speaks your language.

## What it does not do

The customer is simulated. It finds gaps in your answers; it does not prove that people want your product. For that, talk to real customers.

## Files

- `SKILL.md`: how the session runs
- `references/personas.md`: who you can face
- `references/pressure.md`: how the customer pushes
- `references/coaching.md`: what the coaching teaches

It contains only Markdown instructions, no scripts.

## Feedback

This is an early version. If a question felt generic or unfair, open an issue with the exchange, leaving out anything confidential.
