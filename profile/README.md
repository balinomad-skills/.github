# balinomad skills

Claude Skills for day to day coding: language conventions, idioms, and review criteria a model can load on demand instead of guessing at.

Each repository below is one self-contained skill. Every skill follows the [Agent Skills open standard](https://agentskills.io), so nothing here is Claude-only.

## Skills

| Skill                                                                            | Covers                                                                                                                                    |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [go-standards](https://github.com/balinomad-skills/go-standards)                 | Error handling, concurrency, generics, interfaces, HTTP services, database access, testing, performance, and CI, current through Go 1.27. |
| [bash-standards](https://github.com/balinomad-skills/bash-standards)             | Strict mode, error handling, security, testing with ShellCheck and BATS.                                                                  |
| [javascript-standards](https://github.com/balinomad-skills/javascript-standards) | Browser and Node.js conventions, async patterns, testing.                                                                                 |
| [php-standards](https://github.com/balinomad-skills/php-standards)               | PSR-12, types, framework conventions for Laravel, Symfony, and CodeIgniter.                                                               |

## Install

**Claude Code**: clone straight into the skills folder, the repo name already matches the skill name, so nothing needs renaming.

```bash
git clone https://github.com/balinomad-skills/go-standards ~/.claude/skills/go-standards
```

**claude.ai**: download `dist/<name>.zip` from a repo's latest release, or build it yourself with `scripts/package.sh`, then upload at Customize > Skills.

**Any other tool that reads the Agent Skills format**: clone or copy the folder into wherever that tool looks for skills, same as the Claude Code step above.

**No file upload or skill support at all**: every release also ships `dist/<name>.txt`, the entire skill flattened into one document with instructions at the top. Paste it directly into a chat. This is what makes these usable in a plain LLM conversation, not only in an agent that supports skill folders.

## Why these exist

Built and refined on real client work: written, audited against a fixed 9-category criteria set, then gap-checked against the best public alternatives for the same language. `go-standards` alone runs to 20-plus reference files and is current through the language release that shipped weeks ago.

## License

MIT, per repository. See each repo's `LICENSE` file.
