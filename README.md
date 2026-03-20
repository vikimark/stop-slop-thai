# Stop Slop Thai (หยุดเขียนแบบ AI)

ลบกลิ่นอาย AI ออกจากงานเขียนภาษาไทย ให้กลับมาเป็นภาษามนุษย์ที่อ่านง่ายและเป็นธรรมชาติ

A skill for stripping away AI tells and restoring natural Thai prose.

## คืออะไร

AI มักเขียนภาษาไทยด้วยรูปแบบที่ซ้ำซาก ทั้งวลีติดปาก โครงสร้างประโยคแบบสูตรสำเร็จ และระดับภาษาที่ทางการเกินจริง Skill นี้ช่วยให้ Claude (หรือ LLM อื่น) ตรวจพบและกำจัดรูปแบบเหล่านั้นทิ้งไป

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

## สิ่งที่ Skill นี้ตรวจจับ

เราเน้นกำจัดรูปแบบที่ทำให้งานเขียนดูเป็นหุ่นยนต์:

- **กำจัดวลีอ้อมค้อมและคำเชื่อมซ้ำซาก** เช่น "ในยุคที่...", "นอกจากนี้", "โดยสรุป" รวมถึงคำที่ AI ใช้จนเละอย่าง "ขับเคลื่อน" หรือ "ยกระดับ" รายละเอียดอยู่ใน `references/phrases.md`
- **เลี่ยงโครงสร้างประโยคสำเร็จรูป** ไม่ว่าจะเป็นสูตร "ไม่ใช่ X แต่เป็น Y", การลิสต์สามข้อจำเจ, หรือการปล่อยให้สิ่งไม่มีชีวิตทำกริยาเหมือนคน (False Agency) ดูเพิ่มเติมที่ `references/structures.md`
- **ปรับจังหวะและประธานของประโยค** โดยกำหนดให้มีประธานที่เป็นคนชัดเจน สลับความยาวประโยค และเลี่ยงการใช้ Passive voice โดยไม่จำเป็น

## รูปแบบเฉพาะในภาษาไทย

Skill นี้ปรับแต่งมาเพื่อดักจับพฤติกรรมของ AI เมื่อต้องเขียนภาษาไทย:

- **ภาษาทางการเกินเบอร์**: AI มักใช้ภาษาเขียนแบบเดียวทุกสถานการณ์ ไม่ว่าผู้อ่านจะเป็นใคร
- **คำแปลตรงตัวจากอังกฤษ**: วลีอย่าง "ภูมิทัศน์ทางธุรกิจ" หรือ "ปลดล็อกศักยภาพ" ที่คนไทยแทบไม่พูดกัน
- **ไร้หางเสียง**: ขาดอนุภาค ครับ/ค่ะ/นะ/เลย ในบทสนทนาที่ควรมีเพื่อความเป็นธรรมชาติ
- **ไวยากรณ์เป๊ะเกินคน**: คนจริงอาจมีพิมพ์ผิดหรือใช้ภาษาปากบ้าง แต่ AI มักจะเขียนสมบูรณ์แบบจนน่าสงสัย
- **วลี AI ยอดฮิต**: เช่น "มีบทบาทสำคัญ", "เป็นหัวใจสำคัญ", "ส่งผลกระทบอย่างมาก"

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
