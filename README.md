# oauth-scope-allow

People requesting only scopes the app registered.

Every scope is on the registered list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/oauth-scope-allow
```

Manual:

```bash
cp -r skills/oauth-scope-allow ~/.claude/skills/oauth-scope-allow
```

## Command

```bash
python skills/oauth-scope-allow/scripts/check.py check skills/oauth-scope-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
