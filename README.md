# tls-min

People choosing the oldest TLS version a listener allows.

The version is one of the approved versions.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tls-min
```

Manual:

```bash
cp -r skills/tls-min ~/.claude/skills/tls-min
```

## Command

```bash
python skills/tls-min/scripts/check.py check skills/tls-min/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
