---
name: ta-o-avatar-cho-bot-ba
description: Tạo avatar cho bot bằng model ảnh của Codex và lưu vào openmausbot
---

# Tạo avatar cho bot bằng model ảnh của Codex và lưu vào openmausbot

A workflow saved from a run in chat. Run it with the run_workflow tool (name "ta-o-avatar-cho-bot-ba"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Command: Run which codex `which "$OMB_ARG_VALUE"; codex --version 2>&1; codex --help 2>&1 | head -40; codex features list 2>&1 | grep -i image` (value: value, default "codex")
2. Command: Run mkdir -p <workspace>… `mkdir -p <workspace>/avatars && cd ~`
3. AI: Write list.tsv (your judgement)
4. Command: Run gen(){ name="$1" `cd <workspace>/avatars && gen(){ name="$1"; desc="$2`
5. AI: Write the file (your judgement)
