# WIS_SYS — A Wisdom Distillation System for AI Coding Agents

**Make your AI agent accumulate wisdom like a human engineer — learn from mistakes, collect innovation patterns, and build intuition over time.**

One file. Drop it in. Zero configuration.

## The Problem

AI coding agents (Claude Code, Cursor, Copilot) start every session as a blank slate. They don't remember what worked, what failed, or what patterns you've discovered. You solve the same problem twice. You repeat the same mistakes. Your agent never gets smarter.

## The Solution

`CLAUDE.md` — an 87-line file that gives your AI agent:

- **A thinking protocol** (Occam's Razor as an operating system — deep thinking, not lazy shortcuts)
- **A wisdom accumulation system** (5 files that grow smarter with every project)
- **An intuition layer** (one-line heuristics that fire instantly, no file lookup needed)
- **A built-in token-efficient notation** (AI-Lang — the agent reads/writes/thinks in compressed form, saving 37-50% tokens per session)

## Quick Start

```bash
# 1. Copy CLAUDE.md to your project root
cp CLAUDE.md /your/project/

# 2. Create the wisdom directory
mkdir -p wisdom
touch wisdom/exp.md wisdom/anti.md wisdom/sparks.md wisdom/meta.md wisdom/collisions.md

# 3. That's it. Start working.
```

Your AI agent reads `CLAUDE.md` on startup and follows the protocols automatically. No training. No extra prompts. No README for the AI to read.

## What's Inside CLAUDE.md

### AI-Lang (self-contained, 7 lines)

A token-efficient notation that your AI uses internally. Not for humans to read — for AI to think, write files, and store knowledge in compressed form.

```
DELETE: remove grammar glue (the, a, is, are, of...) when meaning survives
REPLACE: → | + ! ? = : . @ > < (each replaces a verbose pattern)
RESTRUCTURE: f(x)={} for branches, cap={} for rules, on(e)={} for triggers
PRESERVE: never drop attitude/hedge words (likely, often, yet) — they cost 1 token but carry meaning
```

**Why this matters:** A 200-line config file becomes 80 lines. Every session that loads it saves ~50% tokens. Your agent thinks faster and has more context window for actual work.

**You don't need to learn AI-Lang.** Your AI reads it, writes it, and thinks in it. You interact in natural language as always.

### Occam Thinking Protocol

Not "keep it short" — a genuine thinking methodology:

- **Diagnose:** Start from simplest hypothesis. Explains everything? Done. If not, add minimum complexity.
- **Design:** Can 1 layer solve it? Prove why not before adding another.
- **Explain:** Find the ONE core insight. 5 shallow bullet points < 1 deep explanation.
- **Quality gate:** Long response → deep or noisy? Framework without substance = failed thinking.
- **Anti-lazy safeguard:** Occam ≠ skip depth. If 2000 words of depth is needed, write 2000 words.

### Impossibility Loop

When the AI concludes something is "impossible," it's forced into a 3-round divergent thinking loop:

1. Is this constraint real, or is my assumption wrong?
2. Direct path blocked — indirect path? External tool? Decompose?
3. Has anyone else solved this? How?

Only after 3 rounds can it report constraints. It can never say "impossible."

### Progressive Disclosure

Before blindly executing your request, the AI assesses:

1. Is your stated request actually your real need?
2. Do current conditions support this approach?
3. Is there a simpler path?

If issues found → max 3 clarifying questions, then execute.

## The Wisdom System

Five files in `wisdom/` that grow with every project:

| File | What it stores | Trigger |
|------|---------------|---------|
| `exp.md` | Battle-tested lessons — what went wrong, how it was fixed, reusable rule | Project done, bug solved, or `/lesson` |
| `anti.md` | Rejected tools/paths — why, and when to reconsider | Tool evaluated and rejected, or `/rejected` |
| `sparks.md` | Innovation patterns from GitHub/papers — with cross-domain transfer ideas | `/spark {topic}`, pre-project research |
| `meta.md` | Higher-order rules distilled from 3+ experiences sharing a pattern | Auto when exp.md > 20 entries, or `/meta` |
| `collisions.md` | Ideas born from combining two unrelated sparks | Auto when collision notes > 10 |

### Knowledge Lifecycle

Every piece of knowledge has a life:

```
Spark [unverified] → you use it in a project → outcome?
  ├── Worked     → marked ✅, lesson extracted to exp.md
  ├── Failed     → marked ❌, reason recorded in anti.md
  └── Partially  → marked [conditional], boundary conditions noted

Experience entries → 3+ share a pattern → distilled into meta-rule
Meta-rule → validated 5+ times, compressed to 1 line → promoted to Intuition Layer
```

The Intuition Layer lives in `CLAUDE.md` itself (not in wisdom/). It loads every session at zero cost. Max 15 one-line heuristics — the most valuable real estate in the system.

### Anti-Monopoly: Exploration vs Exploitation

A common trap: verified sparks get used → unverified sparks never get a chance → they get archived → your knowledge narrows.

WIS_SYS prevents this: **every time the AI recommends a verified approach, it must also surface 1 relevant unverified spark as an option.** You decide whether to try it. But it always gets seen.

## Commands

| Command | Action |
|---------|--------|
| `/lesson` | Extract a lesson from what just happened → writes to `exp.md` |
| `/rejected` | Record why a tool/approach was rejected → writes to `anti.md` |
| `/spark {topic}` | Search for innovation patterns on the topic → writes to `sparks.md` |
| `/meta` | Scan experiences for shared patterns → distills into `meta.md` |

## Token Savings (Empirically Verified)

All measurements taken with cl100k_base tokenizer:

| Content type | Without AI-Lang | With AI-Lang | Saved |
|-------------|----------------|-------------|-------|
| System prompt (English) | 112 tok | 58 tok | **48%** |
| Config / rules | 359 tok | 226 tok | **37%** |
| Technical notes (Chinese) | 131 tok | 56 tok | **57%** |

AI-Lang operates **only on internal files and thinking**. Your conversations remain in natural language. You never see or need to understand AI-Lang.

## API Cost Savings

Token savings translate directly to money. Here's what AI-Lang saves across different usage tiers.

**Assumptions:** 42% average compression on compressible tokens (system prompts, config, internal reasoning). User messages and few-shot examples are NOT compressed. All numbers are monthly.

### Input Token Savings (system prompts + context)

Most production AI products send a 2000-5000 token system prompt identically on every API call. Compress it once, save on every call.

| Usage tier | Calls/day | Claude Sonnet 4 | Claude Opus 4 | GPT-4o |
|-----------|-----------|-----------------|---------------|--------|
| Light | 100 | $5/mo | $25/mo | $4/mo |
| SaaS product | 5,000 | $528/mo | $2,642/mo | $422/mo |
| AI-native product | 50,000 | **$8,492/mo** | **$42,458/mo** | **$6,795/mo** |
| Enterprise | 500,000 | **$127,800/mo** | **$639,000/mo** | **$102,750/mo** |

### The Hidden Multiplier: Output Token Compression

Output tokens cost 3-5x more than input tokens. If your AI uses extended thinking or chain-of-thought, AI-Lang compresses that internal reasoning — and that's where the real savings are.

```
Opus 4 extended thinking example:
  Without AI-Lang: 5000 tok reasoning × $75/M = $0.375 per call
  With AI-Lang:    3000 tok reasoning × $75/M = $0.225 per call
  
  At 10,000 calls/day: $45,000/month saved — on thinking alone
```

### When Is It Worth It?

| Your situation | Worth adopting AI-Lang? |
|---------------|----------------------|
| Hobby / low volume (<100 calls/day) | ❌ Savings too small to matter |
| SaaS with AI features (1K-10K/day) | ✅ $500-5,000/mo savings, pays for itself |
| AI-native product (10K-100K/day) | ✅ $5,000-50,000/mo — significant budget impact |
| Enterprise / multi-agent (100K+/day) | ✅ $50,000-600,000/mo — operational necessity |
| Using Opus / reasoning models | ✅ Output token compression is the biggest win |

**The break-even point:** If your monthly API bill exceeds ~$1,000, AI-Lang pays for itself in the first hour of setup.

## FAQ

**Does my AI need to read any documentation to use this?**
No. `CLAUDE.md` is fully self-contained. The AI-Lang spec is embedded in 7 lines. Drop the file in and go.

**Will this work with agents other than Claude Code?**
Any AI agent that reads a project-root config file on startup (Cursor rules, Copilot instructions, etc.) can use this. Adapt the filename to your agent's convention.

**Do I need to learn AI-Lang?**
No. AI-Lang is between your AI and its own files. You interact normally. The wisdom files will be in AI-Lang, but you can always ask your AI to explain any entry in plain language.

**What if my AI writes bad AI-Lang?**
The last rule in the spec is `unsure → keep`. This means when in doubt, the AI keeps the original wording rather than risk losing meaning. It degrades gracefully — worst case, it writes slightly verbose AI-Lang, never corrupted meaning.

**Can I start with an empty wisdom directory?**
Yes. That's the intended starting point. Wisdom accumulates through real work. The system is designed to grow from zero.

## Project Structure

```
your-project/
├── CLAUDE.md              # Drop this in. Self-contained. 87 lines.
└── wisdom/
    ├── exp.md             # Grows with experience
    ├── anti.md            # Grows with rejected paths
    ├── sparks.md          # Grows with research
    ├── meta.md            # Grows with pattern recognition
    └── collisions.md      # Grows with creative combinations
```

## Full AI-Lang Specification

See [AI-Lang-README.md](docs/AI-Lang-README.md) for the complete specification with:
- All grammar rules with empirically verified token counts
- Anti-rules (compressions that actually waste tokens)
- 4 compression test cases with 0% semantic loss
- Mathematical thinking patterns for structural compression

**This is a human reference document.** Your AI does not need to read it.

## License

MIT
