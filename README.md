# Setup

1. Create a `.env` file containing any API keys you want to use with Pi, eg:

```
DEEPSEEK_API_KEY=sk-11111aaaa11111aaaaaa111111aaaa
OPENROUTER_API_KEY=sk-11111aaaa11111aaaaaa111111aaaa
```

2. Mount any agent config you need (see [Agent settings](#agent-settings))
3. Launch the container with `docker-compose up -d`
4. Pair the Paseo app (see [Paseo](#paseo)) or attach a shell with `docker exec -it pi sh`

## Git identity

Pi commits from inside the container, which needs a git identity. Set `GIT_USER_NAME` and `GIT_USER_EMAIL` (for example in `.env`); `entrypoint.sh` writes them into the container's global git config on every start:

```
GIT_USER_NAME=Your Name
GIT_USER_EMAIL=you@example.com
```

Both are optional and independent: leaving one unset leaves that field at git's default. A repository's own `.git/config` still takes precedence, so clear any per-repo `user.name`/`user.email` if you want this identity to apply there.

> Without either variable, git falls back to `root@<container-host>` (or fails, if it cannot detect a hostname).

## Paseo

The container runs the [Paseo](https://paseo.sh) daemon alongside Pi, so you can drive Pi from the Paseo mobile and desktop apps. `entrypoint.sh` starts it with `paseo daemon run`, supervises it, restarts it if the launcher exits, and sends its logs to the container's stdout (`docker logs pi`).

Paseo finds `pi` on `PATH` and uses Pi's JSONL sessions under `~/.pi`, so there is no wrapper or custom provider. The daemon runs as the same user as Pi.

### Pairing a device

The relay is outbound-only; the container publishes no Paseo port. State lives in `~/.paseo`, mounted from `./paseo-config`, so pairing survives `docker compose restart` and recreation.

Pair the first device from an interactive terminal (the `--relay` flag enables the relay, which stays enabled):

```bash
docker exec -it pi paseo daemon pair --relay
```

This prints a QR code and a pairing link. The link is a credential. Treat it like a password: don't paste it into logs, issues, or the repo. Once the relay is enabled, later devices pair with:

```bash
docker exec -it pi paseo daemon pair
```

The container name is `pi` (the compose service). Substitute your own if you renamed it.

### Rotating the pairing credential

`paseo daemon pair` reprints the same offer every time, and restarting the daemon does not change it. The offer is derived from `~/.paseo/server-id` and `~/.paseo/daemon-keypair.json`. To rotate it, stop the daemon, remove the keypair, and start it again:

```bash
docker exec pi paseo daemon stop
docker exec pi rm ~/.paseo/daemon-keypair.json
docker compose restart pi
```

Previously paired devices have to pair again. Removing the whole `./paseo-config` directory resets all Paseo state.

### Security and configuration

- The daemon binds `127.0.0.1:6767` inside the container. No Paseo port is published and relay traffic is outbound only.
- `gh` (GitHub CLI) is installed in the image for Paseo's GitHub diff/PR views. It authenticates from the same `GH_TOKEN` that `entrypoint.sh` exports for git.
- `PASEO_PASSWORD` is required if you change `PASEO_LISTEN` to bind beyond loopback. `entrypoint.sh` refuses to start Paseo in that case. The default loopback setup needs no password.
- `PASEO_DISABLED=1` skips the daemon; Pi still starts and the container stays up. The default is `0`.
- Local speech/dictation is off by default (`PASEO_DICTATION_ENABLED=false`, `PASEO_VOICE_MODE_ENABLED=false`) because it downloads large models on first run. Set either to `true` to enable it.
- Paseo and Pi versions are pinned by the `PASEO_VERSION` and `PI_VERSION` build args in the `Dockerfile`.

## Agent settings

`docker-compose.yaml` mounts `./pi-config` as the Pi agent home (`/root/.pi`) and `./projects` as `/root/projects`. Place config files inside `pi-config/` to make them visible to Pi in the container:

| Host file | Container path | Purpose |
|---|---|---|
| `pi-config/agent/settings.json` | `~/.pi/agent/settings.json` | Global settings (providers, models, packages) |
| `pi-config/agent/skills/` | `~/.pi/agent/skills/` | Global skills |
| `pi-config/agent/auth.json` | `~/.pi/agent/auth.json` | Model credentials |

### Loading skills from a git repo (recommended)

Keep skills in their own git repository (a `skills/` directory of `SKILL.md` folders, optionally with a `package.json` `pi` manifest) and load them as a Pi package:

```json
// pi-config/agent/settings.json
{
  "packages": ["https://github.com/willthong/agent-skills"]
}
```

- Without a ref, Pi tracks the repository's default branch (`main`) and pulls the latest commit on every update — so skills refresh on each `docker compose up -d` (`entrypoint.sh` runs `pi update --extensions` before starting pi).
- To pin for reproducibility, append a tag or commit ref (`@v1`); pinned refs are reconciled but never moved by `pi update`. Bump deliberately with `pi install git:github.com/willthong/agent-skills@new-ref`.
- Pi clones the package to `~/.pi/agent/git/<host>/<path>`, which persists back into `pi-config/` on the host.

> **Security:** skills can instruct the model to run arbitrary commands. Review the contents of any skills repository before installing it.

### Asking the user questions

`pi-config/agent/settings.json` also installs [`@kivlor/pi-ask-user`](https://www.npmjs.com/package/@kivlor/pi-ask-user) pinned to `0.1.2`, which registers an `ask_user` tool. The model uses it to pause and ask one focused question through Pi's dialog UI, including over Paseo's RPC transport. In non-interactive runs (`json`/`print`) the tool returns immediately and the model proceeds on its own judgment instead of blocking.

The package is pinned because it executes inside the Pi process and an unversioned npm source would track whatever the maintainer publishes next. Bump the pin deliberately after reviewing the new release.

## Markdown preview

[`pi-markdown-preview`](https://pi.dev/packages/pi-markdown-preview) is pinned at `0.28.0` in `pi-config/agent/settings.json`. It adds `/preview`, `/preview-browser`, `/preview-pdf` and a `preview_export` tool for rendering Markdown, LaTeX, diffs and code.

The image installs `pandoc-cli` (Alpine's Pandoc package, which provides `/usr/bin/pandoc`), because the extension shells out to Pandoc for every render. What that buys in this container:

| Feature | Works? | Why |
|---|---|---|
| `preview_export` to `html` | Yes | Pandoc only |
| `/preview` (terminal image) | No | Needs a Chromium binary; none is installed |
| `preview_export` to `png` | No | Same |
| `/preview --pdf`, `/preview-pdf` | No | Needs a LaTeX engine (`texlive`, ~1 GB); not installed |
| `/preview-browser` | Only from inside the container | Server binds `127.0.0.1` on a random port |

To enable the image and PNG paths, add `chromium` to the `apk add` line in the `Dockerfile` and rebuild (~290 MB). PDF export additionally needs `texlive` and an engine such as `xelatex`. Mermaid diagrams load from jsDelivr/unpkg on first use, so they need outbound network access.

### Why not publish a port for the browser preview

The preview server listens on `127.0.0.1` with a kernel-assigned port (`listen(0, "127.0.0.1")`), and rejects requests whose `Host`/`Origin` headers are not `127.0.0.1:<that port>`. A `ports:` mapping forwards to the container's external interface, not to its loopback, so it cannot reach the server at all, and the port number is unknown until the watcher starts. Leave the compose file portless and get rendered output out of the container instead, either:

- with the `preview_export` tool writing HTML into a mounted path such as `/root/projects`, or
- by taking rendered files from the preview cache, which is `~/.pi/cache/markdown-preview/` inside the container and therefore `./pi-config/cache/markdown-preview/` on the host.

The token in a preview URL is dropped from the address bar after the first load, so a copied address bar URL does not open in another browser; use the page's **Copy link** instead.
