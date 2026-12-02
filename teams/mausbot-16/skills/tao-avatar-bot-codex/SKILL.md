---
name: tao-avatar-bot-codex
description: "Tạo avatar cho bot trong OpenMausBot bằng model ảnh của Codex CLI trên máy anh Tài, cùng một phong cách (chuột xám 3D lông mềm, mỗi bot một màu nền và món đồ hợp việc), rồi gắn ảnh vào từng bot. Dùng khi anh nói 'tạo avatar cho bot', 'vẽ hình đại diện cho bot', 'đổi avatar con X', 'bot mới chưa có hình'."
---

# Tạo avatar bot bằng Codex

Thư mục ảnh: `<workspace>/avatars/` (đã có bộ 12 bot làm ngày 2026-12-03, file `<ten-bot>.png` gốc 1254px và `<ten-bot>-512.png`).

## Các bước

1. Lấy danh sách bot cần làm (list_bots). Nếu chỉ một con mới hay một con cần đổi, chỉ làm con đó.
2. Mỗi bot viết một dòng mô tả tiếng Anh: món đồ hợp việc + màu nền chưa con nào dùng. Ghi vào `avatars/list.tsv` dạng `ten-bot<TAB>mô tả`.
3. Tạo ảnh, chạy song song, mỗi lệnh một bot (nhớ `</dev/null`, thiếu nó vòng lặp `while read` chỉ chạy được 1 dòng):

```bash
cd ".../avatars" && gen(){ codex exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox "Use your built-in image generation tool to create ONE square avatar image, then copy it as PNG to ./$1.png in the current directory. Style for the whole set (must match): cute 3D mascot of a small gray mouse character with big pink ears and brown eyes, soft fuzzy felt/clay render like a Pixar plush, centered head-and-shoulders, plain solid background color, no text, no letters, no logos. This one: $2. Reply with the final file path only." </dev/null >"log-$1.txt" 2>&1; echo "$1 exit $?"; }
while IFS=$'\t' read -r n d; do gen "$n" "$d" & sleep 2; done < list.tsv; wait
```
   Bash timeout 1200000. Mỗi ảnh mất khoảng 1 phút. Ảnh gốc Codex nằm ở `~/.codex/generated_images/`.
4. Thu nhỏ còn 512px (PIL) và ghép tấm xem trước `tong-hop.png` (lưới 4 cột). Mở tấm ghép ra xem: lệch phong cách, có chữ hay sai món đồ thì vẽ lại con đó.
5. Gắn ảnh: app_settings set `bots.picture` với value `{"botId":"<id>","path":"<avatars>/<ten-bot>-512.png"}`. **Mỗi lượt chỉ đổi được tối đa 10 cài đặt**: quá 10 bot thì gắn 10 con, báo anh nhắn thêm một câu rồi gắn nốt.
6. Gắn tấm ghép vào chat (attach_file) và báo anh bảng: bot, hình gì, đã gắn chưa.
