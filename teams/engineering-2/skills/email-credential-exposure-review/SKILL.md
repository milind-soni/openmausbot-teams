---
name: email-credential-exposure-review
description: Use when checking reported credential exposure in email.
---
# Email Credential Exposure Review

Corroborate reports of misaddressed email or credential-bearing attachments using Gmail search results and message metadata. Keep message discovery, delivery evidence, and confirmed exposure separate.

## When to Use

- The user asks whether an email containing credentials or recovery material bounced.
- A work order asks MausBot to verify a reported credential exposure in Gmail.

## Procedure

1. Use `gmail.search_email_ids` with `in:anywhere`, a narrow date window, and the known sender or recipient to locate the reported message. Add `has:attachment` and `filename:` filters when attachment names are known.
2. Search separately for a delivery-failure report using `in:anywhere`, the exact mistyped recipient in quotes, and the relevant date window. Filter on `from:mailer-daemon` or delivery-failure terms. Use `gmail.read_email` with `format: metadata` and `metadata_headers: [From, Date, Content-Type]` to check the report's metadata.
3. Report which message and attachment filenames matched, what the delivery report supports, and what remains unverified. If the user authorized a handoff, share the findings and evidence links without including credential values or recovery material.

## Pitfalls

- Include `in:anywhere` when searching for a bounce, since Gmail can place delivery reports in Spam.
- Use filename filters and metadata for corroboration, since full message or attachment reads can expose credentials.
- Scope bounce evidence to the matching message and recipient, since a delivery failure for one copy cannot establish what happened to a separate email.

## Verification

Check that every reported conclusion maps to a specific search match or metadata record, and mark attachment contents and credential exposure as unverified unless independently confirmed.