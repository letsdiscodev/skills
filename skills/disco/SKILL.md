---
name: disco
description: Deploy and operate web apps on a server running Disco (self-hosted PaaS). Use when asked to deploy an app with Disco, write a disco.json, set env vars, read logs, add a domain, or manage a Disco server with the disco CLI.
---

# disco

disco turns an ubuntu 24.04 server you control into a private paas: zero-downtime deploys from git push or from a directory, https via caddy, env vars, logs, volumes, cron jobs, a web dashboard and a cli. app traffic goes straight to the server, disco's own servers only host the dashboard.

everything below is the cli. for the flags of any command, run `disco <command> --help`. the full reference: https://disco.cloud/docs/cli/reference/

## the loop

1. the repo has a `Dockerfile` and a `disco.json` at its root (see references/disco-json.md)
2. `disco projects:add --name NAME --github USER/REPO` creates the project and deploys it
3. every `git push` deploys again (github sends a webhook to the server)
4. `disco deploy:output --project NAME` shows the build and deploy log, `disco logs --project NAME` the app's logs

## deploy without github

```bash
disco deploy --project NAME --dir .
```

sends the directory (minus `.dockerignore`, `.gitignore` and `.git`) to the server and deploys it. the project must exist: `disco projects:add --name NAME` with no `--github`. good for ci, other forges, or a first try before setting up a github app.

## which server

if the cli knows a single server, commands just work. with several, add `--disco SERVER` to every command. `disco discos:list` shows them. `disco meta:info` checks the connection.

## domains

- `disco projects:add` without `--domain` gives the project `NAME.<server host>` when the server uses a disco-provided host (something.ondis.co) or its host has a wildcard dns record. `--no-domain` for workers and other services that do not serve http.
- your own domain: create a CNAME (or A record) pointing at the server first, then `disco projects:add ... --domain app.example.com`, or later `disco domains:add app.example.com --project NAME`. https is automatic.
- the server's own host (disco.example.com) can never be a project domain.

## env vars

never in disco.json or the repo. `disco env:set --project NAME KEY=VALUE KEY2=VALUE2` (redeploys), `disco env:list --project NAME`, `disco env:remove --project NAME KEY`.

## the other things you will need

```bash
disco projects:list
disco deploy:list --project NAME          # deployments, --json for scripts
disco deploy --project NAME               # redeploy the latest commit
disco logs --project NAME --service web   # live logs, ctrl-c to stop
disco run --project NAME "python manage.py createsuperuser"   # a one-off command in the project's image
disco scale:set --project NAME web=2
disco volumes:export --project NAME --volume data --output data.tar.gz
disco volumes:import --project NAME --volume data --input data.tar.gz
disco projects:remove NAME
disco postgres:create --project NAME      # a postgres database for the project, DATABASE_URL set for you
```

## setting up a server (only if there is none yet)

two ways. the dashboard way: ssh into a fresh ubuntu 24.04 server, run `curl -fsSL https://disco.cloud/install.sh | sh`, open the printed url, log in with github, then "setup cli access" in the sidebar gives the `disco invite:accept URL` command to run on the dev machine. the cli way: install the cli on the dev machine with `curl https://cli-assets.letsdisco.dev/install.sh | sh`, then `disco init root@disco.example.com`, where `disco.example.com` is an A record for the server (not an ip, not a name you want for a project).

github app, once per server, only for git push deploys: `disco github:apps:add` opens a browser to create a self-hosted github app and pick the repos it may deploy. `disco github:repos:list` shows what is authorized.

## do not

- do not put secrets or env vars in disco.json, the Dockerfile or the repo
- do not ssh into the server to edit containers, files or docker: every change goes through the cli or dashboard, deploys are immutable
- do not run `disco init` on a server that already runs disco
- do not guess flags: `disco <command> --help`

## when something fails

- build fails: `disco deploy:output --project NAME`, fix locally, push (or `deploy --dir` again)
- app up but no response: is the `web` service listening on the `port` in disco.json, on 0.0.0.0?
- domain not working: does it resolve to the server (`dig +short app.example.com`)? https takes up to a minute the first time
- "No disco.json": the project root needs one, see references/disco-json.md
- more: https://disco.cloud/docs/ and the discord https://discord.gg/7J4vb5uUwU

## examples to copy from

see references/examples.md (node, flask, static, vite, go, rust).
