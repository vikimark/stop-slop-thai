# Stop Slop Thai (หยุดเขียนแบบ AI)

Skill สำหรับลบรูปแบบการเขียนแบบ AI ออกจากร้อยแก้วภาษาไทย

A skill for removing AI tells from Thai prose.

## What this is

AI เขียนภาษาไทยมีรูปแบบที่คาดเดาได้ วลีซ้ำ ๆ โครงสร้างสำเร็จรูป จังหวะจำเจ ภาษาทางการเกินบริบท Skill นี้สอน Claude (หรือ LLM อื่น) ให้จับและลบรูปแบบเหล่านั้น

Based on [stop-slop](https://github.com/hardikpandya/stop-slop) by [Hardik Pandya](https://hvpandya.com), reimplemented for the Thai language.

## Skill Structure

```
stop-slop-thai/
├── SKILL.md              # กฎหลัก (Core instructions)
├── references/
│   ├── phrases.md        # วลีที่ต้องลบ (Phrases to remove)
│   ├── structures.md     # โครงสร้างที่ต้องหลีกเลี่ยง (Structural patterns to avoid)
│   └── examples.md       # ตัวอย่างก่อน/หลัง (Before/after transformations)
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Quick start

**Claude Code:** Add this folder as a skill.

**Claude Projects:** Upload `SKILL.md` and reference files to project knowledge.

**Custom instructions:** Copy core rules from `SKILL.md`.

**API calls:** Include `SKILL.md` in your system prompt. Reference files load on demand.

## What it catches

**วลีที่ต้องลบ (Banned phrases)** — วลีเปิดอ้อมค้อม ("ในยุคที่..."), คำเชื่อมซ้ำซาก ("นอกจากนี้"), วลีสรุปสำเร็จรูป ("โดยสรุป"), คำที่ AI ใช้เกินจริง ("ขับเคลื่อน", "ยกระดับ", "ปลดล็อก"), คำขยายเยิ่นเย้อ, วลีเน้นย้ำไม่จำเป็น See `references/phrases.md`.

**โครงสร้างที่ต้องหลีกเลี่ยง (Structural clichés)** — สูตร "ไม่ใช่ X แต่เป็น Y", รายการสามข้อ, ประโยคสั้นเน้นดราม่า, คำถามวาทศิลป์, สิ่งไม่มีชีวิตกระทำ, ผู้บรรยายจากระยะไกล, bullet point แบบ AI, ภาษาทางการเกินบริบท See `references/structures.md`.

**กฎระดับประโยค (Sentence-level rules)** — ไม่เริ่มด้วยคำถามวาทศิลป์แล้วตอบทันที, ไม่ใช้ passive voice โดยไม่จำเป็น, ต้องมีประธานเป็นคน, สลับจังหวะ

## Thai-specific patterns

รูปแบบที่เฉพาะเจาะจงกับภาษาไทยที่ skill นี้จับได้:

- **ภาษาทางการเกินบริบท** — AI ใช้ภาษาเขียนทุกที่ ไม่ปรับตามผู้อ่าน
- **คำแปลตรงจากอังกฤษ** — "ภูมิทัศน์ทางธุรกิจ", "นำทางความท้าทาย", "ปลดล็อกศักยภาพ"
- **ขาดอนุภาคท้ายประโยค** — ไม่มี ครับ/ค่ะ/นะ/เลย ในบริบทที่ควรมี
- **ไวยากรณ์สมบูรณ์แบบเกินไป** — คนจริงเขียนผิดบ้าง AI ไม่ผิดเลย
- **วลี AI ภาษาไทยเฉพาะ** — "มีบทบาทสำคัญ", "เป็นหัวใจสำคัญ", "ส่งผลกระทบอย่างมาก"

## Scoring

Rate 1-10 on each dimension:

| มิติ | คำถาม |
|------|--------|
| ตรงประเด็น (Directness) | พูดตรงหรือวกวน? |
| จังหวะ (Rhythm) | หลากหลายหรือซ้ำจำเจ? |
| ความเชื่อมั่นในผู้อ่าน (Trust) | เคารพผู้อ่านหรืออธิบายเกิน? |
| ความเป็นธรรมชาติ (Authenticity) | ฟังเหมือนคนเขียนหรือ AI? |
| ความกระชับ (Density) | มีอะไรตัดได้อีก? |

Below 35/50: revise.

## Sources

Thai AI writing patterns were researched from:
- [Pantip forums](https://pantip.com) — Thai educators discussing AI detection
- [Content Shifu](https://contentshifu.com) — Thai AI writer testing
- [MarketingOops](https://www.marketingoops.com) — ChatGPT Thai writing analysis
- [1StopAsia](https://www.1stopasia.com) — Thai machine translation challenges
- [GPTZero](https://gptzero.me) — Most common AI vocabulary
- [Originality.ai](https://originality.ai) — Multilingual AI detection
- [EQ-Bench](https://eqbench.com) — Slop score methodology
- Academic papers on AI text characteristics and Thai NLP

## License

MIT. Use freely, share widely.
