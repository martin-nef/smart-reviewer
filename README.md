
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

Flux deploys each component with `:latest` and `imagePullPolicy: Always`.
When the package digest changes, nefcloud's image-rollout service restarts
only the matching Deployment. Kubernetes waits for the new pod to serve
`/` (frontend) or `/up` (backend) before retiring the old pod.
To roll back, pin the affected image to a known good SHA tag in
`deploy/deployment-fe.yaml` or `deploy/deployment-be.yaml`. Restore
`:latest` to resume automatic rollouts.
