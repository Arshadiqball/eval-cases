---
name: eval-cases
description: "At least five cases, each with an input and an expected output, and inputs are unique. Use when writing an eval set, a prompt test, or golden cases."
license: MIT
---

# Eval cases

Five or more cases. Each has input and expected. No duplicate inputs.

This is for People building a test set before they trust a prompt. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Write the cases from failures you have already seen.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "cases": [
    {
      "input": "lines 10 and 5",
      "expected": "15"
    },
    {
      "input": "lines 2 and 2",
      "expected": "4"
    },
    {
      "input": "lines 0 and 3",
      "expected": "3"
    },
    {
      "input": "no lines",
      "expected": "0"
    },
    {
      "input": "line 8",
      "expected": "8"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the cases. Do not ship a prompt change without them.

Ask: Ship it, or change it?
