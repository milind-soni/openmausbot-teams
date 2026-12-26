---
name: gmail-reply-drafts
description: Use when saving replies as Gmail drafts.
---
# Gmail Reply Drafts

Use this workflow to save an unsent reply in the original Gmail thread. Reuse a matching draft when the same request comes up again.

## When to Use

- “Draft a reply to…” or a numbered draft action from a brief.
- The user repeats a reply request or selects several messages from the same sender.
- The user approves sending a draft or asks to fix its subject and send it.

## Procedure

1. Match each request to its original thread with `gmail_read_email_thread`. For numbered actions or repeated sender names, use the selected thread ID and confirm the subject and message context before drafting. If more than one thread still fits, ask which subject the user means.
2. Check for an existing draft. Use `gmail_read_draft` if its ID is known, or narrow `gmail_list_drafts` with a recipient query such as `to:<address>`. Confirm the draft belongs to the same thread and satisfies the request before reusing it.
3. If no matching draft exists, identify the intended recipient from the thread and the user's request. If the message is an automated notification, check whether the thread provides a reply address or identifies a person to contact. Use `gmail_create_draft` with the original `thread_id`, verified recipient in `to`, and reply in `body`. Leave it unsent.
4. Give the user the Gmail draft link. For a batch, identify each draft by its thread subject and flag any draft addressed to an automated notification mailbox.
5. For an approved send, apply `approved-actions`. Read each selected draft with `gmail_read_draft` and verify its actual subject, recipient, and thread. If the user requested a subject cleanup and the subject needs it, use `gmail.update_draft` with the corrected subject and reread the draft to verify the edit. Use `gmail.send_draft` for each approved draft whose recipient matches the reply context. Hold any mismatch and report which drafts were sent and which need a recipient resolved.

## Pitfalls

- Match by thread before reusing or creating a draft, since one sender can appear in several distinct requests.
- Start with a known draft ID or a recipient-filtered search, since paging through the entire drafts folder delays the work.
- Check the subject in the draft itself before changing it, since a Gmail draft card can show “(no subject)” for a draft that already has a subject.

## Verification

Confirm each requested reply has one unsent draft in the intended thread and that its recipient matches the reply context.
For approved sends, confirm Gmail reports success for each draft sent and account for any draft held.
