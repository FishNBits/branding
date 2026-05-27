# Agent Skills — Usage Guide

FNB provides three structured AI agent skills for working with the brand system. These are markdown documents written as agent instructions — load them into any instruction-following AI model to activate FNB brand expertise.

**Skills directory:** [`/skills`](../../skills/)
**Skills overview:** [`/skills/README.md`](../../skills/README.md)

---

## Available Skills

| Skill | File | Best For |
|-------|------|---------|
| [Brand Voice](../../skills/brand-voice.md) | `skills/brand-voice.md` | Writing copy, editing drafts, voice review |
| [Brand Design](../../skills/brand-design.md) | `skills/brand-design.md` | Color selection, typography, design decisions |
| [Brand Check](../../skills/brand-check.md) | `skills/brand-check.md` | Auditing content against brand standards |

---

## Raw URLs

These URLs load the latest version of each skill directly from the repository:

```
Brand Voice:
https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md

Brand Design:
https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-design.md

Brand Check:
https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-check.md
```

---

## How to Use

### Option 1: Copy the skill content

Open any skill file, copy the full markdown content, and paste it as the system prompt or user message context in your AI session.

This works with any AI system (Claude, ChatGPT, Gemini, etc.).

### Option 2: Reference via URL (Claude)

In Claude and other agents that can fetch web content:

```
Use the FNB Brand Voice skill. Load it from:
https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md

After loading, help me write a headline for our investor presentation.
```

### Option 3: Use the Brand Kit page copy buttons

Visit [fishnbits.github.io/branding](https://fishnbits.github.io/branding/) and scroll to the **Agent Skills** section. Each skill has a "Copy Prompt" button that copies the ready-to-use prompt to your clipboard.

### Option 4: Load all three skills

For comprehensive brand work:

```
Load these three FNB brand skills:

Voice:  https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-voice.md
Design: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-design.md
Check:  https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-check.md

After loading, help me review this campaign concept for brand alignment.
```

---

## Skill Descriptions

### Brand Voice (`brand-voice.md`)

Activates expertise in the FNB voice and communication style.

**Covers:**
- A-Side vs B-Side voice registers and when to use each
- Word choice, tone guidelines, and sentence style
- Headline patterns for both sides
- Calls to action for each context
- Language to avoid (hype words, cold techno-speak, overclaiming)
- Example phrases and formulas
- The five-question voice check

**Sample prompts:**
```
Use the FNB Brand Voice skill. Load it from: [URL]

Write three headline options for our new investor deck.
```

```
Use the FNB Brand Voice skill. Load it from: [URL]

Review this event description and tell me what's off-brand:
[paste content]
```

---

### Brand Design (`brand-design.md`)

Activates expertise in the FNB visual system for making design decisions.

**Covers:**
- Complete color palettes with hex codes, tokens, and CSS custom properties
- When to use A-Side vs B-Side colors
- Typography system (DM Sans + DM Mono) with scale and weights
- A/B side determination for any context
- Full gradient CSS specifications
- Motion and animation guidance
- Layout principles for each side

**Sample prompts:**
```
Use the FNB Brand Design skill. Load it from: [URL]

I'm building a landing page for a new event. What colors and fonts should I use?
```

```
Use the FNB Brand Design skill. Load it from: [URL]

Generate CSS custom properties for a B-Side themed component.
```

---

### Brand Check (`brand-check.md`)

Activates a structured brand audit capability that produces a 0–100 score.

**Scoring categories:**
| Category | Weight |
|----------|--------|
| Voice & Tone | 30 points |
| Visual Identity | 25 points |
| Side Alignment | 20 points |
| Core Principles | 15 points |
| Restrictions Compliance | 10 points |

**Output format includes:**
- Overall score and rating (Excellent / Good / Fair / Weak / Off-brand)
- Per-category breakdown with notes
- What's working
- What needs revision with specific fixes
- Prioritized action list

**Sample prompts:**
```
Use the FNB Brand Check skill. Load it from: [URL]

Audit this email copy:
[paste content]
```

```
Use the FNB Brand Check skill. Load it from: [URL]

I'm using these design choices for a social post:
- Dark indigo background (#1E1040)
- White text, DM Sans Bold
- Electric yellow CTA button (#FFFF00)

Score this against FNB brand standards.
```

---

## Using Skills with brand-kit.json

For the most complete brand context, combine the JSON data with a skill:

```
I'm providing the complete FNB brand system as JSON, followed by the Brand Check skill.

JSON:
[paste brand-kit.json content]

Skill:
[paste brand-check.md content]

Now audit this content: [paste content to review]
```

Or using URLs:

```
Load the FNB brand system and Brand Check skill:

Brand Kit JSON: https://raw.githubusercontent.com/FishNBits/branding/main/brand-kit.json
Brand Check Skill: https://raw.githubusercontent.com/FishNBits/branding/main/skills/brand-check.md

Audit this design brief: [brief]
```

---

## Keeping Skills Current

Skills are versioned alongside the brand kit. Each skill file includes a version note at the top. When the brand system is updated:

1. Check the [releases page](https://github.com/FishNBits/branding/releases) for changes
2. Re-copy or re-fetch skill content for your AI sessions
3. If using raw URLs, fetching always gets the latest `main` branch version

---

## Further Reading

- [brand-kit.json Reference](./brand-kit-json.md) — using the JSON data directly
- [Skills README](../../skills/README.md) — quick reference for all skills
- [Brand Kit Page](https://fishnbits.github.io/branding/) — interactive copy prompts
