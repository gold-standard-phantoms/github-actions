# Reusable GitHub Actions and Workflows

This repository contains reusable GitHub Actions and Workflows designed to be shared across multiple repositories within the Gold Standard Phantoms organisation.

The documentation site, `http://docs.internal/github-actions/` (office network or VPN, and a GSP sign-in), has this README and a reference page for every workflow and action, generated from their YAML. Agents can search it through the documentation server's MCP tools.

## Workflows

### `deploy-to-gsp-pypi.yml`

This workflow is designed to build and deploy a Python package to the Gold Standard Phantoms Private PyPI server.

**Usage:**

To use this workflow in your repository, create a workflow file (e.g., `.github/workflows/deploy.yml`) with the following content:

```yaml
name: Deploy to PyPI

on:
  push:
    branches:
      - main
  release:
    types: [created]

jobs:
  deploy_job:
    name: Deploy Package
    uses: gold-standard-phantoms/github-actions/.github/workflows/deploy-to-gsp-pypi.yml@main # Replace 'main' with a tag or commit SHA for production
    with:
      python_version: "3.11" # Replace with the version of Python you want to use for testing and linting
      # ruff_version: "0.9.10" # Optional: Override the version from uv.lock
      # mypy_version: "1.15.0" # Optional: Override the version from uv.lock (only used when mypy is enabled)
      # uv_lock_path: "./backend/uv.lock" # Optional: Custom path for monorepos
      # working_directory: "./backend" # Optional: Working directory for monorepos
      # use_dvc: true # Whether to use DVC to pull data. Expects AWS credentials to be set in the repository secrets.
      # dvc_version: "3.55.2" # Optional: Specific DVC version (defaults to latest)
      # use_private_pypi: true # Whether to use the private GSP PyPI server (default: true)
      # mypy: true # Whether to run MyPy static type checking (default: false)
    secrets: inherit
```

**Secrets Required in Calling Repository:**

The calling repository (the repository where you use this workflow) must have the following secrets defined:

*   `PRIVATE_PYPI_USERNAME`:  Username for the private PyPI server.
*   `PRIVATE_PYPI_PASSWORD`: Password or token for the private PyPI server.
*   `PRIVATE_PYPI_URL`: URL of the private PyPI server.

**Tool Version Management:**

By default, the workflows will automatically use the versions of `ruff` and `mypy` specified in your project's `uv.lock` file. This ensures consistency between your local development environment and CI/CD. You can:

- Override tool versions by explicitly setting `ruff_version` or `mypy_version`
- Specify a custom `uv.lock` path for monorepo setups using `uv_lock_path`
- Set a custom working directory for monorepo projects using `working_directory`
- If no `uv.lock` is found or the tools aren't present in it, the workflows will use the latest versions

**Monorepo Support:**

For monorepo projects where your Python package is not in the repository root, use the `working_directory` parameter to specify the path to your Python project. This parameter is supported by both `deploy-to-gsp-pypi.yml` and `python-test.yml` workflows

**Workflow Details:**

The `deploy-to-gsp-pypi.yml` workflow internally performs the following steps:

1.  **Runs Tests:** Calls the `python-test.yml` reusable workflow to execute linting, commit checks, and tests.
2.  **Builds Package:** Builds the Python package using `pyproject-build`.
3.  **Deploys to PyPI:** Uploads the built package to the private PyPI server using `twine`.

### `python-test.yml`

This workflow is a reusable workflow that performs linting, commit checks, and runs Python tests.

**Usage:**

To use this workflow to run tests on push events in your repository (excluding the `main` branch, which is typically handled by the deployment workflow), create a workflow file (e.g., `.github/workflows/push-tests.yml`) with the following content:

