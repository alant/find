# find.ahtang.com

The setup page for **SMB Finder**, a Raycast extension that searches the videos and documents
on your home network shares. It explains what the self-hosted server does and how to start it
with Docker Compose.

> This repo is published automatically from the SMB Finder source (its `web/` folder). Don't
> edit it here: changes would be overwritten on the next publish.

## Run locally

```sh
node dev.mjs          # or: node dev.mjs 8800 for another port
```

Then open http://localhost:8799/. No install is needed. The page reloads itself whenever you save a
file.

Visits from localhost go to the same Analytics stream; filter them out in GA4 (or use a browser
with an ad blocker) if that matters.
