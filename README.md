# processor-list

People naming vendors that process personal data.

Every processor is on the vendor list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/processor-list
```

Manual:

```bash
cp -r skills/processor-list ~/.claude/skills/processor-list
```

## Command

```bash
python skills/processor-list/scripts/check.py check skills/processor-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
