---
name: ca-a-u-tie-n-chi
description: Ca đầu tiên, CHỈ ĐỌC (đang có một phiên Claude Code khác làm trong thư mục Xưởng, không sửa file, không commit, không deploy). 1) Đọc ~/Desktop
---

# Ca đầu tiên, CHỈ ĐỌC (đang có một phiên Claude Code khác làm trong thư mục Xưởng, không sửa file, không commit, không deploy). 1) Đọc ~/Desktop

A workflow saved from a run in chat. Run it with the run_workflow tool (name "ca-a-u-tie-n-chi"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Command: Run cat mausbot-ops/runbook/xuong-hoat-hinh.md `cd "$OMB_ARG_PATH LÀM VIỆC"; cat mausbot-ops/runbook/"$OMB_ARG_FILE"; echo "-----"; wc -l "Nghiên cứu/agent-video-cartoo` (path: path, default "~/Desktop/FOLDER"; file: file, default "xuong-hoat-hinh.md"; file: file_2, default "CLAUDE.md"; value: value, default "mausbot-ops"; value_2: value_2, default "mausbot-ops/nhat-ky")
2. Command: Run cat CLAUDE.md `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon"; cat "$OMB_ARG_FILE_2"; echo "-----"; ls; ls .claude 2>/dev/n` (path: path, default "~/Desktop/FOLDER"; file: file, default "xuong-hoat-hinh.md"; file: file_2, default "CLAUDE.md"; value: value, default "mausbot-ops"; value_3: value_3, default "xem-series"; value_4: value_4, default "xuong-worker"; value_5: value_5, default "xuong-kho-de")
3. Command: Run ls -la $L/xuong-*.log $L/xem-series.log `L=~/.config/kp3/logs; ls -la $L/xuong-*.log $L/xem-series.log; echo "== KHO-DE tail"; tail -40 $L/xuong-kho-de.log | sed`
4. Command: Run grep -c "" $L/xuong-worker.log `L=~/.config/kp3/logs; grep -c "" $L/xuong-worker.log; grep -vE "Connection terminated|ECONNRESET|TLS connection|connecti`
5. Command: Run ls `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; ls; ls api/src/db | head; grep -rhoE "create table (if n` (path: path, default "~/Desktop/FOLDER")
6. Command: Run grep -n "job\b\|create table job" -A25 api/src/db/migration… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; grep -n "job\b\|create table job" -A25 api/src/db/migrat` (path: path, default "~/Desktop/FOLDER")
7. Command: Run grep -vE "^\s*#" scripts/xuong-worker-launchd.sh | grep -nE… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; grep -vE "^\s*#" scripts/xuong-worker-launchd.sh | grep ` (path: path, default "~/Desktop/FOLDER")
8. Command: Run sed -n 1,40p api/src/worker-main.ts | grep -nE "env|dotenv|… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; sed -n 1,40p api/src/worker-main.ts | grep -nE "env|dote` (path: path, default "~/Desktop/FOLDER")
9. Command: Run cat > q.mjs <<'EOF' `W="$PWD"; cat > q.mjs <<'EOF'` (value: value, default "mausbot-ops"; value_6: value_6, default "theo")
10. Command: Run git branch --show-current `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu"; git branch --show-current; git log -1 --format='%h %ci %s'; git "$OMB_ARG_VALUE_` (path: path, default "~/Desktop/FOLDER"; value: value, default "mausbot-ops"; value_7: value_7, default "status"; value_8: value_8, default "agent-video-cartoon")
11. Command: Run git log --format='%h %ci %s' @{u}..HEAD `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu"; git log --format='%h %ci %s' @{u}..HEAD; echo; git "$OMB_ARG_VALUE_7" --porcelai` (path: path, default "~/Desktop/FOLDER"; value: value, default "mausbot-ops"; value_7: value_7, default "status"; value_8: value_8, default "agent-video-cartoon")
12. Command: Run grep -rnE "\bB[23]\b" --include="*.md" . 2>/dev/null | grep… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon"; grep -rnE "\bB[23]\b" --include="*.md" . 2>/dev/null | grep ` (path: path, default "~/Desktop/FOLDER")
13. Command: Run cat agent-video-cartoon/ban-giao/2026-11-07-agent-so-lieu-b… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu"; cat agent-video-cartoon/ban-giao/2026-11-07-agent-so-lieu-b2-b3.md | cut -c1-400` (path: path, default "~/Desktop/FOLDER")
14. Command: Run cat > q2.mjs <<'EOF' `cd "$PWD"; cat > q2.mjs <<'EOF'` (value: value, default "mausbot-ops"; value_9: value_9, default "cho")
15. Command: Run cat ~/.claude/projects/-Users-ng-trtai-06-Desktop-FOLDER-L-… `cat ~/.claude/projects/-Users-ng-trtai-06-Desktop-FOLDER-L-M-VI-C/memory/agent-so-lieu-tiktok.md | cut -c1-300 | head -3`
16. Command: Run grep -nE "\"name\"" wrangler.jsonc | head -2 `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; grep -nE "\"name\"" wrangler.jsonc | head -2; timeout 60` (path: path, default "~/Desktop/FOLDER")
17. Command: Run cat scripts/wrangler.sh | grep -vE "^\s*#" | head -20 | sed… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; cat scripts/wrangler.sh | grep -vE "^\s*#" | head -20 | ` (path: path, default "~/Desktop/FOLDER")
18. Command: Run bash scripts/wrangler.sh deployments list 2>&1 | grep -vE "… `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon/app"; bash scripts/wrangler.sh deployments list 2>&1 | grep -v` (path: path, default "~/Desktop/FOLDER")
19. Command: Run sed -i '' -e "s/select count(\*)::int n, to_char(max(create… `cd "$PWD"; sed -i '' -e "s/select count(\*)::int n, to_char(max(created_at) at time zone 'Asia\/Saigon','DD\/MM HH24:MI'` (path: path, default "~/Desktop/FOLDER")
20. Command: Run find app/api/src app/web/src series duyet .claude -newermt … `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu/agent-video-cartoon"; find app/api/src app/web/src series duyet .claude -newermt "` (path: path, default "~/Desktop/FOLDER"; date: date, default "2026-12-02")
21. Command: Run git status --porcelain -- agent-video-cartoon | grep -v "^ … `cd "$OMB_ARG_PATH LÀM VIỆC/Nghiên cứu"; git "$OMB_ARG_VALUE_7" --porcelain -- "$OMB_ARG_VALUE_8" | grep -v "^ D" | cut -` (path: path, default "~/Desktop/FOLDER"; value: value, default "mausbot-ops"; value_7: value_7, default "status"; value_8: value_8, default "agent-video-cartoon")
22. AI: Write 2026-12-02-xuong.md (your judgement)
23. File: Write 2026-12-02-xuong.md
24. Command: Run rm -f q.mjs q2.mjs `rm -f q.mjs q2.mjs`
