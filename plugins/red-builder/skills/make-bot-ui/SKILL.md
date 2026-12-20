---
name: make-bot-ui
description: "Build a custom page, dashboard, or set of buttons that wakes a bot through its webhook, keeping the webhook sender key on the server. Use when the user wants a control panel that triggers a bot."
---

# Make a bot UI

A bot UI is a page with controls. When someone uses a control, a small server sends a request to the bot's webhook, and the bot wakes up with the data that was sent.

## Steps

1. Ask what the page should let the user do, and list each control with the data it should send.
2. Get the webhook address and sender key from the user through a secure secret store. Never paste the key into chat, code committed to a repository, or browser files.
3. Build the page: clear labels, a visible result for each action, and disabled buttons while a request is in progress.
4. Build a server endpoint that receives the page's request, checks it, adds the sender key on the server side, and forwards it to the webhook.
5. Validate incoming data on the server, limit request size, and add basic rate limiting.
6. Test locally: click each control and confirm the bot receives the expected data.
7. If the user wants it reachable from other devices, explain private-network options such as Tailscale and keep it off the public internet unless they approve otherwise.
8. Publishing the page anywhere public waits for the user's approval.
