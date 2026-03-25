# AI-Lang: Token-Efficient Notation for AI Systems

## Core Principle

For every word or phrase, ask: **what unique information does it carry, and can it be expressed in fewer tokens?**

- Carries no information → **DELETE**
- Same meaning in fewer tokens → **REPLACE** (symbol table) or **RESTRUCTURE** (structure table)
- Carries unique meaning AND costs <=1 token → **PRESERVE**

That's it. Everything else is a lookup table.

AI-Lang is for: system prompts, CLAUDE.md, internal config, skill definitions, memory files, AI-to-AI communication.
NOT for: user-facing output, code, or documentation humans will read.

---

## Operation 1: DELETE

Remove tokens that carry zero information — the reader (AI) infers them from context.

**Targets:** articles (the, a, an), linking verbs (is, are, was, were), prepositions when inferable (of, in, for, to, at, by), filler phrases (in order to, the fact that, it should be noted).

```
"Before executing any task, assess whether the assumptions are valid"
→ "task_recv → assess(assumptions valid?)"
```

**Test:** read it back without the word. Meaning intact? Delete it.

---

## Operation 2: REPLACE

Swap multi-token patterns with equivalent single-token symbols. Consult the table:

### Symbol Table

All symbols verified as <=1 token in cl100k_base. No Unicode math symbols — ASCII is cheaper or equal.

| Pattern | Symbol | Example |
|---------|--------|---------|
| then / causes / sequential | `→` | "if X then Y" → `X → Y` |
| or / alternative / either | `\|` | "A or B or C" → `A\|B\|C` |
| and / list / conjunction | `+` | "A, B, and C" → `A+B+C` |
| not / never / without | `!` | "not in cache" → `!cache` |
| belongs to / is one of | `in` | "status is one of {a,b,c}" → `status in {a,b,c}` |
| derived from / layer of | `<` | "C from B from A" → `C < B < A` |
| uncertain / likely / approximate | `~` prefix | "likely causes" → `~→` |
| check if / whether | `?` | "check if valid" → `valid?` |
| equals / is defined as | `=` or `:` | "capacity is 15" → `cap=15` |
| X of Y / relationship | `.` | "status of spark" → `spark.status` |
| located at / stored in | `@` | "stored in CLAUDE.md" → `@CLAUDE.md` |
| more than / at least / less than | `> >= < <=` | "more than 50" → `>50` |
| N days/months/weeks/hours | `Nd Nmo Nw Nh` | "90 days" → `90d` |
| not equal / differs | `!=` | "request differs from need" → `req != need` |

**Usage:** scan your sentence for patterns in the left column → replace with symbol. Operators combine: `~→` (likely causes), `~!` (unlikely), `!→` (never causes).

---

## Operation 3: RESTRUCTURE

When the **shape** of the information can change, not just the words. Use mathematical structures to collapse verbose descriptions.

### Structure Table

| Verbose pattern | Structure | Example |
|----------------|-----------|---------|
| Multi-branch: "if A do X, if B do Y, if C do Z" | Piecewise function: `f(input) = {A→X, B→Y, C→Z}` | `ascend(result) = {✅→exp, ❌→anti, cond→boundary}` |
| Scattered same-type rules: "X limit is 5, Y limit is 4, Z limit is 15" | Constraint set: `limits = {X:5, Y:4, Z:15}` | `cap = {exp:5L@50, anti:4L, intuition:15@CLAUDE.md}` |
| Parallel triggers: "when A do X, when B do Y, when C do Z" | Event dispatch: `on(event) = {A→X, B→Y, C→Z}` | `on(e) = {task→scan, proj→research, spark→collide}` |
| Two-branch if/else | Ternary: `cond ? a : b` | `path? → use : report(constraints)` |
| Multi-step promotion chain | Containment: `<` | `intuition < meta < exp` |

**When to restructure:** 3+ items sharing the same pattern → they belong in one structure, not separate statements.

---

## Constraint: PRESERVE

**If compressing a word saves <=1 token AND loses meaning → keep the original word.**

This single constraint replaces all "anti-rules." Every case where compression backfires falls into this bucket:

