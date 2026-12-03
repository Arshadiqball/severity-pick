# severity-pick

People labeling an incident sev1, sev2, or sev3.

The choice is one of the allowed values.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/severity-pick
```

Manual:

```bash
cp -r skills/severity-pick ~/.claude/skills/severity-pick
```

## Command

```bash
python skills/severity-pick/scripts/check.py check skills/severity-pick/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
