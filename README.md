# https-cite

People attaching a citation that uses https.

The citation is an https URL with a host and a path.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/https-cite
```

Manual:

```bash
cp -r skills/https-cite ~/.claude/skills/https-cite
```

## Command

```bash
python skills/https-cite/scripts/check.py check skills/https-cite/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