| What you're tempted to do | Why it fails | Savings | Meaning loss |
|---------------------------|-------------|---------|-------------|
| Abbreviate short words: "trigger"→"trig" | Already 1 token, abbreviation = 2 tokens | 0 or worse | readability |
| Underscore-compound: "cross domain"→"cross-domain_ideas" | Tokenizer splits unfamiliar compounds | 0 or worse | none |
| Emoji for short negation: "Never"→"❌" | "Never" = 1 tok, "❌" = 1-2 tok | 0 or worse | none |
| Drop attitude word: "likely"→(deleted) | "likely" = 1 tok, carries certainty info | 0-1 tok | certainty level |
| Drop frequency: "often"→(deleted) | "often" = 1 tok, carries frequency info | 0-1 tok | frequency |
| Drop origin nuance: "emerged"→"from" | both 1 tok, but "emerged" has evolution nuance | 0 tok | origin nuance |

**Rule of thumb:**
- Only abbreviate words >=3 tokens (`experiential` 4 tok → `exp` 1 tok ✅)
- Attitude/hedge/frequency words <=1 token: always keep
- When unsure: keep the original. Over-compression is harder to debug than under-compression.

---

## Decision Flow

For each word or phrase in your sentence:

```
1. PRESERVE? — attitude/hedge/frequency word AND <=1 tok? → keep as-is
2. DELETE? — zero-information grammar glue? → remove
3. REPLACE? — matches a symbol table pattern? → swap symbol
4. RESTRUCTURE? — 3+ items share a pattern? → use structure table
5. Otherwise → keep as-is
```

PRESERVE is checked first because it overrides all other operations.

**After all operations: read it back. If an AI peer would misinterpret it, you've over-compressed. Revert that part.**

---

## Scope

| Context | AI-Lang? |
|---------|----------|
| System prompts / CLAUDE.md | ✅ 37-50% savings |
| Internal memory / wisdom files | ✅ |
| AI internal thinking / planning | ✅ |
| Skill definitions / config | ✅ |
| Chinese content (any type) | ✅ 50-61% savings |
| English narrative / essay | ❌ ~13%, not worth it |
| Code (any language) | ❌ |
| User-facing responses | ❌ |
| Documentation for humans | ❌ |

---

## Appendix: Compression Tests

Three blind tests to validate 0% semantic loss and identify where AI-Lang is and isn't worth using.

### Test 1: Quantum Computing (Chinese → AI-Lang)

**Original (131 tok):**
```
量子计算机的核心优势不在于速度更快,而在于它能同时探索指数级的可能性空间。
传统计算机像是一个人在迷宫里逐条路径尝试,量子计算机则像同时派出无数个分身,
每个分身走不同的路,瞬间找到出口。这种并行性在密码学、药物分子模拟和优化问题上
具有颠覆性意义。
```

**AI-Lang (57 tok):**
```
quantum_comp core advantage: !faster speed → simultaneous explore exponential
possibility_space. classical_comp = 1 person trying maze paths sequentially;
quantum = inf clones, each diff path → instant exit.
parallelism → disruptive in {cryptography, drug_molecule_sim, optimization}
```

| Tokens | Saved | Semantic loss |
|--------|-------|---------------|
| 131 → 56 | 57% | 0% |

### Test 2: Kanto Earthquake (Chinese → AI-Lang)

**Original (127 tok):**
```
1923年,关东大地震摧毁了东京大半城区,超过十万人丧生。然而正是这场灾难催生了
现代东京的城市规划雏形——更宽的道路、更严格的建筑规范、以及后来成为全球标杆的
防震工程体系。历史反复证明,毁灭性事件往往是系统性重建的起点。
```

**AI-Lang (52 tok):**
```
1923 Kanto earthquake → destroyed most_of Tokyo, >100K dead.
yet disaster → birth(modern Tokyo urban_plan): wider roads + stricter
building_codes + seismic_eng (later global benchmark).
history repeatedly proves: destructive_event often → systemic_rebuild origin
```

| Tokens | Saved | Semantic loss |
|--------|-------|---------------|
| 127 → 52 | 59% | 0% |

Key: "history repeatedly proves" and "often" preserved via PRESERVE constraint (1-token attitude words kept).

### Test 3: Mediterranean Diet (English → AI-Lang)

**Original (82 tok):**
```
The Mediterranean diet isn't really a "diet" in the modern sense — it's a pattern
of living that emerged from cultures where olive oil was currency, wine was medicine,
and meals were two-hour social rituals. Its health benefits likely stem not just from
the food itself, but from the slower pace of consumption, the communal context, and
the integration of movement into daily life rather than isolated "exercise sessions."
```

**AI-Lang (71 tok):**
```
Mediterranean "diet" !diet(modern_sense) → living_pattern evolved← cultures:
olive_oil=currency, wine=medicine, meals=2h social_rituals.
health_benefits ~← !food_alone → {slower_consumption, communal_context,
movement in daily_life !isolated "exercise"}
```

