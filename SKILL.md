# Skill: IELTS Reading-to-Speaking Translation Test Generator

## Purpose

Convert IELTS reading materials into **Chinese-to-English translation tests** that train students to transfer reading input into speaking output. This is NOT a vocabulary list — it's a targeted oral production exercise.

Use this skill when the user uploads reading materials (DOCX/PDF) and wants a classroom-ready translation test that bridges **reading input → speaking output**.

---

## When to Use

- "根据阅读材料生成汉译英表达测试"
- "把这个单元的阅读转成翻译练习"
- "提取 speaking-transfer 表达做成测试"
- User uploads DOCX/PDF + asks for "翻译测试" or "translation test"

---

## Non-Negotiable Workflow

1. **Read the uploaded document completely.**
2. **Identify the scope** — user may specify a unit/article; if not, process the entire document.
3. **Extract transferable expressions** — prioritize highlighted/speaking-transfer sections, then scan passage body.
4. **Filter rigorously** — each expression must meet ≥2 of the 6 selection criteria.
5. **Sort into three parts** (A: Chunks, B: Phrases, C: Sentences).
6. **Write natural Chinese prompts** — not machine translation, but what a student would actually want to say.
7. **Generate student version** (Chinese prompts only) + **teacher version** (prompts + answers).
8. **Export DOCX + PDF + ZIP.**
9. **Deliver** — brief summary only, don't paste all questions in chat.

---

## Stage 1: Read and Scope

### Parse the input document
- If DOCX: extract all text including highlighted/speaking-transfer sections
- If PDF: extract text (note: formatting may be lost)
- Identify passage titles, unit numbers, band levels

### Determine scope
- "U04 阅读" → only Unit 4 reading passages
- "只处理 P3" → only Passage 3
- No scope specified → entire document
- Always confirm scope before extracting

---

## Stage 2: Expression Extraction & Filtering

### Priority sources (in order)
1. **Speaking-Transfer / Oral-Transfer sections** — explicitly marked in teacher version
2. **Highlighted/bold/colored expressions** in passage text
3. **Passage body** — expressions with high speaking transfer value even if not marked

### Six selection criteria — each expression must meet ≥2

| # | Criterion | What to look for |
|---|-----------|-----------------|
| 1 | **口语可迁移** | Can be used in IELTS Speaking Part 1/2/3 topics (people, experience, relationships, choices, growth, advice, communication, values) |
| 2 | **中文高频** | Chinese students likely want to express this meaning |
| 3 | **英文不直观** | Students know the Chinese idea but wouldn't naturally produce this English |
| 4 | **结构有价值** | The expression has a reusable, generalizable sentence pattern |
| 5 | **原文重要** | The expression carries opinion, reflection, or emotional weight in the passage |
| 6 | **难度合适** | Not too simple (e.g., basic vocabulary), not too literary/academic for speaking |

### What to REJECT
- Passage-specific details that don't generalize
- Isolated common nouns or adjectives without speaking value
- Overly literary/abstract expressions unsuitable for spoken English
- Expressions the student can already produce naturally
- Anything longer than ~25 words (too long for translation recall)

### Extraction volume
- Single passage/unit: 60–100 questions
- Full document (4–5 passages): 80–100 questions
- **Never exceed 100 questions.** Quality over quantity.

---

## Stage 3: Sort into Three Parts

### Part A: Everyday Chunks (30–40 questions)
Short, high-frequency, colloquial expressions that students often get stuck on.

**Examples:**
- 在错误的时间 → at the wrong time
- 保持沉默 → stay silent
- 伤害感情 → hurt someone's feelings
- 认真看待 → take something seriously
- 产生不好的影响 → have a negative effect

**Content types:** noun phrases, verb phrases, adjective phrases, adverb phrases, common collocations.

### Part B: Useful Phrase Patterns (30–40 questions)
Semi-extended expressions and structural frames that plug into speaking answers.

**Examples:**
- 把压力重新分配出去 → redistribute the pressure
- 不是为了让别人羞愧，而是真心希望… → not to shame someone, but genuinely wanting them to…
- 在错误的时机说出的真话 → a truth spoken at the wrong time
- 不再讨论一个人的性格，而是在讨论后果 → no longer discussing character, but consequences

**Content types:** verb+object structures, "not A but B", "the way + clause", cause-effect, comparison, concession patterns.

### Part C: Sentence Patterns (20–30 questions)
Complete or near-complete sentences suitable for Part 2/3 high-quality output.

**Examples:**
- 真正有用的建议应该适合这个人，而不是听起来漂亮。→ Good advice should fit the person, not sound pretty.
- 道歉无法抹去伤害，但可以重新开启合作。→ An apology does not erase the damage, but it can reopen cooperation.
- 在这种时候，鼓励很容易变成披着善意外衣的压力。→ Encouragement in such moments can easily become pressure dressed as kindness.

