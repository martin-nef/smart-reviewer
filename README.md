
## Run

You need docker to run this.

```sh
docker-compose up
```

## Development

Prerequisites

- NodeJS 25 - for frontend
- Ruby 3.4.13 - for backend
- Docker - for mongo

Run make - it'll install deps, spin up mongodb, and start both the frontend and backend servers

```sh
make
```

## Publishing images

On main, changes under `fe/` or `be/` publish that component for amd64 and
arm64. Editing the publish workflow builds both. Each package
(`ghcr.io/martin-nef/smart-reviewer-fe` and `ghcr.io/martin-nef/smart-reviewer-be`)
gets a full commit SHA tag. Only a current main build updates `:latest`.
The `build` label on a pull request publishes SHA tags only.
The workflow no longer commits to main.

Publishing does not deploy yet. The manifests in `deploy/` and
`docker-compose.yml` still use the old `ghcr.io/martin-nef/smart-reviewer`
images, which get no new builds. New code does not reach the running app or
`docker-compose up` until a follow-up change switches them to the new packages.
