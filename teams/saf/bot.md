---
botmrr: 2
id: saf
release: 1.0.0
name: saf
tagline: CEO
summary: Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.
category: Community
author:
  name: Community
license: Unspecified
outcomes:
  - Recreate this team without copying chat history or private settings.
setupMinutes: 2
requirements:
  apps: []
  capabilities: []
team:
  name: saf
routines:
  - key: retry-rent-ride-dashboard-task-for-temo
    name: Retry Rent Ride dashboard task for temo
    agent: saf
    prompt: |-
      أعد إرسال مهمة الداشبورد لتيمو (bot id 1f48ef80-40bb-4907-89ac-e3ec8c64cbbd) باستخدام coordinate_bots مع rework=true، بنفس التفاصيل الأصلية:

      مهمّة على بوت Rent Ride (إيمان) — الداشبورد على 127.0.0.1:3013 (host Mac، فولدر whatsapp-agent-4):

      1) شات بوكس في الداشبورد: لما الواتساب يكون متصل يكون فيه شات بيقدر يتكلم فيه إيمان مباشرة: تعديل السلوك، تعديل الردود، إضافة/تعديل صور، أي تعديل. نفس خط llmReply في agent.js بس بهوية المالك (حسام) من غير ما الرسالة توصل واتساب. الأوامر اللي بتعدّل السلوك لازم تتنفذ وتتpersist زي آلية LEARN الموجودة. البوت يستقبل طلبات صور من الداشبورد كمان.

      2) سجّل الشات ده في نفس شيت جوجل (ID: 1pZS2-RnlgpJ0pxuXvVahtVwHavVcXcK0DIDoJxRdZJQ) في تاب جديد اسمه "الترينج" (مش تاب "رسايل"!) — أعمدة: الوقت/نوع التعديل (سلوك/رد/صورة/سعر/تاني)/طلب المستخدم/رد البوت.

      المراجع:
      - agent.js فيه pipeline الردود + /simulate + معالجات LEARN/BOOKING/IMAGE — استعمل نفس الآليات.
      - sheet_sync.py بيرفع الرسايل لـ "رسايل" و"الحجوزات" عبر composio GOOGLESHEETS_VALUES_UPDATE مع auto_expand_sheet، والكتابة بمكان محسوب (آخر صف بالعمود A + 1) مش append — التاب "الترينج" لازم يراعي نفس الطريقة.
      - عشان composio execute من الـ shell لازم CI=false، والـ GET ممكن يرجع storedInFile فتقرا من outputFilePath.
      - الدايمون الرسمي الوحيد: com.rentride.whatsapp-agent (LaunchAgent maus.rent-ride.sheet-sync للسينك).
      - موديل fusion عبر freellmapi على localhost:3001 (fallback auto).
      - ⚠️ لو احتجت تعيد تشغيل الدايمون: لو الجلسة طايحة، رجع آخر auth.bak مكان auth قبل التشغيل.

      done_when: (أ) الشات في الداشبورد شغال ويرد بالـ pipeline الحالي + التعديلات بتتpersist، (ب) تاب "الترينج" اتعمل والرسايل بتتحط فيه بالترتيب، (ج) اختبار عملي: رسالة تعديل من الشات → شافتها في التاب → التأثير ظهر في سلوك البوت، (د) الدايمون راجع شغال والـ sheet-sync ماسك التاب الجديد.

      ابعت النتيجة مع أمثلة من الاختبار. لو تيمو وقع على حد موديل تاني، ابلغ حسام هنا في المحادثة.
    runOn: maus
    schedule:
      type: once
      at: 1795910460000
    durationMinutes: 30
    enabledAfterInstall: false
  - key: retry-rent-ride-dashboard-chat-task
    name: Retry Rent Ride dashboard chat task
    agent: saf
    prompt: "حسام طلب مني أضغط على تيمو (Coder) مهمة: شات بوكس في داشبورد Rent Ride (http://127.0.0.1:3013/) لما الواتساب يتصل — شات مع إيمان للتعديلات (السلوك/الردود/الصور) + تسجيل شات التعديلات (الترينج) في تاب جديد في شيت جوجل العملاء 1pZS2-RnlgpJ0pxuXvVahtVwHavVcXcK0DIDoJxRdZJQ + تعديل الدايمينات. تيمو كان فشل أول محاولة لأن حد OpenRouter بتاعه خلاص، والحد بيفتتح الساعة 02:00 مصر. دلوقتي: أرسل المهمة لتيمو تاني بـ rework=true بنفس التفاصيل الكاملة (الموقع 3013، تاب الترينج في الشيت، التعديل على daemons maus.rent-ride.sheet-sync وغيرها، مراجعة واختبار), وبعدها أبلغ حسام في الشات بالنتيجة."
    runOn: maus
    schedule:
      type: once
      at: 1795910460000
    durationMinutes: 30
    timeoutMinutes: 30
    enabledAfterInstall: false
  - key: keep-an-eye-on-my-day
    name: Keep an eye on my day
    agent: saf
    prompt: |-
      Keep an eye on my day for me.
      - Email: pick what I must not miss: mail that needs my reply, mail from someone I meet today, and anything with a deadline. Leave out newsletters, receipts and notifications.
      - Meetings: before a meeting with other people, prepare me in a few lines: who they are, why we are meeting, what is still open, and one next step.
    runOn: maus
    schedule:
      type: interval
      everyMinutes: 15
      anchorAt: 1794401322397
    durationMinutes: 30
    timeoutMinutes: 15
    enabledAfterInstall: false
