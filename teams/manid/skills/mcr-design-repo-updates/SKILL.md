---
name: mcr-design-repo-updates
description: Use when logging work updates to the MCR-Design repo.
---

# MCR-Design Repo Updates

Records the work MausBot does for the MCR project in the Hummudabi/MCR-Design GitHub repo, so Kong (code owner) and Claude web (KFC) can read it. It does NOT hold chat replies, options, or questions for the person; those go in chat.

## When to Use
- Any MCR project work that must be recorded for the team.
- Requests such as "update the repo", "อัพเดททุกรายละเอียดขึ้น repo MCR-design", or "push the details".

## Procedure
1. Clone the repo if it is not already present: `gh repo clone Hummudabi/MCR-Design`, then `cd MCR-Design`.
   If the clone already exists, sync it first: `$env:GIT_TERMINAL_PROMPT='0'; git fetch origin main`, then `git merge --ff-only origin/main`. The team edits the repo between conversations, so never edit a stale copy.
2. If the repo is empty and HEAD is not main, run `git symbolic-ref HEAD refs/heads/main`.
3. Write the update in English only. Record every detail of the work done. Before writing, read the team rules with `git show origin/main:WORKING-RULES.md` and follow them.
4. Stage only the files you changed, by path: `git add -- <paths>`. Check them with `git diff --cached --check` and `git diff --cached --stat`. Commit with `git commit -m <message> -- <paths>`, then push with `git push origin main`. Listing paths keeps unrelated files out of the commit.
5. Confirm the push succeeded before telling the person the update is done.

## Rules from the person (2026-12-23)
1. Do not record ideas that were only discussed in chat and then cancelled, in an issue or in the repo. Record only real work and real change requests.
2. Open an issue for the change requests the person sends, and keep reporting the fixes there.
3. For every issue, think along: propose what should be fixed or added, not only what was listed.
4. Summarise review findings to the person in chat first. Send them to an issue only after the person has seen the summary.

## Pitfalls
- Write all repo content in English, with no Thai text. Kong and KFC are the readers, and they read English only.
- Update the repo before reporting the result in chat. Kong and KFC read the repo, not the chat.
- Keep Thai questions, options, and answers in chat, not in the repo. The person reads chat, and the repo is for AI readers.
- Keep each update short and non-repetitive. Token use must stay low.
- When the person asks to hold or talk first, make no file edits, commits, or pushes. Run only read-only checks and report in chat, because the person decides when the repo changes.
- Read the MCR-Design issues and notes before asking the person about MCR work. The answer may already be recorded there, and asking first wastes the person's time.
- When the person asks for the latest mockup or draft, check `git log -n 6 --oneline` and the team thread for the newest file before answering, and use that file as the single base. Older drafts go stale once a newer one is pushed, so working from them misleads the team.

## Verification
`git log -1` shows the new commit, and `git status` reports a clean tree after the push.

## Review notes

- Before the person approves an issue batch, merge duplicate findings and number them so the person can reply by number.
