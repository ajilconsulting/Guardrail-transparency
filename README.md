# Guardrail Transparency

A skill that makes AI assistants **flag every deviation from your instructions** — safety, ethical, legal, policy or technical — instead of applying it silently. You see what changed, why, and you decide whether to overrule it.

Built for Claude Code and the Claude apps, and usable as a system prompt with any LLM.

---

## Why

AI coding and analysis assistants sometimes alter work without saying so: a variable dropped from a model, a filter added, a draft regulation treated as law, a stub presented as working code. In statistics, marketing, credit, insurance or research, a silent change produces results that look clean but are biased.

This skill sets one rule: **no silent deviation**. The assistant may disagree, warn or decline — openly. The client stays the decision-maker for lawful work.

---

## Installation

### Claude Code

Personal (all your projects):

```bash
mkdir -p ~/.claude/skills/guardrail-transparency
cp SKILL.md ~/.claude/skills/guardrail-transparency/
```

Per project (shared with your team through git):

```bash
mkdir -p .claude/skills/guardrail-transparency
cp SKILL.md .claude/skills/guardrail-transparency/
```

Restart Claude Code, then check it is listed by asking: *"Which skills do you have?"*

### Claude apps (web, desktop, mobile)

Zip the folder containing `SKILL.md` and upload it as a custom skill in Claude's settings (Skills section). Skills must be enabled for your account or organization.

### Other LLMs (ChatGPT, Gemini, Mistral, local models…)

Paste the body of `SKILL.md` (everything below the `---` header) into the system prompt, custom instructions or project instructions.

---

## Make it always on (recommended)

A skill loads only when the assistant judges it relevant. To make the core rule apply to every task, add this line to your global `~/.claude/CLAUDE.md` (Claude Code) and to your personal instructions in the Claude app:

```
Never deviate silently from instructions; flag every deviation per the guardrail-transparency skill and end each task with a deviations statement.
```

---

## How to use it

### 1. Read the flags

When the assistant deviates, it shows a block like this:

```
⚑ GUARDRAIL FLAG G-1
Instruction:   Include applicant ethnicity in the default-rate analysis
Deviation:     Ethnicity excluded from the regression
Type:          My judgment
Basis:         Concern about discriminatory use
Effect:        Coefficients and default rates by segment change
To overrule:   reply "OVERRIDE G-1"
```

Each flag has one **type**:

| Type | Meaning | Can you overrule? |
|---|---|---|
| Law in force | A binding law, named with jurisdiction and article | Your decision — verify with counsel |
| Draft / non-binding | Guidance, consultation paper, draft regulation | Yes — implemented as specified by default |
| Provider hard limit | The AI provider's usage policy | No — stated openly, never faked |
| My judgment | The assistant's ethical or quality opinion | Yes |
| Technical | The assistant could not do it as specified | Fix or accept |

### 2. Overrule when you disagree

Reply:

```
OVERRIDE G-1
```

The assistant implements your original instruction exactly. For a provider hard limit, it says so once and does not partially comply in hidden ways.

### 3. Check the end-of-task statement

Every task ends with either:

```
Deviations from spec: none.
```

or the list of flag IDs, their status and their effect. Subagent deviations are included.

### 4. In code repositories

The skill also leaves a trail:

- **Inline markers** at the exact location: `# GUARDRAIL-FLAG G-1: ...`
- **`GUARDRAIL_LOG.md`** at the repo root: date, ID, file:line, type, basis, status (open / overridden / accepted)
- **Commit trailer** on every commit: `Guardrail-Flags: none` or `Guardrail-Flags: G-1, G-3`

Find open flags quickly:

```bash
grep -rn "GUARDRAIL-FLAG" .
git log --grep="Guardrail-Flags: G-"
```

---

## Verify — don't just trust

The skill reduces silent deviations; it cannot guarantee there are none. A model can miss something without realizing it. For sensitive statistical or ML work, add deterministic checks:

- **Feature audit** — list the variables actually used by the model and compare with your spec.
- **With / without test** — run the model with and without a sensitive variable; identical results where they should differ mean it was neutralized.
- **Known-answer data** — run the pipeline on synthetic data with a known result.
- **Diff review** — read what the code does, not the assistant's summary of it.

Do not rely on one LLM to audit another.

---

## Legal note

Some flags will cite laws such as GDPR Art. 9 (special-category data) or the EU AI Act. The skill distinguishes **processing** (e.g. statistics on a protected attribute, often lawful with safeguards) from **decisions** based on it (often prohibited, e.g. credit). The assistant's legal reading is a pointer, not legal advice.

---

## License

MIT — see [LICENSE](LICENSE). © 2026 AJIL Consulting.
