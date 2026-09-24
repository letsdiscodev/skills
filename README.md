# Disco skills

Agent skills for [Disco](https://disco.cloud), the open source PaaS you run on your own server.
A skill is a folder with a SKILL.md that coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI...) read when a task matches its description.

Install for every agent on your machine, or in a project:

```bash
npx skills add letsdiscodev/skills
```

Skills:

- `disco`: deploy and operate web apps with Disco: disco.json, git push deploys, `deploy --dir`, env vars, logs, volumes

The same text is served at https://disco.cloud/llms.txt. Docs: https://disco.cloud/docs/
