# Installation

Activity+ is a client-side app with a small Node server. You sign in to an existing Fediverse server from the login page; there is nothing to set up on the server side.

## Run it with bun

You need bun 1.3 or newer and Node 24 or newer (Vite runs on Node).

```sh
git clone https://github.com/Sythelux/ActivityPlus.git
cd ActivityPlus
bun install
bun run dev
```

Always use `bun run <script>`. Plain `bun build` is bun's own bundler, not this project's build.

| Script | What it does |
|---|---|
| `bun run dev` | Vite dev server, opens a browser |
| `bun run build` | Production build (Node adapter) |
| `bun run preview` | Serves the production build |
| `bun run test` | Vitest suite |
| `bun run test:server` | Server-response specs; run after `bun run build` |
| `bun run check` | Type and template check, type-ramp check, dash lint |
| `bun run lint:dashes` | Fails on em or en dashes in tracked text files |

`bun install` also points git at the `.githooks` folder, which enables the pre-commit dash check.

For local settings, copy `.env.example` to `.env.local`. See [Configuration](Configuration).

## Run the container

The same `Containerfile` works with Podman and Docker.

```sh
podman build -f Containerfile -t activityplus .
podman run --rm -p 3000:3000 \
  -e PUBLIC_ORIGIN=https://plus.example.org \
  activityplus
```

The image is a multi-stage build: bun installs and builds, then a `node:24-alpine` image runs `node build/index.js` as the `node` user on port 3000 (`PORT=3000`, `HOST=0.0.0.0`). It has a healthcheck that requests `/`.

The server keeps no user data and sets no cookies. Everything a user configures is stored in their browser (see the [FAQ](FAQ)).

Build with `--format docker` if you want the healthcheck kept; Podman only records it in the Docker image format.

### Publishing an image

`Scripts/publish-image.sh` builds the image and, with `--push`, pushes it. The registry defaults to a placeholder (`registry.example.com`), so set your own:

```sh
REGISTRY=ghcr.io REPOSITORY=<user>/activityplus \
  Scripts/publish-image.sh --push --tags "v0.9.1 latest"
```

Engines are podman (default), docker and buildah (`--engine`). Log in first with `podman login`, or export `CONTAINER_REGISTRY_USER` and `CONTAINER_REGISTRY_TOKEN`. The version comes from `package.json`, and a `sha-<short>` tag is always added. Develop-branch builds also take a `BUILD_COMMIT` build argument, which Settings > About shows next to the version. The branch and tag rules are in `RELEASING.md` in the repository.
