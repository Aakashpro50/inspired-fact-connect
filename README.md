# Inspired Fact Connect

A personal Instagram authorization callback for the Inspired Fact publishing workflow. It is intended for the account operator.

## Operator notes

- Start authorization from the trusted integration. Open the callback only on your own device.
- Keep the returned code private. Use it only in the intended integration and clear the page afterwards.
- Keep token exchange, redirect validation, state verification and app secrets in the private integration. This static page cannot verify an OAuth session.
- The page removes the query from the current history entry. This cannot remove the original request from hosting logs.

## Local check

Run `python3 -m http.server 8000 --bind 127.0.0.1` and visit `http://127.0.0.1:8000/?code=demo-only` with a dummy value. Check that the URL clears, the field starts masked and Clear removes the value. The bare URL should never show a copyable callback URL.

[Privacy notice](privacy.html)
