---
name: severity-pick
description: "The severity is sev1, sev2, or sev3. Use when labeling an incident, an outage, or a page."
license: MIT
---

# Severity pick

The choice is one of the allowed values.

This is for People labeling an incident sev1, sev2, or sev3. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Pick from the list. Do not invent a new label.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "sev1",
    "sev2",
    "sev3"
  ],
  "chosen": "sev2"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the choice.

Ask: Ship it, or change it?
