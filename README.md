# eval-cases

People building a test set before they trust a prompt.

Five or more cases. Each has input and expected. No duplicate inputs.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/eval-cases
```

Manual:

```bash
cp -r skills/eval-cases ~/.claude/skills/eval-cases
```

## Command

```bash
python skills/eval-cases/scripts/check.py check skills/eval-cases/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
