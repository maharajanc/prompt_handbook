# Debug Fix Prompt

Use this when code changes cause new errors and you have debug console output.

## Template

1. What changed: short summary of the change.
2. Error: exact debug console message.
3. Location: file/function/module.
4. Expected: what should happen.
5. Tried: fixes already attempted.
6. Token flow (if auth-related): where token is created and where it is used.

## Example

- Changed token creation in `vPlaybook.identity`.
- Debug console: `401 Unauthorized` when calling `vPlaybook.api`.
- Location: `vPlaybook.identity` token generation and `vPlaybook.api` validation.
- Expected: token created by `vPlaybook.identity` should work in `vPlaybook.api`.
- Tried: verified token format and API request headers.

Please help me identify the likely cause and suggest a fix.
