---
name: adr-record
description: "Requires context, decision, and consequences. Superseded status requires a replacement id. Use when writing an ADR or an architecture decision."
license: MIT
---

# Architecture decision

Context, decision, and consequences are present. Status is proposed, accepted, or superseded. Superseded names the replacement.

This is for Teams recording an architecture decision. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say the status and, if you are replacing an old decision, its id.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "status": "accepted",
  "context": "The invoice total was hand-typed.",
  "decision": "Compute the total from the lines.",
  "consequences": "Editors can no longer type a mismatched total.",
  "replacement": ""
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the four parts. This does not approve the decision.

Ask: Ship it, or change it?
