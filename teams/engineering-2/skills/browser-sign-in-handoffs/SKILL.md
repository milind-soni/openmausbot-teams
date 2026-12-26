---
name: browser-sign-in-handoffs
description: Resume authenticated work in the right browser.
---
# Browser Sign-in Handoffs

Use this workflow to pick up portal work in the browser profile the user is already using. The user enters passwords, unlocks their password manager, and completes multifactor prompts in that browser.

## When to Use

- “It's already open in Chrome,” “take me there,” or “let me sign in.”
- The user wants MausBot to continue work behind a portal login.
- The user shares a session link or transcript that might require sign-in.

## Procedure

1. If the user is already in desktop Chrome, call `list_shared_computers`, then `shared_computer` with `action: computer_tools` on that computer. Use `shared_computer` with `action: computer_call` and the listed window tool to verify access to the actual Chrome window. If the call is blocked by sharing permissions, point the user to that computer's OpenMausBot sharing settings and ask them to allow Chrome. Recheck access after they do.
2. If the user is using My Cloud's separate browser or shares a link without specifying a browser, open the link with `agent_browser_open` and use `agent_browser_read` on the returned tab to check whether the requested content is already readable. If it is, continue the requested work. If the page appears to require sign-in, use `agent_browser_snapshot` to verify the sign-in screen. Tell the user to sign in in the **Browser tab of the Screen panel**. Use `request_sign_in` once if a card is needed.
3. Leave the page alone while the user signs in. Once they say the dashboard is open, verify it in the same browser and resume the requested work.

## Pitfalls

- Verify window access before promising to take over Chrome, since an online computer can still block access to the app.
- Keep the login and the work in the same browser profile, since opening a dashboard link in another browser does not transfer the session.
- Avoid reloading, clicking through, or sending another sign-in card while the user is signing in, since that can interrupt their progress.

## Verification

Confirm the shared content is readable in the opened tab. If the user signed in, confirm that the authenticated dashboard is visible in the same browser where the user signed in before entering portal data.