```yaml
name: Run Tests on Push

on:
  push:
    branches:
      - "**"
      - "!main"

jobs:
  test_job:
    name: Run Push Tests
    uses: gold-standard-phantoms/github-actions/.github/workflows/python-test.yml@main # Replace 'main' with a tag or commit SHA for production
    with:
      python_version: "3.11" # Replace with the version of Python you want to use for testing and linting
      # ruff_version: "0.9.10" # Optional: Override the version from uv.lock
      # mypy_version: "1.15.0" # Optional: Override the version from uv.lock (only used when mypy is enabled)
      # uv_lock_path: "./backend/uv.lock" # Optional: Custom path for monorepos
      # working_directory: "./backend" # Optional: Working directory for monorepos
      # use_dvc: true # Whether to use DVC to pull data. Expects AWS credentials to be set in the repository secrets.
      # dvc_version: "3.55.2" # Optional: Specific DVC version (defaults to latest)
      # use_private_pypi: true # Whether to use the private GSP PyPI server (default: true)
      # mypy: true # Whether to run MyPy static type checking (default: false)
      # docs: true # Whether to evaluate mkdocs builds without error (default: false)
      # lfs: true # Whether to enable git Large File Storage access from the test (default: false)
    secrets: inherit
```

**Secrets Required in Calling Repository:**

The calling repository must have the following secret defined:

*   `PRIVATE_PYPI_PASSWORD`:  This secret is used to construct the PyPI index URL for testing against the private PyPI server.

**Workflow Details:**

The `python-test.yml` workflow internally performs the following jobs:

1.  **Lint Checks:** Runs linting and formatting checks using `ruff`.
2.  **Commit Checks:** Checks if commit messages follow the Conventional Commits specification.
3.  **Static Analysis (optional):** Runs `mypy` static type checking when `mypy: true` is set.
4.  **Tests:** Runs Python tests using `tox`.
5.  **Documentation Check (optional):** Validates `mkdocs` builds when `docs: true` is set.


### `dependency-vulnerability-check.yml`

This workflow performs security checks on Python dependencies using `pip-audit` to identify known vulnerabilities in your project's dependencies.

**Usage:**

To use this workflow in your repository, create a workflow file (e.g., `.github/workflows/dependency-vulnerability-check.yml`) with the following content:

```yaml
name: Dependency Vulnerability Check

on:
  push:
    branches:
      - "**"
  pull_request:
    branches:
      - main
  schedule:
    - cron: '0 0 * * 1'  # Run weekly on Mondays at midnight UTC

jobs:
  dependency_vulnerability_check:
    name: Check Dependency Vulnerabilities
    uses: gold-standard-phantoms/github-actions/.github/workflows/dependency-vulnerability-check.yml@main # Replace 'main' with a tag or commit SHA for production
    with:
      python_version: "3.11" # Replace with the version of Python you want to use
      # working_directory: "./backend" # Optional: Working directory for monorepos
      # pip_audit_version: "2.6.1" # Optional: Specific version of pip-audit (defaults to latest)
      # use_private_pypi: true # Whether to use the private GSP PyPI server (default: true)
    secrets: inherit
```

**Workflow Details:**

The `dependency-vulnerability-check.yml` workflow performs the following steps:

1.  **Generates Requirements:** Uses `uv` to compile requirements from `pyproject.toml` or generates them from installed packages.
2.  **Installs pip-audit:** Installs the `pip-audit` tool in a virtual environment.
3.  **Runs Security Scan:** Scans all dependencies for known security vulnerabilities.
4.  **Uploads Artefacts:** Saves the generated `requirements.txt` file as a workflow artefact for review.

**Parameters:**

- `python_version`: Python version to use (default: "3.12")
- `working_directory`: Working directory for monorepo projects (default: ".")
- `pip_audit_version`: Specific version of pip-audit to use (defaults to latest)
- `use_private_pypi`: Whether to use the private GSP PyPI server (default: true). Requires `PRIVATE_PYPI_PASSWORD` secret when enabled.

**Note:** The workflow will always fail if vulnerabilities are discovered. This ensures that security issues are addressed before code is merged.

**Scheduled Checks:**

It's recommended to run this workflow on a schedule (e.g., weekly) to catch newly discovered vulnerabilities in your dependencies, even when no code changes are made.


### `deploy-docs.yml`

