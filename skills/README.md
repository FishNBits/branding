# FNB Agent Skills

> **Fish N Bits — Navigators of Invisible Worlds**
> Prompt-ready skills for working with the FNB brand in AI workflows.

These skills are structured as agent instructions. Load them into Claude, ChatGPT, or any instruction-following model to activate FNB brand expertise.

---

## Available Skills

| Skill | File | Description |
|-------|------|-------------|
| [Brand Voice](./brand-voice.md) | `brand-voice.md` | Write and evaluate content in the FNB voice |
| [Brand Design](./brand-design.md) | `brand-design.md` | Make design decisions aligned with the FNB system |
| [Brand Check](./brand-check.md) | `brand-check.md` | Audit content and designs against FNB brand standards |

---

## How to Use

### Option 1: Copy the Raw Content
Click any skill file, copy the full markdown content, and paste it as the system prompt or context for your AI session.

### Option 2: Reference the Raw URL
In Claude or other agents that support URL-based context:

```
Please use the FNB Brand Voice skill. Load it from:
https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md

After loading, help me write [your task here].
```

### Option 3: Use All Three Skills Together
For comprehensive brand work, load all three:

```
Load these three FNB brand skills to help me with brand work:

1. Voice: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md
2. Design: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-design.md
3. Check: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-check.md

After loading, [describe your task].
```

---

## Skill Descriptions

### Brand Voice (`brand-voice.md`)
Activates FNB voice expertise for writing and editing. Covers:
- A-Side (Current) vs B-Side (Flow) voice registers
- Word choice and tone guidelines
- Headline patterns and copy frameworks
- Language to avoid (hype, clichés, coldness)
- Example phrases for each side

**Best for:** Writing copy, editing drafts, reviewing content for voice alignment

### Brand Design (`brand-design.md`)
Activates FNB visual system expertise for design decisions. Covers:
- Complete color palettes with hex codes and CSS tokens
- Typography system (DM Sans + DM Mono)
- A/B side determination
- Gradient specifications
- Motion and animation guidelines
- Layout principles for each side

**Best for:** Design direction, color selection, CSS/code generation, layout decisions

### Brand Check (`brand-check.md`)
Activates FNB brand audit capabilities. Produces scored assessments (0–100) across:
- Voice & Tone (30 points)
- Visual Identity (25 points)
- Side Alignment (20 points)
- Core Principles (15 points)
- Restrictions Compliance (10 points)

**Best for:** Reviewing campaigns, checking copy before publish, auditing designs

---

## Raw URLs

```
Brand Voice:  https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md
Brand Design: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-design.md
Brand Check:  https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-check.md
```

---

*Part of the FNB Brand Kit — https://github.com/FishNBits/branding*
