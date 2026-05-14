# LLM Wiki — คู่มือการทำงานร่วมกับ AI สำหรับนักพัฒนา

> แนวคิดนี้มาจาก Andrej Karpathy (ผู้ก่อตั้ง Eureka Labs และอดีต AI Director ของ Tesla / OpenAI)  
> เขียนสรุปโดย: สนทนากับ Claude (Anthropic) — พฤษภาคม 2026

---

## 1. ปัญหาที่เกิดขึ้นก่อนจะมี LLM Wiki

เวลาคนทั่วไปใช้ AI ช่วย Dev มักเป็นแบบนี้:

```
คุณถามคำถาม → AI ค้นหาและคิดคำตอบใหม่ทุกครั้ง → ได้คำตอบ → จบ
```

ปัญหาคือ **ไม่มีอะไรสะสม** ทุกครั้งที่ถาม AI ต้องเริ่มต้นใหม่จากศูนย์ ไม่รู้ว่าโปรเจคคุณเป็นยังไง เคยตัดสินใจอะไรไปแล้ว เคยเจอ bug อะไร หรือทีมใช้ pattern แบบไหน

ผลลัพธ์ที่ตามมา:
- ถาม AI เรื่องเดิมซ้ำหลายรอบ
- AI แนะนำ pattern ที่ขัดกับสิ่งที่ทีมทำอยู่
- Cursor/Copilot เขียนโค้ดผิดทิศเพราะไม่รู้ context
- ความรู้ของทีมหายไปกับคนที่ลาออก

---

## 2. LLM Wiki คืออะไร?

LLM Wiki คือ **แนวคิดในการสร้าง "ฐานความรู้ที่มีชีวิต"** โดยให้ AI เป็นคนเขียนและดูแลแทนคุณ

แทนที่จะ:
> "ถาม AI → ได้คำตอบ → จบ ไม่มีอะไรเหลือ"

เปลี่ยนเป็น:
> "ถาม AI → AI เขียนความรู้นั้นลง wiki → ครั้งต่อไปอ่านจาก wiki ได้เลย → wiki ยิ่งใช้ยิ่งฉลาดขึ้น"

### เปรียบเทียบให้ชัดขึ้น

| วิธีทั่วไป (RAG) | LLM Wiki |
|---|---|
| ถามทุกครั้ง AI ต้องคิดใหม่ | ความรู้สะสมอยู่ใน wiki ถาวร |
| ไม่มีการ cross-reference | wiki เชื่อมโยงข้อมูลข้ามหัวข้อ |
| ความขัดแย้งไม่ถูก flag | AI จะ flag เมื่อพบข้อมูลใหม่ที่ขัดกับเก่า |
| เริ่มต้นใหม่ทุก session | ทุก session ต่อยอดจากของเดิม |
| คุณต้องเขียน doc เอง | AI เขียนและ maintain ให้ทั้งหมด |

---

## 3. โครงสร้างของ LLM Wiki

Wiki เก็บเป็น **markdown files** ใน repo ปกติ ไม่มี tool พิเศษ ไม่ต้องติดตั้งอะไร

```
your-project/
  src/                    ← โค้ดปกติ
  .wiki/                  ← LLM Wiki อยู่ที่นี่
    architecture.md       ← ภาพรวมระบบ, เหตุผลที่เลือก approach นี้
    decisions/            ← ADR (Architecture Decision Records)
      2026-05-14-api-pattern.md
    modules/              ← แต่ละ module/feature
      booking.md
      auth.md
    runbooks.md           ← วิธีแก้ปัญหาที่เจอบ่อย
    glossary.md           ← คำศัพท์เฉพาะของโปรเจคนี้
    CHANGELOG.md          ← สรุปสิ่งที่เพิ่ม/แก้ไปในแต่ละสัปดาห์
  CLAUDE.md               ← คำสั่งให้ Claude Code รู้ว่าต้องทำอะไร
  .cursorrules            ← คำสั่งเดียวกันสำหรับ Cursor
```

---

## 4. หลักการทำงาน: Claude vs Cursor

นี่คือหัวใจของระบบ — แบ่งหน้าที่ชัดเจน:

```
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│           CLAUDE                │     │           CURSOR                │
│      "นักวิจัย + สถาปนิก"       │     │         "ช่างก่อสร้าง"          │
│                                 │     │                                 │
│  • หาความรู้ใหม่                │     │  • รับ spec จาก wiki            │
│  • Research docs/articles       │     │  • เขียนโค้ดตาม spec           │
│  • ตัดสินใจ approach            │     │  • บันทึกสิ่งที่ทำใน wiki       │
│  • เขียน spec / context         │     │  • อ่าน codebase โดยตรง        │
│  • Synthesize ความรู้ใหม่        │     │  • ไม่ต้องคิด approach เอง     │
│  • เก็บผลลัพธ์เป็น .md          │     │                                 │
└──────────────┬──────────────────┘     └──────────────────────────────┬──┘
               │                                                        │
               │     ส่งต่อ context ที่ชัดเจนผ่าน .wiki/               │
               └────────────────────────────────────────────────────────┘
                                    .wiki/
                             (single source of truth)
```

