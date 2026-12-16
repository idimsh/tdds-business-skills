# Agent Skills

Portable SKILL.md-based agent skills for Codex, Claude, and other AI coding agents.

## Skills

| Skill | Description |
|---|---|
| `i-accessibility-audit` | Audit and fix accessibility issues following WCAG 2.2 Level AA |
| `i-business-design` | Design business models, validate venture ideas, create structured business plans |
| `i-context-engineering` | Understand context components, mechanics, and constraints in agent systems |
| `i-legal-audit` | Audit website legal compliance for Germany — DSGVO, BDSG, DDG, TDDDG, BGB/EGBGB, PAngV, VSBG |
| `i-legal-pages` | Generate German legal page drafts (Datenschutz, Impressum, AGB, Widerruf, Cookie-Hinweis) |
| `i-outbox-rare-do` | Surface overlooked, unconventional angles on a task or topic and act on them — explore, or produce the requested result (create, decide, diagnose, implement, research) |
| `i-outbox-rare-think` | Rare out-of-the-box thinking — surface overlooked questions, assumptions, and unconventional angles, each with a plan, then rank them (ideation only, not the finished deliverable) |
| `i-premortem` | Stress-test a concrete plan or decision by assuming it failed and working backward to expose failure modes |
| `i-prompt-engineering` | Write and optimize prompts for commands, hooks, skills, and sub-agents |
| `i-transcreate` | Translate documents by re-authoring them so they read as natively written — transcreation, not word-for-word. Any language pair |
| `i-ui-audit` | Audit visual UI quality — layout, spacing, typography, color, consistency |
| `i-update-deps` | Update Go and Node dependencies to their latest stable releases, majors included, adapt code to API changes, and verify with the project's own checks and vulnerability scans. Supports a dry run |
| `i-ux-audit` | Audit UX against UX laws, cognitive principles, and Nielsen's heuristics |

## Install

```bash
# All skills
npx skills add idimsh/tdds-business-skills -y

# Single skill
npx skills add idimsh/tdds-business-skills -y --skill i-accessibility-audit
```

## Structure

Each skill is a directory with a `SKILL.md` file (and optional supporting files):

```
skill-name/
  SKILL.md          # Skill definition (frontmatter + instructions)
  *.md              # Optional support files (e.g. templates)
```

## License

[MPL 2.0](LICENSE) — in a nutshell:

| | |
|---|---|
| **Can** | Use commercially, modify, distribute, use privately, use patent claims |
| **Must** | Disclose source of modified files, include license, include copyright |
| **Cannot** | Use trademarks, hold liable |

Modified files must stay under MPL 2.0. New files you add can use any license.