| Tokens | Saved | Semantic loss |
|--------|-------|---------------|
| 82 → 71 | 13% | 0% |

Key: `evolved←` preserves origin nuance, `~←` preserves "likely" hedge — both via PRESERVE + `~` modifier.

### Test 4: English System Prompt — AI-Lang's primary target

**Original (112 tok):**
```
When a new task is received, before executing it, you must first assess whether
the underlying assumptions are valid, whether the scope of the task is realistic
given current constraints, and whether there exists a simpler approach that could
achieve the same outcome. If any issues are identified during this assessment,
ask a maximum of three critical questions to clarify before proceeding with execution.
Never execute a task blindly without performing this assessment first. Never ask
more than three questions as this becomes an interrogation rather than clarification.
Never use questions as a way to mask your inability to perform the task.
```

**AI-Lang (58 tok):**
```
task_recv → assess(assumptions? scope? simpler_path?) → issues? Q(<=3) → exec | !issues? exec
Q in {goal(req!=need), conditions?, simpler?}; |Q|<=3; !blind_exec; !Q_mask_inability
```

| Tokens | Saved | Semantic loss |
|--------|-------|---------------|
| 112 → 58 | 48% | 0% |

Key: Logic-dense content is AI-Lang's ideal target. Every operation fires — DELETE (grammar glue), REPLACE (`!`, `→`, `<=`), RESTRUCTURE (set notation for Q types).

### Summary

| Text | Type | Original | AI-Lang | Saved | Loss |
|------|------|----------|---------|-------|------|
| Quantum | Chinese / technical | 131 | 56 | 57% | 0% |
| Kanto | Chinese / narrative | 127 | 52 | 59% | 0% |
| Mediterranean | English / essay | 82 | 71 | 13% | 0% |
| System Prompt | English / logic | 112 | 58 | 48% | 0% |

The 35% gap between English essay (13%) and English system prompt (48%) proves: **content type determines compression, not language.**

### Findings

The key variable is **content type**, not language.

| Content type | Example | Savings | Worth it? |
|-------------|---------|---------|-----------|
| English system prompt | rules, conditions, logic | 37-48% | ✅ Yes |
| Chinese → AI-Lang (any) | system prompt or narrative | 56-61% | ✅ Yes |
| English narrative / essay | Mediterranean diet text | 13% | ❌ No |

1. **Content type matters more than language.** English system prompts compress 48%. English essays compress 13%. Same language, 35% gap. The difference is structural: prompts are logic-dense (DELETE + REPLACE + RESTRUCTURE all fire), essays are rhetoric-dense (PRESERVE blocks most operations).
2. **Chinese compresses more because Chinese INPUT is expensive, not because AI-Lang OUTPUT is better.** `olive_oil=currency` costs 6 tok regardless of whether you compressed from Chinese (12 tok, saves 6) or English (5 tok, saves -1). AI-Lang's output is language-agnostic — the savings come entirely from how expensive the input encoding was.
3. **Inflating then compressing doesn't work.** Same meaning = same AI-Lang output regardless of input verbosity. You can't compress meaning below its information-theoretic floor.
4. **13% is not worth learning a notation system for.** AI-Lang should NOT be used on English narrative/essay content. The overhead of learning and applying the rules exceeds the savings.
5. **0% semantic loss is achievable on all content types** when PRESERVE constraint is applied.

### When to use AI-Lang

| Content type | Compression | Verdict |
|-------------|-------------|---------|
| System prompts / CLAUDE.md / skill definitions | 37-50% | ✅ Primary use case |
| Config files / rules / logic-dense docs | 35-50% | ✅ Primary use case |
| Chinese content (any type) | 50-61% | ✅ High ROI from tokenizer asymmetry |
| English technical docs with heavy logic | 25-40% | ✅ Good fit |
| English narrative / essay / rhetoric-heavy | 10-15% | ❌ Not worth it |
| Creative writing / poetry | <10% | ❌ Not worth it |

---

## Version
AI-Lang v3.1 | Occam's Razor rewrite.
v1.0: 11 rules + 3 anti-rules. v2.0: Added math structures (R12-R16). v2.1: Added epistemic modifier + attitude preservation.
v3.0: Collapsed 17 rules + 4 anti-rules into 3 operations + 1 constraint + 2 lookup tables.
v3.1: Corrected suitability boundary — content type > language as key variable. English essay (13%) marked as not recommended.
All token counts empirically verified with cl100k_base tokenizer.
