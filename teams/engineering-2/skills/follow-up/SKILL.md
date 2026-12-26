---
name: follow-up
description: follow up
---

# follow up

A workflow saved from a run in chat. Run it with the run_workflow tool (name "follow-up"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Command: Run /bin/bash -lc 'cat <workspace>… `/bin/bash -lc 'cat <workspace>/memory/figure.md'`
2. Gmail: Search emails (gmail.search_emails)