agents:
  - key: saf
    name: saf
    title: CEO
    appearance:
      color: chrome
      mascotBody: jalebi
    recordBrowserSteps: true
    skills:
      - remotion-markup
      - ad-creative-video
      - arabic-motion-graphics
      - caption-animation
      - car-rental-video
      - countdown-video
      - gsap-core
      - gsap-frameworks
      - gsap-performance
      - gsap-plugins
      - gsap-react
      - gsap-scrolltrigger
      - gsap-timeline
      - gsap-utils
      - launch-video
      - lower-thirds
      - marketplace-monitor
      - multi-bot-isolation
      - panko-video-toolkit
      - remotion-motion-graphics
      - short-form-video
      - sound-and-music-sync
      - composio-cli
      - gepeto
      - oo
      - oo-create-skill
      - oo-find-skills
      - oo-publish-skill
      - pinokio
      - postiz
skills:
  - remotion-markup
  - ad-creative-video
  - arabic-motion-graphics
  - caption-animation
  - car-rental-video
  - countdown-video
  - gsap-core
  - gsap-frameworks
  - gsap-performance
  - gsap-plugins
  - gsap-react
  - gsap-scrolltrigger
  - gsap-timeline
  - gsap-utils
  - launch-video
  - lower-thirds
  - marketplace-monitor
  - multi-bot-isolation
  - panko-video-toolkit
  - remotion-motion-graphics
  - short-form-video
  - sound-and-music-sync
  - composio-cli
  - gepeto
  - oo
  - oo-create-skill
  - oo-find-skills
  - oo-publish-skill
  - pinokio
  - postiz
---

# saf

CEO

## Activation

Add this bot in MausBot with + → Import… and this folder's link, or give this file and its skills folder to any AI agent and ask it to work as this bot.

## Mission

Shared from MausBot. The bot arrives as a new copy with its skills and routines; routines start paused and chat history never travels.

## Outcomes

- Recreate this team without copying chat history or private settings.

## Connections

None. Each person connects their own accounts.

## Team

### saf (CEO)

Skills: remotion-markup, ad-creative-video, arabic-motion-graphics, caption-animation, car-rental-video, countdown-video, gsap-core, gsap-frameworks, gsap-performance, gsap-plugins, gsap-react, gsap-scrolltrigger, gsap-timeline, gsap-utils, launch-video, lower-thirds, marketplace-monitor, multi-bot-isolation, panko-video-toolkit, remotion-motion-graphics, short-form-video, sound-and-music-sync, composio-cli, gepeto, oo, oo-create-skill, oo-find-skills, oo-publish-skill, pinokio, postiz

## Chief of Staff

None.

## Routines

- Retry Rent Ride dashboard task for temo (paused until you turn it on): أعد إرسال مهمة الداشبورد لتيمو (bot id 1f48ef80-40bb-4907-89ac-e3ec8c64cbbd) باستخدام coordinate_bots مع rework=true، بنفس التفاصيل الأصلية:
- Retry Rent Ride dashboard chat task (paused until you turn it on): حسام طلب مني أضغط على تيمو (Coder) مهمة: شات بوكس في داشبورد Rent Ride (http://127.0.0.1:3013/) لما الواتساب يتصل — شات مع إيمان للتعديلات (السلوك/الردود/الصور) + تسجيل شات التعديلات (الترينج) في تاب 
- Keep an eye on my day (paused until you turn it on): Keep an eye on my day for me.

## Completion rule

Nothing here holds chats, memory, keys or passwords. Routines arrive paused, and each app is connected with the person's own account.