**Content types:** opinion statements, reflections, contrasts, judgments, universal claims.

---

## Stage 4: Write Chinese Prompts

### Rules for natural prompts
- Write as if a student is trying to express this idea in speaking — not literal translation
- Slightly more explicit if the English keyword is hard to infer from Chinese alone
- Don't over-explain or expose the answer
- Don't use translation-ese (翻译腔)

### Good vs bad prompts
| ❌ Bad (translation-ese) | ✅ Good (natural) |
|---|---|
| 建议不应该听起来美丽而应该适合人 | 真正有用的建议应该适合这个人，而不是听起来漂亮 |
| 标签结束对话因为它们使人们保卫身份 | 贴标签会终止对话，因为它逼人去捍卫身份，而不是审视行为 |

---

## Stage 5: Answer Requirements

### Source constraint — NON-NEGOTIABLE
- **All English answers MUST come from the uploaded document verbatim.**
- Never create, paraphrase, or "improve" English expressions.
- Never supplement from general knowledge.
- You MAY trim unnecessary context from longer sentences while preserving the core expression.

### Acceptable variants
If the document has a minor variant that is equally valid, note it:
```
Answer: redistribute the pressure
Acceptable: redistribute pressure
```

### Dual output
1. **Student version** — Chinese prompts only, blank answer column
2. **Teacher version** — Chinese prompts + English answers

---

## Stage 6: File Generation

### Output files
| File | Content |
|------|---------|
| `[Theme]_Translation_Test_学生版.docx` | Part A/B/C with Chinese prompts + blank translation column |
| `[Theme]_Translation_Test_教师版.docx` | Part A/B/C with Chinese prompts + Answer column |
| `[Theme]_Translation_Test_学生版.pdf` | Same as student DOCX |
| `[Theme]_Translation_Test_教师版.pdf` | Same as teacher DOCX |
| `[Theme]_Translation_Test.zip` | All 4 files |

### Document structure
```
Title: [Unit/Theme] 汉译英口语表达测试
Subtitle: Based on [source document / unit range]

=== STUDENT VERSION ===
Instructions:
将以下中文提示翻译成英文。所有目标表达均来自阅读材料原文。

Part A. Everyday Chunks / 日常词块
| No. | 中文提示 | Your Translation |
|-----|---------|-----------------|

Part B. Useful Phrase Patterns / 短语搭配
| No. | 中文提示 | Your Translation |
|-----|---------|-----------------|

Part C. Sentence Patterns / 句子表达
| No. | 中文提示 | Your Translation |
|-----|---------|-----------------|

=== TEACHER VERSION ===
Instructions:
Suggested answers are based on the original wording in the reading material.

Part A. Everyday Chunks / 日常词块
| No. | 中文提示 | Answer |
|-----|---------|--------|

Part B. Useful Phrase Patterns / 短语搭配
| No. | 中文提示 | Answer |
|-----|---------|--------|

Part C. Sentence Patterns / 句子表达
| No. | 中文提示 | Answer |
|-----|---------|--------|
```

### Formatting
- Calibri 11pt, 1.5 line spacing
- Tables with borders, column widths: No. (8%), 中文提示 (50%), Your Translation/Answer (42%)
- Teacher version: Answers in **bold**
- Student version: Translation column left blank (with placeholder underscores)
- A4 portrait
- Part headings in 14pt bold
- Each part starts on a new page

---

## Stage 7: Delivery

After generation, reply briefly with:
- Scope processed (e.g., "U04 全部 5 篇")
- Total question count and distribution (A/B/C)
- Multiple-choice/QR code consideration
- Download links

**Do NOT paste all questions in chat unless explicitly asked.**

---

## Quality Checklist

Before final delivery, verify:
- [ ] All English answers appear verbatim in source document
- [ ] Each expression meets ≥2 selection criteria
- [ ] Total ≤ 100 questions
- [ ] Chinese prompts are natural, not translation-ese
- [ ] Part distribution roughly follows A:30–40, B:30–40, C:20–30
- [ ] DOCX tables render correctly
- [ ] Student version contains NO English answers
- [ ] Teacher version answers are bold/clearly marked
- [ ] ZIP contains all 4 files

---

## Integration

This skill is part of the IELTS materials toolkit:

- **`skill-gen-reading-listening`** — Generates reading/listening passages and questions
- **`skill-review-materials`** — 3-editor panel quality audit
- **`reading-practice-html-skill`** — Interactive HTML practice pages
- **This skill** — Extracts speaking-transfer expressions as translation tests

After generating reading materials with `skill-gen-reading-listening`, use this skill to create companion translation tests for the same unit.
