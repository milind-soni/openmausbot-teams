---
name: ca-a-u-o-c-soul
description: "Ca đầu: đọc soul, sổ tay, LAN-RANH-DO.md, rồi lập VIEC.md lần đầu từ nhật ký hôm nay, tinh-trang/*.md, thu-kho/so-kho.md, trinh-sat/, cai-tien/, memory và bảng"
---

# Ca đầu: đọc soul, sổ tay, LAN-RANH-DO.md, rồi lập VIEC.md lần đầu từ nhật ký hôm nay, tinh-trang/*.md, thu-kho/so-kho.md, trinh-sat/, cai-tien/, memory và bảng

A workflow saved from a run in chat. Run it with the run_workflow tool (name "ca-a-u-o-c-soul"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Command: Run ls -la `cd "~/Desktop/FOLDER LÀM VIỆC/mausbot-ops" && ls -la && echo ---- && cat so-tay/quan-viec.md && echo --` (file: file, default "LAN-RANH-DO.md"; value: value, default "tinh-trang"; value_2: value_2, default "thu-kho"; value_3: value_3, default "trinh-sat"; value_4: value_4, default "cai-tien")
2. Command: Run for f in nhat-ky/*.md tinh-trang/*.md thu-kho/so-kho.md tri… `cd "~/Desktop/FOLDER LÀM VIỆC/mausbot-ops" && for f in nhat-ky/*.md tinh-trang/*.md thu-kho/"$OMB_ARG_F` (file: file, default "LAN-RANH-DO.md"; file: file_2, default "so-kho.md")
3. Command: Run ls "$M" | head -80 `M=~/.claude/projects/-Users-ng-trtai-06-Desktop-FOLDER-L-M-VI-C/memory; ls "$M" | head -80; echo ----; grep -rnE "Dở|Chờ`
4. Command: Run wc -l "$M/MEMORY.md" `M=~/.claude/projects/-Users-ng-trtai-06-Desktop-FOLDER-L-M-VI-C/memory; wc -l "$M/MEMORY.md"; grep -nE "Dở|Chờ|chưa" "$M`
5. Command: Run F="~/Desktop/FOLDER LÀM VIỆC/kp3-marketing… `F="~/Desktop/FOLDER LÀM VIỆC/kp3-marketing/outputs/he-thong-agent/2026-12-01-bang-ke-cho-mo.md"; wc -l `
6. Command: Run cat "$M/mausbot-ops-doi-van-hanh.md" | cut -c1-400 | head -… `M=~/.claude/projects/-Users-ng-trtai-06-Desktop-FOLDER-L-M-VI-C/memory; cat "$M/mausbot-ops-doi-van-hanh.md" | cut -c1-4` (file: file, default "LAN-RANH-DO.md"; file: file_3, default "VIEC.md")
7. AI: Edit files (your judgement)
