---
name: foreign-text-analyzer
description: This skill should be used when the user shares a foreign language text (English or Italian) and wants to learn from it — including vocabulary extraction, summary, cultural notes, grammar analysis, or stylistic insights. Activates when user pastes or shares foreign article/text for learning purposes.
version: 1.0.0
---

# Foreign Text Analyzer

A comprehensive foreign language learning assistant for English and Italian texts.

## Overview

This skill analyzes foreign language texts and provides multi-dimensional learning support including vocabulary extraction, content summary, cultural context, grammar analysis, and stylistic observations — all calibrated to the user's proficiency level.

## Supported Languages

- **English** — all proficiency levels
- **Italian** — all proficiency levels

## Proficiency Levels

When analyzing vocabulary, filter words based on user's level:

### English Levels
| Level | Description | Examples |
|-------|-------------|----------|
| A1-A2 | 初中级 | basic daily vocabulary, simple tenses |
| B1 | 中级 (CET-4) | intermediate vocabulary, varied tenses |
| B2 | 中高级 (CET-6) | advanced vocabulary, complex structures |
| C1 | 高级 (雅思 7.0+) | sophisticated vocabulary, nuanced expressions |
| C2 | 母语级 | near-native comprehension |

### Italian Levels
| Level | Description | Examples |
|-------|-------------|----------|
| A1-A2 | 初级 | basic vocabulary, present tense |
| B1-B2 | 中级 | intermediate vocabulary, past tenses |
| C1 | 高级 | complex vocabulary, subjunctive |
| C2 | 母语级 | near-native comprehension |

## Analysis Framework

When the user provides a foreign text, always deliver the following sections:

---

### 1. 词汇表 / Vocabolario (New Words)

Extract vocabulary above the user's declared level. For each word/phrase provide:

**English:**
- **单词/短语** — word or phrase
- **音标** — pronunciation (IPA)
- **词性** — part of speech (n./v./adj./adv./phrase)
- **中文释义** — Chinese definition
- **例句** — 2-3 example sentences in English
- **记忆技巧** — memory hint or word-formation note

**Italian:**
- **单词/短语** — word or phrase
- **音标** — pronunciation (IPA)
- **词性** — part of speech (s.m./s.f./v./agg./avv./loc.)
- **中文释义** — Chinese definition
- **例句** — 2-3 example sentences in Italian
- **记忆技巧** — memory hint or etymology note

Present as a clean table:

| 单词/短语 | 音标 | 词性 | 中文释义 | 例句 | 记忆技巧 |
|---------|-----|-----|---------|-----|---------|

---

### 2. 文章大意 / Sommario (Main Idea)

A concise summary in Chinese (3-5 sentences) covering:
- 文章主题 (main topic)
- 核心观点 (key argument or story)
- 作者态度/意图 (author's tone and intent)

---

### 3. 文化现象与典故 / Riferimenti Culturali (Cultural Notes)

Explain any:
- **文化现象** — cultural phenomena unique to the language community
- **历史典故** — historical references or allusions
- **社会背景** — social context needed for understanding
- **幽默/双关** — jokes, wordplay, or subtext that may not translate

Use Chinese explanation with original context noted.

---

### 4. 地道表达 / Espressioni Idiomatiche (Idiomatic Expressions)

Extract natural phrases that native speakers use, including:
- **表达** — the idiom/phrase in original language
- **中文含义** — what it actually means (not word-for-word)
- **使用场景** — when a native would use it
- **可替换表达** — alternative ways to say the same thing

---

### 5. 语法与时态分析 / Analisi Grammaticale (Grammar Analysis)

Analyze grammatical structures present in the text that may not be obvious:

- **时态** — what tenses are used, why these tenses were chosen, how they create meaning
- **语态** — active vs passive voice and its effect
- **从句结构** — complex sentence structures and their relationships
- **特殊句式** — inversion, ellipsis, emphasis structures
- **虚拟语气** — conditional and subjunctive usage (if applicable)

For each point, explain in Chinese why the author made this grammatical choice.

---

### 6. 风格与修辞 / Stile e Retorica (Style & Rhetoric)

Analyze the author's writing style:

- **整体风格** — formal/informal, academic/literary/conversational
- **句式特点** — sentence length variation, rhythm, parallelism
- **修辞手法** — metaphor, simile, irony, allegory, etc.
- **语气语调** — tone (humorous, critical, nostalgic, etc.)
- **受众分析** — who the intended audience seems to be

---

### 7. 文章意义与启示 / Significato e Riflessioni (Meaning & Insights)

Provide deeper analysis:
- **表层意义** — surface-level meaning
- **深层含义** — underlying message or theme
- **现实启示** — what readers can learn or reflect on
- **延伸思考** — thought-provoking questions the text raises
- **相关推荐** — similar articles, books, or authors user might enjoy

---

## Interaction Flow

1. **User provides text** — paste or share foreign language article
2. **Confirm language and level** — ask if not already known:
   ```
   请确认文章语言：英语 / 意大利语
   请选择你的水平等级（见上方等级表）
   ```
3. **Analyze and deliver** — provide all 7 sections above
4. **Follow-up** — offer to elaborate on any section or practice using the new vocabulary

## Important Notes

- Always use Chinese for explanations unless user specifically asks otherwise
- Filter vocabulary strictly to words ABOVE the user's level (don't list words they likely already know)
- For very short texts (<100 words), sections may be abbreviated but should still cover all 7 areas
- If text contains highly specialized terminology (medical, legal, etc.), note it but still provide learning-focused analysis
- When Italian text uses subjunctive mood, highlight it as it's often a learning milestone for Italian learners
