# my_skills

Personal agent skills designed to compose cleanly alongside [mattpocock/skills](https://github.com/mattpocock/skills) without modifying them.

## Skills

- **`operability-review`** ([`skills/operability-review/SKILL.md`](skills/operability-review/SKILL.md)) — Two-axis operability audit (**Architecture & Liveness** and **Operator Surface & Test Reality**) for specs, ticket sets, git diffs, and existing subsystems. Grounds checks in safety vs. liveness (Lamport), restart-safety (Candea & Fox), essential vs. accidental complexity (Brooks), affordances/usability (Norman, Nielsen, Leveson), and contract parity (Fowler).

## Install

### Via `skills.sh`

```bash
npx skills@latest add bigrobinson/my_skills
```

### Local symlink (shared `~/.agents/skills`)

```bash
ln -s ~/my_skills/skills/operability-review ~/.agents/skills/operability-review
```