### ทำไมต้องแบ่งแบบนี้?

**Cursor เก่งด้าน execution** — อ่านไฟล์ใน repo ได้โดยตรง เขียนโค้ดเร็ว แต่ถ้าให้ไป research + implement เองในขั้นตอนเดียว มักจะ:
- เลือก pattern ที่ไม่ตรงกับ codebase ของทีม
- Hallucinate API ที่ไม่มีจริง
- ขัดแย้งกับ decision ที่ทีมเคยตัดสินใจไว้

**Claude เก่งด้าน reasoning** — synthesize ข้อมูลซับซ้อน flag ความขัดแย้ง และเขียน spec ที่ชัดเจนได้ แต่ไม่ได้อ่าน repo โดยตรงใน claude.ai

**การแบ่งงานนี้ทำให้:** แทนที่จะบอก Cursor ว่า _"สร้าง feature X"_ แล้วหวังว่าจะถูก — คุณบอกว่า _"สร้าง feature X **ตาม spec ใน `.wiki/modules/X.md`**"_ โอกาสผิดพลาดน้อยกว่ามาก

---

## 5. ตัวอย่างการทำงานจริง (โปรเจค apptook)

สมมติโปรเจคชื่อ **apptook** — WordPress Extension สำหรับจอง appointment

### Scenario A: เพิ่ม Feature ใหม่

**ขั้นตอนที่ 1 — Research ใน Claude ก่อน:**

คุณถาม Claude ว่า:
```
อยากเพิ่ม shortcode [apptook_booking] ใน WordPress
ให้ user จอง appointment ได้ ควรออกแบบยังไง?
ตอบเป็น spec พร้อม edge cases แล้วสรุปเป็น markdown
```

Claude ตอบกลับมาเป็น spec:
```markdown
# Booking Module Spec

## Shortcode
`[apptook_booking]` — renders booking form

## Flow
User กรอก form → POST ไปที่ admin-ajax.php 
→ Apptook_Booking::handle_submission() → บันทึกลง DB → ส่ง email confirm

## Edge Cases ที่ต้องจัดการ
- Double booking เวลาเดียวกัน → ต้อง lock row ใน DB
- Timezone: เก็บเป็น UTC เสมอ แปลงตอน display
- Multisite WordPress: ใช้ get_main_site_id() กับ nonce

## ยังไม่ได้ทำในรอบนี้
- Email reminder อัตโนมัติ
- Google Calendar sync
```

**ขั้นตอนที่ 2 — บันทึก spec ลง wiki:**

Save ไฟล์นี้เป็น `.wiki/modules/booking.md` แล้ว commit

**ขั้นตอนที่ 3 — ให้ Cursor implement ตาม spec:**

พิมพ์ใน Cursor:
```
อ่าน .wiki/modules/booking.md แล้ว implement ตาม spec นั้น
สร้าง includes/class-apptook-booking.php
```

Cursor เขียนโค้ดตาม spec ที่เตรียมไว้ — ไม่ต้องเดาเอง

---

### Scenario B: เจอ Bug แล้ว Fix

**สถานการณ์:** Booking form ส่งข้อมูลไม่ได้บน WordPress Multisite

**ใน Cursor:** fix โค้ด แล้วพิมพ์:
```
bug นี้ fix แล้ว append วิธีแก้ไปใน .wiki/runbooks.md ด้วย
```

Cursor เพิ่มใน `runbooks.md`:
```markdown
## [2026-05-14] Booking shortcode ไม่ทำงานบน Multisite

**อาการ:** form submit แล้วได้ -1 response
**สาเหตุ:** wp_create_nonce() ใช้ blog ID ผิดใน multisite context
**วิธีแก้:** เพิ่ม switch_to_blog(get_main_site_id()) ก่อน verify nonce
**ไฟล์ที่แก้:** includes/class-apptook-booking.php บรรทัด 142
```

ครั้งหน้าทีมเจอ bug เดิม — ค้นหาใน runbooks ได้ทันที ไม่ต้อง debug ซ้ำ

---

### Scenario C: อ่านบทความใหม่แล้ว Integrate เข้า Wiki

**สถานการณ์:** คุณอ่านเจอว่า WordPress REST API ดีกว่า admin-ajax.php

**ใน Claude.ai:**
```
นี่คือ .wiki/architecture.md ที่มีอยู่ตอนนี้:
[paste เนื้อหา]

และนี่คือบทความที่อ่านมา:
[paste บทความ]

integrate ความรู้นี้เข้า wiki — 
flag ถ้ามีอะไรขัดแย้งกับ architecture ปัจจุบัน
```

Claude ตอบกลับ:
```markdown
## สิ่งที่ควร update ใน architecture.md

เพิ่ม section: REST API Endpoints
แนะนำใช้ register_rest_route() แทน admin-ajax.php เพราะ...

---
⚠️ CONFLICT พบกับสิ่งที่ทำอยู่:
booking module ตอนนี้ใช้ admin-ajax.php ซึ่งขัดกับ pattern นี้
→ ทีมควรตัดสินใจว่าจะ migrate หรือคงไว้ เก็บ decision ใน .wiki/decisions/
```

