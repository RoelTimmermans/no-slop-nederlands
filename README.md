# No Slop Nederlands

Een open-source Agent Skill en redactiegids voor **nuchter, menselijk Nederlands** zonder AI-slop, consultant-speak, LinkedIn-broetry of kromme Engelse vertalingen.

Gebouwd vanuit de dagelijkse praktijk in Nederlandse e-commerce, B2C marketing, LinkedIn en directiecommunicatie.

👉 **Uitleg, achtergrond en voor/na-voorbeelden:** [roeltimmermans.com/nl/no-slop-nederlands](https://www.roeltimmermans.com/nl/no-slop-nederlands)

---

## Waarom deze repo?

Nederlandse AI-teksten bevatten zelden spelfouten. Bij één zin valt het niet eens op, maar over 500 woorden kiest een model steeds te voorspelbaar hetzelfde ritme, dezelfde overgangen en dezelfde opbouw:
- Lange Engelse gedachtestrepen (`—`) en dubbelepunt-onthullingen (*"Het echte probleem: ..."*)
- Retorische overgangsvragen (*"Maar hoe pak je dat aan?"*) en *"Bovendien,"* / *"Daarnaast,"* aan elke alinea
- Contrasttrucjes zoals *"Het is niet X, het is Y"* en vaste sjablonen (haak, 3 punten, samenvatting)
- Consultant- en recruiterwoorden (*naadloos, synergie, landschap, speelveld, borgen, mandaten*)
- Letterlijke Engelse vertalingen (*spelveranderaar, diep duiken in, aan het einde van de dag*)
- Lege e-commerce superlatieven (*"til je X naar een hoger niveau"*, *"perfect voor elke gelegenheid"*)

**v1.1 werkt daarom in 3 fases:**
1. **Vooraf**: vraagt eerst naar één concreet detail dat alleen de schrijver weet (een gesprek, voorval of eigen getal).
2. **Tijdens het schrijven**: doorbreekt het voorspelbare AI-ritme (ongelijke alinea's, durven weglaten, concreet blijven, stoppen als het gezegd is).
3. **Achteraf**: haalt de bekende Nederlandse AI-patronen en jargonwoorden eruit.

---

## Installatie

### 1. Via `npx skills` (Claude Code, Cursor, Codex, Antigravity, etc.)

```bash
npx skills add RoelTimmermans/no-slop-nederlands
```

### 2. Handmatig in je project of global skills-map

Kopieer `SKILL.md` en de map `references/` naar:
- **Claude Code / Cursor / Antigravity (project):** `.agents/skills/no-slop-nederlands/`
- **Global:** `~/.agents/skills/no-slop-nederlands/`

### 3. ChatGPT / Claude.ai in de browser

Gebruik je geen coding agent? Kopieer de korte versie uit [`prompts/chatgpt-claude-custom-instructions.md`](prompts/chatgpt-claude-custom-instructions.md) direct in je Custom Instructions of Project Instructions.

---

## Inhoud van deze repo

- [`SKILL.md`](SKILL.md): De kerninstructie voor AI-agents (8 redactieregels + controle voor verzenden).
- [`references/woorden-en-cliches.md`](references/woorden-en-cliches.md): Uitgebreide lijst verboden AI- en jargonwoorden met betere Nederlandse alternatieven.
- [`references/voor-en-na.md`](references/voor-en-na.md): Vijf voor/na-voorbeelden (LinkedIn, producttekst/PDP, win-back mail, zakelijke mail, directie-update).
- [`prompts/chatgpt-claude-custom-instructions.md`](prompts/chatgpt-claude-custom-instructions.md): Kant-en-klaar tekstblok voor ChatGPT en Claude.

---

## Bijdragen

Kom je een hardnekkig Nederlands AI-cliché tegen dat nog mist in `references/woorden-en-cliches.md`? Open gerust een issue of pull request met het woord, een kort praktijkvoorbeeld en een beter Nederlands alternatief.

---

## About (English)

**No Slop Nederlands** is an open-source Agent Skill and editorial checklist for natural, direct Dutch copywriting without LLM clichés, consultant buzzwords, LinkedIn broetry, or literal English-to-Dutch AI translations.

Built by [Roel Timmermans](https://www.roeltimmermans.com/en/) (Head of Digital Marketing, E-Commerce & AI). Licensed under MIT.
