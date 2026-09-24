# disco skills

agent skills for [disco](https://disco.cloud), the open source paas you run on your own server.
a skill is a folder with a SKILL.md that coding agents (claude code, codex, cursor, copilot, gemini cli...) read when a task matches its description.

install for every agent on your machine, or in a project:

```bash
npx skills add letsdiscodev/skills
```

skills:

- `disco`: deploy and operate web apps with disco: disco.json, git push deploys, `deploy --dir`, env vars, logs, volumes

the same text is served at https://disco.cloud/llms.txt. docs: https://disco.cloud/docs/
