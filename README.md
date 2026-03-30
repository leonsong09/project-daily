# project-daily

A skill for generating a same-day Codex work summary grouped by project.

## What this skill does

`project-daily` combines multiple evidence sources into one daily report:
- Codex session transcripts,
- extracted goals and plans,
- completed items,
- git commits,
- uncommitted changes.

The output is organized by **project** and then by **major workstream**, not by raw session order.

## When to use

Use this skill when the user says things like:
- “daily report”
- “summarize today's Codex work”
- “summarize all today's Codex sessions”
- “项目日报”
- “日报”
- “今日工作总结”
- “按项目总结今天”

## When not to use

This skill is **not** the best fit when the user wants:
- only the current session wrap-up,
- only a commit-based summary,
- only a research note,
- only branch/worktree closeout triage.

## Trigger phrases

English:
- daily report
- summarize today's Codex work
- summarize today's sessions

Chinese:
- 项目日报
- 日报
- 今日工作总结
- 按项目总结今天
- 总结今天所有 Codex 会话
- 总结今天会话+提交+未提交改动

## Workflow

1. **Resolve the date**
   - Default to today in local time.

2. **Load session evidence**
   - Read same-day session transcripts first.

3. **Map sessions to projects**
   - Group by repository or project root.

4. **Extract structured signals**
   - Goals, plans, completed items, verification, and major outcomes.

5. **Enrich with git state**
   - Add same-day commits and uncommitted changes when available.

6. **Write the report**
   - Organize by project and workstream.
   - Avoid chronological noise.

## Installation

Copy the folder into your local skills directory.

Common locations:

- Codex: `~/.codex/skills/project-daily`
- Agents-style setups: `~/.agents/skills/project-daily`

## Repository structure

```text
project-daily/
  SKILL.md
  README.md
  LICENSE
  .gitignore
  agents/
```

## Configuration

This public version intentionally avoids a hardcoded personal notes directory.

Recommended options:
- define a daily-summary output directory in project `AGENTS.md`, or
- ask the user for the save path when first used.

Suggested filename pattern:

```text
YYYY-MM-DD-project-daily.md
```

## Usage example

### Example prompt

```text
项目日报
```

### Expected behavior

The agent should:
- gather same-day Codex evidence,
- group work by project,
- merge supporting subagent evidence into main workstreams,
- add commit and unstaged summaries where available,
- avoid a timeline-style dump.

## Output example

```markdown
## 今日项目日报

### trading-system
- 工作流 A：...
- 工作流 B：...
- 今日提交：...
- 未提交改动：...

### another-repo
- ...
```

## Limitations

- It depends on same-day session transcripts being available.
- It cannot fabricate missing session, git, or verification evidence.
- It is broader than a single-session wrap-up and narrower than a long-term historical report.

## License

MIT
