# adr-record

Teams recording an architecture decision.

Context, decision, and consequences are present. Status is proposed, accepted, or superseded. Superseded names the replacement.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/adr-record
```

Manual:

```bash
cp -r skills/adr-record ~/.claude/skills/adr-record
```

## Command

```bash
python skills/adr-record/scripts/check.py check skills/adr-record/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