Copy ผลลัพธ์ → วางใน wiki → Commit → ทีมเห็นทั้งหมด

---

## 6. การตั้งค่าครั้งแรก (ทำครั้งเดียว)

### CLAUDE.md / .cursorrules

ไฟล์นี้บอก AI ว่าต้องทำอะไรในทุก session:

```markdown
# Project: apptook

## Wiki Maintenance Rules
เมื่อแก้ logic สำคัญ → update .wiki/modules/<ชื่อ module>.md
เมื่อตัดสินใจเรื่อง architecture → สร้าง .wiki/decisions/YYYY-MM-DD-<topic>.md
เมื่อแก้ bug ยากๆ → append วิธีแก้ไปใน .wiki/runbooks.md
เมื่อมี PR ถูก merge → ตรวจว่า wiki page ไหนต้อง update บ้าง

## Tech Stack
- WordPress 6.x Extension (PHP 8.x)
- เก็บ DB ด้วย Custom Post Types
- ไม่ใช้ framework ภายนอก

## Conventions
- function prefix: apptook_
- class prefix: Apptook_
- เก็บ settings ด้วย get_option('apptook_settings')
```

### เริ่ม Wiki ครั้งแรก

ใน Claude Code หรือ Cursor พิมพ์:
```
อ่าน codebase ทั้งหมดแล้วสร้าง wiki เริ่มต้นใน .wiki/
ครอบคลุม: architecture ภาพรวม, modules หลัก, patterns ที่ใช้
```

AI จะ generate wiki จาก codebase ที่มีอยู่ทั้งหมด

---

## 7. Flow ทั้งหมดในภาพเดียว

```
┌──────────────────────────────────────────────────────────┐
│                    Daily Dev Workflow                     │
└──────────────────────────────────────────────────────────┘

  อ่านบทความใหม่       เขียน/แก้โค้ด        ทีมอ่านเอกสาร
       │                    │                     │
  Claude.ai             Cursor /              Obsidian
  (Research)           Claude Code            (Viewer)
       │                    │                     │
       └────────────────────┴─────────────────────┘
                            │
                       .wiki/ ใน repo
                  (Markdown files, Git-versioned)
                            │
                 ┌──────────┴──────────┐
            ทุกคนใน team            AI ทุกตัว
             อ่านได้                 อ่านได้
```

---

## 8. สิ่งที่ต้องระวัง

### Wiki Drift
ถ้า commit โค้ดโดยไม่ update wiki ทีมจะเลิกเชื่อถือ wiki

**วิธีแก้:** ใส่ใน PR checklist:
```
- [ ] โค้ดผ่าน review
- [ ] wiki อัพเดทแล้ว (ถ้ามี logic สำคัญเปลี่ยน)
```

### Over-documenting
ไม่ต้องทำทุกอย่างพร้อมกัน

**แนะนำ:** เริ่มจาก 2 ไฟล์ก่อน:
1. `architecture.md` — ภาพรวมระบบ
2. `runbooks.md` — วิธีแก้ปัญหาที่เจอ

แล้วขยายเมื่อรู้สึกว่าต้องการ

### Context Window
Claude.ai ไม่ได้อ่าน repo โดยตรง ต้อง paste เนื้อหา wiki เข้ามาเอง

**วิธีแก้:** ถ้าต้องการให้ AI เข้าถึง repo โดยตรง ใช้ Claude Code แทน claude.ai

---

## 9. เปรียบเทียบ Tools

| Tool | หน้าที่หลัก | เข้าถึง repo? | เหมาะกับ |
|---|---|---|---|
| **Claude.ai** | Research, Synthesize, เขียน spec | ❌ (paste เอง) | หาความรู้ใหม่, integrate บทความ |
| **Cursor** | เขียนโค้ด, แก้โค้ด | ✅ โดยตรง | Daily coding + update wiki |
| **Claude Code** | เขียนโค้ด + reasoning สูง | ✅ โดยตรง | LLM Wiki pattern เต็มรูปแบบ |
| **Obsidian** | อ่าน wiki ในแบบ visual | ✅ (vault ที่ .wiki/) | ทีมอ่าน, onboarding คนใหม่ |

---

## 10. สรุปในหนึ่งประโยค

> **Claude คือนักวิจัยที่เตรียม context ไว้ให้ — Cursor คือช่างที่รับ context นั้นไปสร้างของจริง — wiki คือสิ่งที่เชื่อมทั้งสองเข้าหากัน**

ยิ่งใช้นาน wiki ยิ่งฉลาดขึ้น ทีมยิ่งทำงานเร็วขึ้น เพราะความรู้สะสมแทนที่จะต้องเริ่มใหม่ทุกครั้ง

---

*อ้างอิง: [LLM Wiki by Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | [Eureka Labs](https://eurekalabs.ai/) | [MiroFish Example](https://github.com/666ghj/MiroFish)*
