---
name: deploy-moonlight-mesa-worker
description: ">-"
---

Deploy the existing Worker `moonlight-mesa` and attach it to `{custom_host}`, default `moonlightmesa.patriotlending.io`. Do not create a second Worker. Do not point the `patriotlending.io` apex at Mesa. Do not add a Worker route on `patriotlending.io/moonlight-mesa/*`.

John never does Cloudflare. Assume the box Chrome is already signed in to the Cramer Consulting Group Cloudflare account. Prefer an already-connected Cloudflare connector over the dashboard. Never ask John for an API token, a connect card, or a paste.

## Inputs
- `{project_dir}`: local Worker/project or `dist` folder. One known source is a Mac worktree named `moonlight-mesa-financing-first`.
- `{custom_host}`: defaults to `moonlightmesa.patriotlending.io`.

## Fixed
- Worker name: `moonlight-mesa`
- Zone: `patriotlending.io`
- Public URL is the custom host, not `*.workers.dev`
- Never paste logs, docs URLs, or prose into bash

## Steps
1. Confirm you are on the Cloudflare account that owns the `patriotlending.io` zone. If Wrangler reports `Could not find zone for 'patriotlending.io'`, the token is on the wrong account or lacks Zone read. Switch to the signed-in dashboard or connector. Do not retry by pasting the error log into a shell.
2. Deploy the existing Worker `moonlight-mesa` from `{project_dir}`. Reuse it if it already exists. Do not invent a new app, D1, or Pages stack.
3. Attach `{custom_host}` as a proxied custom domain on that Worker. Leave the apex `patriotlending.io` alone. Do not bind Mesa to `/moonlight-mesa/*` on the apex.
4. If a custom domain is attached, leave the `workers.dev` production hostname off.
5. Confirm before any apex DNS change, Worker delete, or pointing a new domain at Mesa.
6. Verify with a GET of `https://{custom_host}/` and report the HTTP status. Treat 200 as done. Do not treat `workers.dev` as the public URL.

## Done when
`https://{custom_host}/` returns a real origin status (usually 200), or you are blocked without bouncing a tap to John.

## Report
Worker name, custom host, HTTP status. Never reprint tokens, account ids as secrets, or wrangler log paths.
