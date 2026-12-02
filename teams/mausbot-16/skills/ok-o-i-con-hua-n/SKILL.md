---
name: ok-o-i-con-hua-n
description: Ok, đổi con Huấn luyện sang DeepSeek đi.
---

# Ok, đổi con Huấn luyện sang DeepSeek đi

A workflow saved from a run in chat. Run it with the run_workflow tool (name "ok-o-i-con-hua-n"), putting values from the request in its args. Where that tool isn't available, do these steps in order with the values in workflow.json beside this file; a step marked as your judgement is yours to do well, the rest repeat exactly.

1. Teammates: Huấn luyện each get their part at once (coordinate_bots); wait for every reply
   - Huấn luyện: Đây là lượt thử engine mới (DeepSeek V4.1 Flash) của bạn. Làm đúng 3 bước, không làm gì khác: 1. Đọc file ~/Desktop/FOLDER LÀM VIỆC/mausbot-ops/LAN-RANH-DO.md và đếm xem có bao nhiêu luật được đánh số. 2. Chạy lệnh shell `date` và `ls "~/Desktop/FOLDER LÀM VIỆC/maus
   Done when: Có file _thu-deepseek.txt với 3 dòng, hoặc báo nguyên văn lỗi ở bước hỏng.
   A reply that falls short goes back, up to 1 more round
2. AI: Review what came back and report (your judgement)
