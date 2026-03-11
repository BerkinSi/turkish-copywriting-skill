# Turkish Copywriting & Marketing — Claude Code Skill

An [Agent Skill](https://docs.anthropic.com/en/docs/claude-code/skills) for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that writes, rewrites, and critiques Turkish marketing copy with proper grammar, cultural context, and conversion principles.

## What It Does

- Writes, rewrites, or critiques Turkish marketing copy for landing pages, homepages, pricing pages, feature pages, blog posts, and more
- Enforces proper Turkish characters (ı, ö, ü, ş, ç, ğ) and native grammar
- Adapts to brand voice instead of forcing a fixed style
- Prevents fabricated proof, metrics, testimonials, and guarantees
- Detects AI-generated Turkish and agency/corporate fluff
- Includes Turkish headline patterns, CTA guidelines, page structure templates, and pricing copy patterns
- Seven Sweeps review framework adapted for Turkish copy

## Installation

### Option 1: Add to your project (recommended for teams)

Copy the `turkish-copywriting/` directory into your project's `.claude/skills/` folder:

```bash
# From your project root
mkdir -p .claude/skills
cp -r turkish-copywriting .claude/skills/
```

### Option 2: Add to your global skills (available in all projects)

```bash
cp -r turkish-copywriting ~/.claude/skills/
```

## Usage

The skill activates automatically when you ask Claude Code to write or improve Turkish copy. You can also invoke it explicitly:

```
/turkish-copywriting
```

### Trigger phrases

- "Türkçe metin yaz" / "kopya yaz" / "landing page metni"
- "başlık yardımı" / "CTA metni" / "Türkçe pazarlama"
- "metin iyileştir"

### Three modes

1. **Writing from scratch** — Gathers context, writes copy, provides alternatives
2. **Rewriting existing copy** — Preserves core message and brand voice, fixes quality issues
3. **Critiquing / improving** — Uses Seven Sweeps framework, provides specific fixes

### Example

```
> Anasayfa için hero bölümü yaz. Ürün: online İngilizce kursu, hedef kitle: üniversite öğrencileri, hitap: sen.
```

## Structure

```
turkish-copywriting/
├── SKILL.md                              # Main skill instructions
├── README.md                             # This file
└── references/
    ├── turkish-copy-frameworks.md        # Headline patterns, page templates, pricing
    └── turkish-transitions.md            # Natural Turkish transitional phrases
```

## What's Inside

### SKILL.md (core)
- Turkish language rules (character accuracy, native writing, sen/siz consistency)
- Writing principles adapted for Turkish market
- Integrity rules (no fabricated proof, no English formula transfers)
- Red flags & banned patterns (AI tells, agency fluff, hype words, engagement bait)
- Headline patterns (outcome, problem, audience, proof, differentiation focused)
- CTA guidelines with Turkish-specific strong/weak examples
- Page-specific guidance (homepage, landing page, pricing, feature, about)
- Seven Sweeps review framework (Netlik, Ses ve Ton, Ee Ne Olmuş?, Kanıtla, Somutluk, Duygu, Sıfır Risk)
- Turkish market intelligence (trust signals, cultural context)

### references/turkish-copy-frameworks.md
- Headline patterns with Turkish examples
- Landing page section types (core + supporting)
- Page structure templates (conversion LP, compact ad LP, EdTech)
- Section writing tips (problem, benefit, how-it-works, testimonials)
- Pricing copy patterns for Turkish market

### references/turkish-transitions.md
- Natural Turkish transitional phrases organized by function
- AI-tell phrases to avoid
- Hedging language for qualified claims

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Contributions are welcome, especially:
- Additional Turkish-specific patterns and examples
- Real-world banned phrase additions
- Cultural nuance improvements
- Corrections to Turkish grammar guidance
- New page type templates

## License

MIT License. See [LICENSE](LICENSE).

## Related Skills

These companion skills work well alongside this one (available as separate Claude Code skills):

- **copywriting** — English marketing copy
- **copy-editing** — Polishing existing copy
- **cro-methodology** — Conversion rate optimization
- **marketing-psychology** — Persuasion principles
