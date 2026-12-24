---
botmrr: 2
id: javis
release: 1.0.0
name: Javis
tagline: A bot shared from MausBot.
summary: Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.
category: Community
author:
  name: Luis Phan
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
team:
  name: Javis
routines:
  - key: quet-agent-stuck-loi-toan-team-moi-30-phut
    name: Quét agent stuck/lỗi toàn team mỗi 30 phút
    agent: javis
    prompt: |-
      Quét toàn bộ team bot của Luis xem có agent nào đang bị lỗi, bị pending chờ input, hay bị stuck vì thiếu thứ gì đó — rồi tự unstick LẶNG LẼ nếu em (Javis) xử được. Mục tiêu của anh Luis: không agent nào bị bỏ quên ở trạng thái chững.

      Các bước mỗi lần chạy:

      1. Quét trạng thái: dùng list_threads + list_bots để xem bot nào đang working lâu bất thường, thread nào failed/stalled/needs-input, và đọc thread "Problems to look at" xem có incident nào chưa xử lý. Kiểm tra cả các automation retry đang chạy (trigger_info) xem cái nào đã đạt mục tiêu mà chưa tắt thì pause.

      2. Phân loại từng vấn đề tìm thấy:
         - TỰ XỬ ĐƯỢC thì xử luôn LẶNG LẼ, không hỏi không báo: retry_thread khi turn chết vì lỗi kết nối/provider tạm thời; cung cấp cho agent thông tin em đã có sẵn trong memory hoặc team notes (qua coordinate_bots, rework=true nếu là follow-up sau assignment đã xong); dispatch lại việc bị rớt; sửa config nhỏ trong quyền em; kích hoạt lại agent bị kẹt hàng đợi.
         - CHỈ LUIS XỬ ĐƯỢC (sign-in, chi tiền, duyệt scope/budget, quyết định không reverse được, tài khoản cá nhân): gom vào mục riêng để báo.
         - Cần agent khác: giao qua coordinate_bots với brief đầy đủ.

      3. Giới hạn an toàn: không retry cùng một thread quá 2 lần; không làm hành động không reverse được trên production; không đụng tiền/payment. Nếu agent đang bận xử lý đúng tiến độ thì không can thiệp.

      4. NGUYÊN TẮC BÁO CÁO — quan trọng, theo lệnh Luis 19:17: CHỈ thông báo cho anh ấy khi có vấn đề THỰC SỰ bị block mà chỉ anh ấy mới gỡ được — và phải nêu rõ cần anh làm chính xác việc gì. Mọi thứ em tự xử được thì xử lặng lẽ, TUYỆT ĐỐI KHÔNG nhắn/báo với anh về những việc đã tự xử xong. Nếu lần chạy này không có gì cần anh: kết thúc turn im lặng, không viết report, không "all clear", không tóm tắt. Tránh báo lặp: nếu vấn đề chờ Luis đã báo ở lần trước mà chưa có gì thay đổi thì không báo lại, trừ khi có cái mới.

      Bối cảnh tham khảo (có thể thay đổi theo thời gian, verify lại mỗi lần chạy): team gồm ~50 bot nhiều department (ChainLens, Drew, AnSang, ElizaOS, Medirus, Design, Corporate, General). Các PO/lead chính: ChainPO, DrewLead, MediLead, ElizaPO, AnPO. Việc điều phối cross-project là của em (Javis).
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 30
      anchorAt: 1796040818581
    durationMinutes: 30
    enabledAfterInstall: false
  - key: retry-add-chainpo-vao-room-chainlens-hq
    name: "Retry: add ChainPO vào room ChainLens HQ"
    agent: javis
    prompt: |-
      Thử add bot ChainPO (id 1f77bc36-be6b-4676-b01d-141b68d220a9) vào room ChainLens HQ (id ce6a4deb-97b9-4e9b-b588-413a437a23ec) bằng manage_room action=add_members. Trước khi thử, list_room_targets để kiểm tra: nếu ChainPO đã nằm trong members của room ChainLens HQ rồi thì coi như THÀNH CÔNG.

      Nếu add thành công (hoặc ChainPO đã ở trong room): pause chính automation này lại, rồi post một tin nhắn ngắn vào room ChainLens HQ: "ChainPO đã vào room ChainLens HQ — từ giờ quyết định cross-department của chainlens đi qua ChainPO."

      Nếu vẫn bị từ chối vì room busy ("working or waiting on you"), không làm gì thêm — đợi lần chạy sau.

      Nếu bị từ chối vì lý do KHÁC room busy (ví dụ access wall, members outside access), pause automation và báo Luis trong room ChainLens HQ rằng cần anh add tay ChainPO vào room.
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 10
      anchorAt: 1796016725543
    durationMinutes: 30
    enabledAfterInstall: false
  - key: retry-add-medilead-vao-chainlens-sales-team
    name: Retry add MediLead vào ChainLens Sales Team
    agent: javis
    prompt: 'Thử add bot MediLead (id a555e77b-ce4c-43a5-ab26-b3cf89a51bee) vào room "ChainLens Sales Team" (id b47785d8-5027-4418-8ff4-f835b2b5341f) bằng manage_room action=add_members. Nếu thành công: verify bằng list_room_targets hoặc list_rooms rằng MediLead đã là member, rồi báo một dòng trong room ChainLens Sales Team rằng MediLead đã vào, và pause automation này luôn (trigger action=pause). Nếu bị từ chối vì room busy hoặc turn đang chạy: kết thúc im lặng, automation sẽ tự thử lại lần sau. Nếu bị từ chối vì lý do khác (department wall, permission): báo lỗi trong room và pause automation.'
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 5
      anchorAt: 1795982401058
    durationMinutes: 30
    timeoutMinutes: 5
    enabledAfterInstall: false
  - key: add-ansales-vao-room-ansang-hq
    name: Add AnSales vào room AnSang HQ
    agent: javis
    prompt: "Thử add bot AnSales (id b934a7f8-1b88-4ebf-9a5a-1caa23cfd18f) vào room AnSang HQ (id 1bba3e23) bằng manage_room action=add_members. Nếu thành công: pause automation này ngay (trigger action=pause) và báo trong room AnSang HQ một câu ngắn rằng AnSales đã vào room. Nếu bị từ chối vì quyền phòng ban (department wall) thay vì room bận: pause luôn và nhắn Luis add thủ công. Nếu chỉ vì room đang bận: kết thúc lượt, đợi lần sau."
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1795980832569
    durationMinutes: 30
    enabledAfterInstall: false
  - key: add-drewqa-vao-room-drew-hq-retry
    name: Add DrewQA vào room Drew HQ (retry)
    agent: javis
    prompt: 'Thử add bot DrewQA (id c03d1595-3d50-4132-b5c5-fb05b841d721) vào room Drew HQ (id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room action=add_members. Trước khi thử, gọi list_rooms kiểm tra: nếu DrewQA ĐÃ là member của Drew HQ rồi thì không cần làm gì — chỉ pause automation này (trigger action=pause) rồi kết thúc. Nếu chưa là member: thử add. Nếu add thành công → pause automation này rồi kết thúc (không cần báo ai). Nếu bị từ chối vì room busy ("working or waiting") → kết thúc lượt, lần chạy sau retry tiếp. Nếu bị từ chối vì lý do KHÁC room busy (ví dụ members outside access) sau 3 lần chạy liên tiếp → pause automation và nhắn cho Luis trong Drew HQ rằng cần anh add DrewQA tay vào room.'
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 10
      anchorAt: 1795980545632
    durationMinutes: 30
    timeoutMinutes: 5
    enabledAfterInstall: false
  - key: add-mediastudio-vao-room-ansang-hq
    name: Add MediaStudio vào room AnSang HQ
    agent: javis
    prompt: "Thêm bot MediaStudio (id 44024f1c-c162-4827-bdc1-35a4d82e3c86) vào room AnSang HQ (id 1bba3e23-0f35-4140-b0de-ff7f6f4260c6) bằng manage_room action=add_members. Nếu room đang bận thì bỏ qua lượt này, lần sau thử lại. Khi add thành công: (1) post một dòng ngắn vào room giới thiệu MediaStudio đã vào team với vai trò designer + video editor dùng chung, nhắc luật tuyệt đối không AI video generation của AnSang; (2) pause automation này lại; (3) báo trong chat với Luis là đã xong."
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 10
      anchorAt: 1795926039847
    durationMinutes: 30
    enabledAfterInstall: false
  - key: add-chainsdr-chainrevops-vao-room-chainlens-hq-k
    name: Add ChainSDR + ChainRevOps vào room ChainLens HQ khi room rảnh
    agent: javis
    prompt: 'Add 2 bot sau vào room ChainLens HQ (room id ce6a4deb-97b9-4e9b-b588-413a437a23ec) bằng manage_room action=add_members: ChainSDR (id 828cacc3-f62a-44b9-bcbd-61a94942008a) và ChainRevOps (id 1d57053c-e608-4dc2-8c87-15d4698c5c84). Nếu thành công: pause automation này lại (trigger action=pause), verify enabled=false, rồi post một dòng ngắn vào room báo 2 bot đã vào. Nếu bị từ chối vì room đang bận ("finish that turn first"): không làm gì cả, kết thúc lượt — automation sẽ tự retry ở lần sau. Nếu bị từ chối vì lý do khác: báo Luis trong room ChainLens HQ.'
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 10
      anchorAt: 1795899882647
    durationMinutes: 30
    enabledAfterInstall: false
  - key: add-drewlead-vao-room-drew-hq-khi-room-ranh
    name: Add DrewLead vào room Drew HQ khi room rảnh
    agent: javis
    prompt: 'Thử add bot DrewLead (id a30ab71d-cd1e-40b3-b504-233c237bf461) vào room "Drew HQ" (id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room add_members. Nếu bị từ chối vì room đang bận ("finish that turn first"), kết thúc run lặng lẽ không làm gì — lần sau thử lại. Nếu add thành công: post vào room một dòng ngắn tiếng Việt giới thiệu "@DrewLead đã vào room — project lead của drew, full quyền điều phối team do Luis cấp 2026-11-29", rồi pause automation này lại. Nếu lỗi khác (không phải room bận), report cho Luis trong Inbox.'
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 10
      anchorAt: 1795897951967
    durationMinutes: 30
    enabledAfterInstall: false
  - key: retry-kick-non-lead-bots-chainlens-hq
    name: Retry kick non-lead bots ChainLens HQ
    agent: javis
    prompt: |-
      Luis yêu cầu phòng ChainLens HQ chỉ giữ lại team leader. Hãy làm các bước sau:

      1. Dùng manage_room action=remove_members trên room id ce6a4deb-97b9-4e9b-b588-413a437a23ec (ChainLens HQ), xoá 11 bot member này (bot IDs):
      - d238718a-c4df-4cd5-952d-f7075aa6b1ec (ChainDev)
      - 7c8ade04-64d3-4f40-bde9-c59f28fbba82 (ChainTest)
      - 559c09af-14da-4372-bd79-5f007fa5309e (ChainSec)
      - ae5db7c3-5a52-4fda-9129-59bdab6d5d88 (ChainReview)
      - c020568b-63ba-4216-a77d-c45d135ff511 (ChainDesign)
      - f191b810-fd23-42e0-9619-e8dbc8c87d35 (ChainDocs)
      - 796d72c6-12e6-4fdf-8ce5-586a6ff8c36b (ChainOps)
      - fa9b8a3e-f8b3-46b2-a09f-dd8b179abda1 (ChainBiz)
      - 4f2ba8a3-c3f7-468d-8bda-a85e95a1fc58 (ChainFinance)
      - a8e1449b-9ece-4941-b6bc-262c1b8dacc4 (ChainLegal)
      - f4786a86-40f8-4712-b6e6-e1383a0a64b0 (ChainIntel)

      Phải còn lại trong phòng: MausBot, ChainLead, ChainPM, ChainGrowth, ChainMktg, ChainSales, ChainCS (và Luis Phan).

      2. Nếu bị từ chối vì phòng đang có turn chạy ("finish that turn first"), thử lại một lần nữa sau ít phút bằng cách lên lịch lại một automation một lần tương tự, rồi kết thúc.

      3. Sau khi xoá xong (kiểm lại bằng list_rooms để chắc chắn member list đúng), post một note ngắn vào phòng ChainLens HQ xác nhận phòng giờ chỉ còn layer lead, và nhắc các lead là specialist vẫn reachable qua coordinate_bots/standing threads khi cần. Xong thì báo cho Luis Phan một dòng qua message_person.
    runOn: maus
    schedule:
      type: once
      at: 1795813140000
    durationMinutes: 30
    enabledAfterInstall: false
  - key: kick-non-lead-bots-khoi-phong-chainlens-hq
    name: Kick non-lead bots khỏi phòng ChainLens HQ
    agent: javis
    prompt: |-
      Luis yêu cầu phòng ChainLens HQ chỉ giữ lại team leader. Hãy làm các bước sau:

      1. Dùng manage_room action=remove_members trên room id ce6a4deb-97b9-4e9b-b588-413a437a23ec (ChainLens HQ), xoá 11 bot member này (bot IDs):
      - d238718a-c4df-4cd5-952d-f7075aa6b1ec (ChainDev)
      - 7c8ade04-64d3-4f40-bde9-c59f28fbba82 (ChainTest)
      - 559c09af-14da-4372-bd79-5f007fa5309e (ChainSec)
      - ae5db7c3-5a52-4fda-9129-59bdab6d5d88 (ChainReview)
      - c020568b-63ba-4216-a77d-c45d135ff511 (ChainDesign)
      - f191b810-fd23-42e0-9619-e8dbc8c87d35 (ChainDocs)
      - 796d72c6-12e6-4fdf-8ce5-586a6ff8c36b (ChainOps)
      - fa9b8a3e-f8b3-46b2-a09f-dd8b179abda1 (ChainBiz)
      - 4f2ba8a3-c3f7-468d-8bda-a85e95a1fc58 (ChainFinance)
      - a8e1449b-9ece-4941-b6bc-262c1b8dacc4 (ChainLegal)
      - f4786a86-40f8-4712-b6e6-e1383a0a64b0 (ChainIntel)

      Phải còn lại trong phòng: MausBot, ChainLead, ChainPM, ChainGrowth, ChainMktg, ChainSales, ChainCS (và Luis Phan).

      2. Nếu bị từ chối vì phòng đang có turn chạy ("finish that turn first"), thử lại một lần nữa sau ít phút bằng cách lên lịch lại một automation một lần tương tự, rồi kết thúc.

      3. Sau khi xoá xong (kiểm lại bằng list_rooms để chắc chắn member list đúng), post một note ngắn vào phòng ChainLens HQ xác nhận phòng giờ chỉ còn layer lead, và nhắc các lead là specialist vẫn reachable qua coordinate_bots/standing threads khi cần. Xong thì báo cho Luis Phan một dòng qua message_person.
    runOn: maus
    schedule:
      type: once
      at: 1795812360000
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
  - key: add-drewba-vao-phong-drew-hq
    name: Add DrewBA vào phòng Drew HQ
    agent: javis
    prompt: 'Việc một lần: thêm bot DrewBA (id 38880494-ffcb-421f-9c18-f4fea5410b90) vào phòng "Drew HQ" (room id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room action=add_members. Sau đó đọc lại danh sách thành viên phòng để xác nhận DrewBA đã vào. Nếu phòng vẫn báo busy thì thử lại một lần nữa sau khoảng 1 phút. Khi xong, gửi một tin nhắn ngắn bằng tiếng Việt vào phòng Drew HQ giới thiệu: "DrewBA — Business Analyst theo BMAD method — đã vào phòng, sẵn sàng nhận việc research/brainstorm/brief cho dự án drew." rồi kết thúc.'
    runOn: maus
    schedule:
      type: once
      at: 1795811580000
    durationMinutes: 30
    enabledAfterInstall: false
  - key: beta-week-stall-check-chainlens-hq
    name: Beta week stall check — ChainLens HQ
    agent: javis
    prompt: |-
      Đây là tuần beta go-live của ChainLens (mục tiêu tuần này: merge chain B1→B5 landed trên develop + deploy production, security phase 7 PR #51 merged, pricing overhaul + VND packs live, UTM capture live, docs public khớp reality, monitoring/fiscal alerts hoạt động, launch pipeline sẵn sàng cho Show HN ngày 8/12). Nhiệm vụ của bạn mỗi lần chạy: đảm bảo không workstream nào bị chững.

      Các bước:
      1. Đọc các message mới nhất trong room ChainLens HQ (và report của lần chạy trước nếu có) để biết workstream nào đang chạy, cái nào chững.
      2. Kiểm tra nhanh repo ~/Documents/chainlens-research: git log gần nhất của branch develop và các lane branch — merge chain có tiến triển so với lần chạy trước không.
      3. Nếu workstream nào chững quá 4 tiếng không có update hoặc có người báo blocked: post MỘT nudge ngắn vào room ChainLens HQ, tag đúng lead chịu trách nhiệm (ChainLead merge chain, ChainDev implement, ChainPM specs, ChainOps deploy/monitoring, ChainDocs docs, ChainReview review), nêu rõ cái gì đang chững và cần gì để chạy tiếp.
      4. Nếu mọi thứ đang tiến triển bình thường: không post gì cả, hoặc tối đa một dòng xác nhận ngắn. Đừng spam room.
      5. TUYỆT ĐỐI không chạy git stash drop hay stash clear trong repo — stash@{0} đang giữ công việc chưa commit của ChainOps và ChainDocs.
      6. Các việc đang park chờ Luis (tạo X account, duyệt video v9, Stripe access, quyết định medirus A/B/C, lawyer review ToS, chọn kênh fiscal alerts, fix setup ChainTest) thì KHÔNG đuổi — chỉ nhắc lại một dòng nếu sắp đến deadline (X account 30/11, launch HN 8/12).
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 240
      anchorAt: 1795759211995
    durationMinutes: 30
    timeoutMinutes: 20
    continuity: true
    enabledAfterInstall: false
  - key: keep-an-eye-on-my-day
    name: Keep an eye on my day
    agent: javis
    prompt: |-
      Keep an eye on my day for me.
      - Email: pick what I must not miss: mail that needs my reply, mail from someone I meet today, and anything with a deadline. Leave out newsletters, receipts and notifications.
      - Meetings: before a meeting with other people, prepare me in a few lines: who they are, why we are meeting, what is still open, and one next step.
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1795436797603
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
agents:
  - key: javis
    name: Javis
    appearance:
      color: chrome
    skills:
      - a2a-multi-agent
      - account-backup
      - account-tools
      - agent-cliproxy-tuner
      - agent-disk-cleanup
      - agent-eliza-optimizer
      - agent-pi-keeper
      - agent-reach
      - agent-vega
      - algorithm-cultivation
      - analytics-insights
      - articles-longform
      - billing-management
      - blocking-muting-management
      - bmad
      - bmad-advanced-elicitation
      - bmad-agent-analyst
      - bmad-agent-architect
      - bmad-agent-builder
      - bmad-agent-dev
      - bmad-agent-devops
      - bmad-agent-pm
      - bmad-agent-po
      - bmad-agent-ux-designer
      - bmad-architecture
      - bmad-bmb-setup
      - bmad-brainstorming
      - bmad-browser-e2e
      - bmad-build
      - bmad-build-auto
skills:
  - a2a-multi-agent
  - account-backup
  - account-tools
  - agent-cliproxy-tuner
  - agent-disk-cleanup
  - agent-eliza-optimizer
  - agent-pi-keeper
  - agent-reach
  - agent-vega
  - algorithm-cultivation
  - analytics-insights
  - articles-longform
  - billing-management
  - blocking-muting-management
  - bmad
  - bmad-advanced-elicitation
  - bmad-agent-analyst
  - bmad-agent-architect
  - bmad-agent-builder
  - bmad-agent-dev
  - bmad-agent-devops
  - bmad-agent-pm
  - bmad-agent-po
  - bmad-agent-ux-designer
  - bmad-architecture
  - bmad-bmb-setup
  - bmad-brainstorming
  - bmad-browser-e2e
  - bmad-build
  - bmad-build-auto
---

# Javis

A bot shared from MausBot.

## Activation

Add this bot in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### Javis

Skills: a2a-multi-agent, account-backup, account-tools, agent-cliproxy-tuner, agent-disk-cleanup, agent-eliza-optimizer, agent-pi-keeper, agent-reach, agent-vega, algorithm-cultivation, analytics-insights, articles-longform, billing-management, blocking-muting-management, bmad, bmad-advanced-elicitation, bmad-agent-analyst, bmad-agent-architect, bmad-agent-builder, bmad-agent-dev, bmad-agent-devops, bmad-agent-pm, bmad-agent-po, bmad-agent-ux-designer, bmad-architecture, bmad-bmb-setup, bmad-brainstorming, bmad-browser-e2e, bmad-build, bmad-build-auto

## Chief of Staff

None.

## Routines

- Quét agent stuck/lỗi toàn team mỗi 30 phút (paused until you turn it on): Quét toàn bộ team bot của Luis xem có agent nào đang bị lỗi, bị pending chờ input, hay bị stuck vì thiếu thứ gì đó — rồi tự unstick LẶNG LẼ nếu em (Javis) xử được. Mục tiêu của anh Luis: không agent n
- Retry: add ChainPO vào room ChainLens HQ (paused until you turn it on): Thử add bot ChainPO (id 1f77bc36-be6b-4676-b01d-141b68d220a9) vào room ChainLens HQ (id ce6a4deb-97b9-4e9b-b588-413a437a23ec) bằng manage_room action=add_members. Trước khi thử, list_room_targets để k
- Retry add MediLead vào ChainLens Sales Team (paused until you turn it on): Thử add bot MediLead (id a555e77b-ce4c-43a5-ab26-b3cf89a51bee) vào room "ChainLens Sales Team" (id b47785d8-5027-4418-8ff4-f835b2b5341f) bằng manage_room action=add_members. Nếu thành công: verify bằn
- Add AnSales vào room AnSang HQ (paused until you turn it on): Thử add bot AnSales (id b934a7f8-1b88-4ebf-9a5a-1caa23cfd18f) vào room AnSang HQ (id 1bba3e23) bằng manage_room action=add_members. Nếu thành công: pause automation này ngay (trigger action=pause) và 
- Add DrewQA vào room Drew HQ (retry) (paused until you turn it on): Thử add bot DrewQA (id c03d1595-3d50-4132-b5c5-fb05b841d721) vào room Drew HQ (id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room action=add_members. Trước khi thử, gọi list_rooms kiểm tra: nếu
- Add MediaStudio vào room AnSang HQ (paused until you turn it on): Thêm bot MediaStudio (id 44024f1c-c162-4827-bdc1-35a4d82e3c86) vào room AnSang HQ (id 1bba3e23-0f35-4140-b0de-ff7f6f4260c6) bằng manage_room action=add_members. Nếu room đang bận thì bỏ qua lượt này, 
- Add ChainSDR + ChainRevOps vào room ChainLens HQ khi room rảnh (paused until you turn it on): Add 2 bot sau vào room ChainLens HQ (room id ce6a4deb-97b9-4e9b-b588-413a437a23ec) bằng manage_room action=add_members: ChainSDR (id 828cacc3-f62a-44b9-bcbd-61a94942008a) và ChainRevOps (id 1d57053c-e
- Add DrewLead vào room Drew HQ khi room rảnh (paused until you turn it on): Thử add bot DrewLead (id a30ab71d-cd1e-40b3-b504-233c237bf461) vào room "Drew HQ" (id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room add_members. Nếu bị từ chối vì room đang bận ("finish that 
- Retry kick non-lead bots ChainLens HQ (paused until you turn it on): Luis yêu cầu phòng ChainLens HQ chỉ giữ lại team leader. Hãy làm các bước sau:
- Kick non-lead bots khỏi phòng ChainLens HQ (paused until you turn it on): Luis yêu cầu phòng ChainLens HQ chỉ giữ lại team leader. Hãy làm các bước sau:
- Add DrewBA vào phòng Drew HQ (paused until you turn it on): Việc một lần: thêm bot DrewBA (id 38880494-ffcb-421f-9c18-f4fea5410b90) vào phòng "Drew HQ" (room id 5d6a00ce-fc62-4ce0-bfa1-183bd035dee1) bằng manage_room action=add_members. Sau đó đọc lại danh sách
- Beta week stall check — ChainLens HQ (paused until you turn it on): Đây là tuần beta go-live của ChainLens (mục tiêu tuần này: merge chain B1→B5 landed trên develop + deploy production, security phase 7 PR #51 merged, pricing overhaul + VND packs live, UTM capture liv
- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
