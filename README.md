# learnfrom

A [Cursor Agent Skill](https://cursor.com/docs/agent/skills) that pulls a
third-party GitHub project into the current repo as a long-lived reference
under `references/<repo>/`, then produces a focused **learning & adaptation
plan** for borrowing techniques into your own project — with explicit
clarification gates for **focus aspect**, **reference depth** (idea-only vs
verbatim code reuse), and **license compliance**.

The agent will:

1. **Clarify** — never assume. Asks you (in Chinese, via `AskQuestion`) for 7 parameters: GitHub URL, focus aspect (架构 / 模块 / 模式 / 算法 / 测试 / 工程化 / 文档 / UI / …), reference depth (A 只看思路 / B 借鉴模式 / C 改写片段 / D 直接复用代码), specific files, clone strategy, git handling, and reference root path.
2. **Clone & License probe** — `git clone` into `references/<repo>/`, read LICENSE + README, then show a **license × depth compatibility matrix** and stop-and-re-prompt if your depth choice (e.g. C/D) is incompatible with the upstream license (GPL pulling MIT, proprietary / no-license, etc).
3. **Map** — focus-driven file map, ~15 files per focus aspect, breadth first.
4. **Analyse** — extract what works, why, dependencies, pitfalls; every claim cited as `path/to/file:Lstart-Lend`. No hand-waving.
5. **Plan** — write `references/<repo>/LEARNING_PLAN.md` with sections for license obligations, core takeaways, portability assessment (effort S/M/L + risk + fit 1-5), **concrete TODO list against your own project's file paths**, anti-patterns, and follow-up questions.
6. **Index** — register in `references/INDEX.md` (master index) and `references/<repo>/.study-meta.md` (per-project metadata) so the project keeps fueling your work across future sessions.

Output is in **中文** (the SKILL.md itself is English, agent-facing only).

## What makes it different

Most "clone a repo and read it" workflows produce one-shot exploration that's
forgotten the next day. This skill enforces **three things** every time:

```
[ASK]  7 clarifying questions before any clone — no silent defaults
[GATE] license × depth matrix — refuses unsafe combinations BEFORE adoption
[KEEP] INDEX.md + .study-meta.md + LEARNING_PLAN.md — re-callable next session
```

So the next time you say 「再看一下 `<repo>`」 / 「继续学 `<repo>` 的 X」 /
「更新一下 `<repo>` 的参考」, the agent reads `INDEX.md` +
`.study-meta.md` + `LEARNING_PLAN.md` to restore context and asks what to
do this time (answer specific Q / add a new focus / `git pull` upstream and
diff / 归档). Each revisit appends a section to `LEARNING_PLAN.md` instead
of overwriting — so you build up a longitudinal study log per reference
project.

## Hard rules baked in

1. **Never assume** — every unspecified parameter triggers an `AskQuestion`.
2. **Never reuse code without checking the license** — Phase 2 LICENSE probe is mandatory.
3. **Never overwrite `references/<repo>/`** — it stays a read-only mirror; all adaptations go into your own source tree.
4. **Default to `.gitignore` for the clone** — vendor / submodule only on explicit user choice; if vendored, license obligations are re-emphasised.
5. **Phase 6 (Index + Meta) is mandatory** even for "I just want to peek" requests — that's how the project keeps fueling your work later.

## Trigger

The skill auto-loads when you say things like:

- 「想**参考**一下 `<GitHub URL>`」/ 「**学习**一下这个项目」/ 「**借鉴**一下」
- "I want to study / learn from / reference / reverse-engineer this repo"
- 「再看一下 `<repo-name>`」/ 「继续学 `<repo-name>` 的 X」 (re-reference path)
- 「更新一下 `<repo-name>` 的参考」(`git pull` + diff path)

You can also explicitly invoke it: `用 learnfrom skill 参考一下 <url>`.

## When NOT to use it

- 你已经看完源码、只想问一个具体技术问题 → 普通对话更快。
- 不想把代码 clone 到本地、只想读 README → 用 `WebFetch` 即可。
- 项目本身就是你的依赖（已经在 `package.json` / `requirements.txt` 里）→ 直接读源码即可，不需要建 `references/` 镜像。

## Install

Cursor Agent Skills live in either your personal skills directory (used
across every project) or a project's local skills directory (shared with
everyone using the repo).

### Personal install (recommended)

The repo's layout matches the install layout — clone directly into the
skills folder:

```bash
git clone https://github.com/mynameisi/learnfrom.git \
  ~/.cursor/skills/learnfrom
```

Update later with `git -C ~/.cursor/skills/learnfrom pull`.

> **Do not install into `~/.cursor/skills-cursor/`.** That directory is
> reserved for Cursor's built-in skills and is managed automatically.

### Project install (commit it with the repo)

If you want every contributor on a project to have this skill available
when they open the repo in Cursor:

```bash
git clone --depth 1 https://github.com/mynameisi/learnfrom.git /tmp/learnfrom
mkdir -p .cursor/skills/learnfrom
cp -R /tmp/learnfrom/SKILL.md /tmp/learnfrom/templates .cursor/skills/learnfrom/
rm -rf /tmp/learnfrom
git add .cursor/skills/learnfrom
git commit -m "chore: add learnfrom skill"
```

### Submodule (stay in sync with upstream)

```bash
git submodule add https://github.com/mynameisi/learnfrom.git \
  .cursor/skills/learnfrom
git commit -m "chore: vendor learnfrom skill"
```

## Layout

```
learnfrom/
├── SKILL.md                       # main skill: hard rules + 6-phase TodoWrite workflow
├── templates/
│   ├── INDEX.md                   # master index across all reference projects
│   ├── study-meta.md              # per-project metadata (URL, commit, license, focus, depth, …)
│   └── learning-plan.md           # the deliverable — restated goal, license, takeaways, TODOs
├── README.md                      # this file
├── LICENSE                        # MIT
└── .gitignore
```

`SKILL.md` is the only file Cursor's skill loader reads up-front; the
templates are referenced one-level-deep and pulled in by the agent on
demand.

## Contributing / customising

This skill is intentionally **generic**. If you want a project-specific
variant (pre-loaded with your tech stack's conventions, default
`.gitignore` rules, or a custom `references/` layout), the recommended
pattern is to fork it into your project's `.cursor/skills/` folder and
inline the project facts into the relevant sections of `SKILL.md`.

Pull requests welcome for:

- More focus aspects in Phase 1.2 (data engineering, security, …)
- More rows / nuance in the license × depth matrix (LGPL, MPL, EUPL,
  source-available licenses, dual-licensed projects, …)
- Translations of the templates (current templates are 中文; English
  variant would be a useful add)

## License

MIT — see [LICENSE](LICENSE).