Builds a project's MkDocs site and publishes it to the GSP documentation server,
`http://docs.internal/<project>/<version>/` (office network or VPN, and a Keycloak sign-in, to
read; uploads go to `https://docs.gsplabs.com/api/v1/`). An admin
of the server creates the project and a publish key; store the key as the repository secret
`GSP_DOCS_KEY`. The full how-to is in the docs-server repository (`docs/howto-publish.md`).

```yaml
name: Documentation

on:
  push:
    branches: [main]    # publishes "dev"
    tags: ["v*"]        # v1.2.0 publishes "1.2.0" and moves "latest"

jobs:
  docs:
    uses: gold-standard-phantoms/github-actions/.github/workflows/deploy-docs.yml@v0.6.1
    with:
      project: veriflux-core
    secrets:
      GSP_DOCS_KEY: ${{ secrets.GSP_DOCS_KEY }}
      PRIVATE_PYPI_PASSWORD: ${{ secrets.PRIVATE_PYPI_PASSWORD }}
```

Inputs: `project` (required), `version` and `aliases` (empty: from the tag, or `dev` for a branch),
`build_command` (default `uv run --frozen mkdocs build --strict`), `site_dir` (`site`),
`working_directory` (`.`), `python_version` (`3.12`), `use_private_pypi` (`true`),
`fetch_depth` (`0`), `dry_run` (`false`), `server_url`. Output: `url`.

The site is built in one job and published from a second. The build job never has the key,
and the publish job runs only the `publish-docs` action on the downloaded files. Neither job
runs for pull requests. Third-party actions are pinned by commit SHA.

### `deploy-pages.yml`

Builds a project's MkDocs site and deploys it to the repository's GitHub Pages site, for
projects that publish there as well as to the documentation server. A GitHub Pages site is
public, even from a private repository, unless the organisation has private Pages (Enterprise
Cloud).

The two hosts need different `site_url`s (canonical links, `sitemap.xml` and the 404 page are
built from it), so each workflow builds its own copy. Make `mkdocs.yml` read it from the
environment, with the documentation server as the default:

```yaml
site_url: !ENV [SITE_URL, "http://docs.internal/<project>/"]
```

`deploy-docs.yml` leaves `SITE_URL` unset and gets the default; `deploy-pages.yml` sets it to the
Pages address, and fails if the built `sitemap.xml` shows the site was built for another URL. If
the repository uses pre-commit's `check-yaml` hook, give it `args: [--unsafe]` for the `!ENV` tag.

```yaml
name: Documentation

on:
  push:
    branches: [main]
    tags: ["v*"]

jobs:
  docs:
    uses: gold-standard-phantoms/github-actions/.github/workflows/deploy-docs.yml@v0.6.1
    with:
      project: qmri
    secrets:
      GSP_DOCS_KEY: ${{ secrets.GSP_DOCS_KEY }}
      PRIVATE_PYPI_PASSWORD: ${{ secrets.PRIVATE_PYPI_PASSWORD }}

  pages:
    # Pages holds one version: deploy main (or use startsWith(github.ref, 'refs/tags/v')
    # to deploy releases only).
    if: github.ref == 'refs/heads/main'
    uses: gold-standard-phantoms/github-actions/.github/workflows/deploy-pages.yml@v0.6.1
    permissions:
      contents: read
      pages: write
      id-token: write
    secrets:
      PRIVATE_PYPI_PASSWORD: ${{ secrets.PRIVATE_PYPI_PASSWORD }}
```

The calling job must grant `pages: write` and `id-token: write` as above; a reusable workflow
cannot give itself more than its caller allows. In the repository, set *Settings → Pages →
Source* to **GitHub Actions**. The deploy job runs in the repository's `github-pages`
environment, and that environment's branch rules decide which refs may deploy (*Settings →
Environments → github-pages → Deployment branches and tags*). If the ref isn't allowed, the job
fails with *Branch "main" is not allowed to deploy to github-pages due to environment protection
rules*: add the branch, or a `v*` tag rule to deploy from tags, then re-run the failed job.

