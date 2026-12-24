# workflows

Shared GitHub Actions workflow of the Think-Root apps.

`release-deploy.yml` runs the tests, makes a release, deploys it to the server and waits until the container is healthy. If it does not become healthy, the previous version is started again and the run fails.

- The version comes from the commit messages since the last release: `fix:` raises the patch, `feat:` the minor, a breaking change the major number. It can also be set by hand.
- Without such commits no release is made, and the current code is deployed under the last version.
- Once the deploy step has started, it runs to the end on the server, even if the run is cancelled or the connection is lost. Its output stays in `~/apps/.<app>.deploy.log`. The next deploy of the same app waits for it.
- Going back replaces the image, the code and `.env`. It does not undo changes that the new version made in a database.

## Usage

`.github/workflows/release-deploy.yml` in an app:

```yaml
name: Release and Deploy

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Version, X.Y.Z. Leave empty to take it from the commits."
        required: false
        type: string

permissions:
  contents: write
  issues: write
  pull-requests: write

jobs:
  release-deploy:
    uses: think-root/workflows/.github/workflows/release-deploy.yml@main
    with:
      version: ${{ inputs.version }}
    secrets:
      SSH_HOST: ${{ secrets.SSH_HOST }}
      SSH_USER: ${{ secrets.SSH_USER }}
      SSH_KEY: ${{ secrets.SSH_KEY }}
      ENV_PROD: ${{ secrets.ENV_PROD }}
```

The app needs:

- `go.mod`, `package.json` and `.releaserc.json` in the root;
- `docker-compose.app.yml` or `docker-compose.yml` with a service, a container and an image (`:latest`) named like the repository, and with a health check;
- the secrets `SSH_HOST`, `SSH_USER`, `SSH_KEY` and `ENV_PROD` (the content of `.env`).

The version is available to the build as `APP_VERSION`.
