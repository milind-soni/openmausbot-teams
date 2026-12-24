---
name: mcr-mockup-work
description: Use when editing or checking the MCR mockup.
---

# MCR mockup work

## Rules

1. ตอนนี้ทำแค่ mockup ไม่ต้องตรวจอะไรเยอะแยะ
2. แก้เฉพาะจุดที่สั่ง แล้วเปิดดูหน้าที่แก้ครั้งเดียว ไม่ส่ง QA แยก ไม่ตรวจวนหลายรอบ
3. ตรวจแค่ 3 อย่าง: (1) จุดที่สั่งแก้ตรงไหม (2) หน้านั้นเปิดได้ ไม่พัง ไม่ล้นจอ (3) ปุ่มหรือเมนูที่เพิ่งแก้กดแล้วไปถูกที่
4. ตรวจเต็ม (QA แยก คีย์บอร์ด ความปลอดภัย ทุกหน้า) เมื่อผู้ใช้สั่ง หรือก่อนส่งงานจริงเท่านั้น
5. อ่านไฟล์เฉพาะช่วงบรรทัดที่เกี่ยว ไม่เปิดทั้งไฟล์ซ้ำ หาตำแหน่งก่อนแล้วแก้หลายจุดในคำสั่งเดียว
6. เพดาน 30 ครั้งเรียกเครื่องมือต่อรอบ ถึงแล้วหยุดสรุปแล้วขึ้นเธรดใหม่ ไม่ลองวนต่อ
7. ตอนสั่งงานบอทอื่น ใส่กติกาข้างบนย่อ ๆ ในคำสั่งเป็นภาษาอังกฤษ

## Review notes

- Build previews from the real storefront mockup in the repo, not placeholder data in an older draft, because placeholder layouts drift from what customers see.
- When the person cannot open the repo file (GitHub shows private repos as code), preview the result in chat with show_html and give the local double-click path.
- When the person supplies their own design file, treat it as the baseline, compare the live storefront against it, and list the gaps in chat before any repo change.
- Take prices and product data from the live storefront, not from sample values in a design file, because sample prices differ from real ones.
- After each mobile/desktop toggle, confirm the preview width actually changes, not only that the button looks pressed; a toggle can show as active while the frame stays the same.
- Login mockup: the person removed the decorative image and the explanatory text block, so keep the login page to the centred login box with no extra imagery or copy.
- If show_html rejects an absolute output folder path, copy the built folder into the task working directory and call show_html with the relative folder path.
- Mockup labels must be fully English with no mixed Thai, the mockup is called MainM from now on, and the article page should use the full width.
- Add new editors beside existing mockup sections, not over them, because an overlay hides sections the person still expects; check that every original section stays visible.