Inputs: `site_url` (empty: `https://<owner>.github.io/<repository>/`), `build_command`
(default `uv run --frozen mkdocs build --strict`, run with `SITE_URL` set), `site_dir` (`site`),
`working_directory` (`.`), `python_version` (`3.12`), `use_private_pypi` (`true`),
`fetch_depth` (`0`). Output: `url`.

As with `deploy-docs.yml`, the build job (the repository's code and its MkDocs plugins) never
holds the Pages token; the deploy job runs only `actions/deploy-pages`. Neither job runs for pull
requests. A repository moving from `mkdocs gh-deploy` replaces its old workflow, which ran the
build with `contents: write`. Its `github-pages` environment, created for the old setup, may still
allow only the `gh-pages` branch: qmri's did, so add `main` before the first run. Delete
`gh-pages` once the first deployment has worked.


## Actions

This repository also contains reusable GitHub Actions that are used by the workflows and can be used independently if needed.  For detailed documentation on each action (inputs, outputs, and usage examples), please refer to the `action.yml` file within each action's directory.

*   `build-and-deploy-pypi`: Builds and deploys a Python package to PyPI.
*   `check-docs`: Validates that documentation builds successfully using `mkdocs`.
*   `publish-docs`: Uploads a built site to the GSP documentation server with a project key (`gsp_docs.py`, standard library only; a copy of docs-server's `client/gsp_docs.py`).
*   `commit-check`: Checks commit messages against the Conventional Commits specification.
*   `dependency-vulnerability-check`: Scans Python dependencies for known security vulnerabilities using `pip-audit`.
*   `lint`: Runs `ruff` linting and formatting checks.
*   `setup-and-test`: Sets up a Python environment and runs tests using `tox`.
*   `setup-python`: Sets up a Python environment with `uv` and configures PyPI index URLs.
*   `static-analysis`: Runs `mypy` static type checking with version auto-detection from `uv.lock`.

## Versioning and Stability

**Important:** When using these reusable workflows and actions in production, **always use tags or commit SHAs instead of branch names like `main`**.  Using branch names can lead to unpredictable behaviour if the `main` branch of this `github-actions` repository is updated with breaking changes.

**Example using tags:**

```yaml
uses: gold-standard-phantoms/github-actions/.github/workflows/deploy-to-gsp-pypi.yml@v1.0.0 # Using a version tag
```

We recommend using tags in your workflow `uses:` statements to ensure stability and reproducibility. Check the [releases](https://github.com/gold-standard-phantoms/github-actions/releases) for the latest version.

## Self-test (CI for this repository)

`.github/workflows/self-test.yml` runs on every branch push and on pull requests to `main`. The **`Self Test`** job is the check to require on `main`; it fails unless every other job succeeded.

*   **Lint Workflows and Actions**: `actionlint` (with `shellcheck`) over the workflows, and a schema check of every composite `action.yml`.
*   **Reusable python-test**: calls this branch's `python-test.yml` against the fixture project in `tests/fixtures/python-project/`. The workflow pins its composite actions to a release tag, so this job tests the branch's workflow with the *tagged* actions.
*   **Composite Actions (branch)**: runs this branch's `setup-python`, `lint`, `static-analysis`, `setup-and-test` and `commit-check` directly against the same fixture. Actions that nest `setup-python` still fetch it at the release tag.

**Release branches:** the release commit moves every `gold-standard-phantoms/github-actions/...@vX.Y.Z` reference to the new tag, which does not exist until the release is merged. On branches named `chore/prepare-vX.Y.Z` or `release/vX.Y.Z`, the two Python jobs are therefore skipped, because neither can resolve its actions. `Self Test` accepts those two skips on release branches only. On any other branch, a skipped job fails it. The lint and schema job still runs. The release flow is:

1.  Merge the release pull request (rebase merge).
2.  Tag the merged commit on `main` (`gh release create vX.Y.Z`).
3.  The next pull request runs both Python jobs again, now against the new tag.

Between steps 1 and 2, other repositories that call `@main` cannot resolve the new tag either, so tag straight after merging.

---

For any questions or issues, please refer to the documentation for individual workflows and actions or contact the Gold Standard Phantoms Platform team.