# backup-hour-lock

People scheduling a backup at the hour in the runbook.

The hour is the one in the runbook.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/backup-hour-lock
```

Manual:

```bash
cp -r skills/backup-hour-lock ~/.claude/skills/backup-hour-lock
```

## Command

```bash
python skills/backup-hour-lock/scripts/check.py check skills/backup-hour-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
