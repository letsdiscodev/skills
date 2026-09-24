# disco.json shapes

sits at the root of the repo next to the Dockerfile. full reference: https://disco.cloud/docs/disco-json/

## a backend (anything with a Dockerfile that listens on a port)

```json
{"version": "1.0", "services": {"web": {"port": 8000}}}
```

`web` is the reserved name: the only service that receives public http traffic. `port` is what the app listens on inside the container, bind to 0.0.0.0.

## with a volume (sqlite, uploads)

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 8000, "volumes": [{"name": "data", "destinationPath": "/data"}]}
  }
}
```

containers are ephemeral, anything not in a volume is gone at the next deploy.

## a worker sharing the image and the volume

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 8000, "volumes": [{"name": "data", "destinationPath": "/data"}]},
    "worker": {"command": "python worker.py", "volumes": [{"name": "data", "destinationPath": "/data"}]}
  }
}
```

## a cron job

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 8000},
    "cleanup": {"type": "cron", "schedule": "0 4 * * *", "command": "python cleanup.py"}
  }
}
```

## migrations before the new version goes live

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 8000, "volumes": [{"name": "db", "destinationPath": "/data"}]},
    "hook:deploy:start:before": {"type": "command", "command": "python manage.py migrate", "volumes": [{"name": "db", "destinationPath": "/data"}]}
  }
}
```

a failing hook aborts the deploy, the old version keeps running.

## a static site, no build step (files in `public/`)

```json
{"version": "1.0", "services": {"web": {"type": "static", "publicPath": "public"}}}
```

no Dockerfile needed.

## a static site generator (astro, vite, next export, jekyll...)

```json
{"version": "1.0", "services": {"web": {"type": "generator", "publicPath": "dist"}}}
```

the Dockerfile builds the site, disco runs it, serves `publicPath` from inside the container.

## a prebuilt image, no Dockerfile

```json
{
  "version": "1.0",
  "services": {
    "web": {"image": "getmeili/meilisearch:v1.13", "port": 7700, "volumes": [{"name": "meili_data", "destinationPath": "/meili_data"}]}
  }
}
```

## health check for zero-downtime deploys

```json
{"version": "1.0", "services": {"web": {"port": 8080, "health": {"command": "curl -f http://localhost:8080/health || exit 1"}}}}
```

without it disco waits for the port to accept connections.

## monorepo, several Dockerfiles

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 8000, "image": "backend"},
    "worker": {"command": "node worker.js", "image": "worker"}
  },
  "images": {
    "backend": {"dockerfile": "api/Dockerfile", "context": "api"},
    "worker": {"dockerfile": "worker/Dockerfile", "context": "worker"}
  }
}
```

## a raw tcp/udp port (game server, websocket)

```json
{
  "version": "1.0",
  "services": {
    "web": {"port": 3000},
    "ws": {"command": "npx y-websocket", "publishedPorts": [{"publishedAs": 1234, "fromContainerPort": 1234, "protocol": "tcp"}]}
  }
}
```

## service fields

| field | meaning |
| --- | --- |
| `type` | `container` (default), `static`, `generator`, `cron`, `command` |
| `port` | port the container listens on, required for `web` |
| `image` | a registry image, or a key of `images`; omitted = build the root Dockerfile |
| `command` | overrides the image's CMD |
| `volumes` | `[{name, destinationPath}]`, same name = same data across services |
| `schedule` | cron expression, `type: cron` only |
| `health` | `{command}` |
| `publicPath` | folder to serve, `static` and `generator` only |
| `publishedPorts` | `[{publishedAs, fromContainerPort, protocol}]` |
