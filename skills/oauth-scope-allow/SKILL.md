---
name: oauth-scope-allow
description: "Checks that every OAuth scope is on the registered list. Use when writing an auth request or an app review note."
license: MIT
---

# OAuth scopes

Every scope is on the registered list.

This is for People requesting only scopes the app registered. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "invoices.read",
    "invoices.write",
    "profile"
  ],
  "used": [
    "invoices.read"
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

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
