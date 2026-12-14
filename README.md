# Portfolio Worker

Python-based worker component for the Portfolio Platform.

This repository contains the independently executable Worker application. It is being developed incrementally to support background-processing responsibilities within the Portfolio Platform.

## 1. Current Implementation

The Worker currently includes:

- An installable Python package using the `src/` layout.
- A module entry point executable through `python -m portfolio_worker`.
- Environment configuration and validation.
- Automated configuration and execution tests using pytest.
- Reproducible dependency installation through `uv` and a committed lockfile.
- Python package build configuration using Hatchling.
- A multi-stage Docker build for standalone execution.
- A production-oriented Python virtual environment without development dependencies.
- Non-root container execution using UID/GID 10001.

**Not implemented yet:** Background job processing, task queues, job scheduling, external service integrations, or continuous worker execution.

The current entry point validates the environment, prints a startup message, and exits successfully.

The Worker can run independently using either the local Python development environment or Docker.

## 2. Prerequisites

| Tool | Requirement | Purpose |
|---|---|---|
| Git | Recent supported version | Clone the repository |
| Python | 3.13 or newer | Application runtime |
| uv | Recent compatible version | Python and dependency management |
| Docker | Docker Engine or Docker Desktop with Linux container support | Container build and execution |

Python can be installed and managed through `uv`, so a separate system-wide installation is not required.

For Docker-only execution, Python and uv do not need to be installed on the host.

### Installing prerequisites

**macOS**

If Homebrew is installed:

```bash
brew install git uv
```

Then install Python:

```bash
uv python install 3.13
```

Homebrew installation instructions: https://brew.sh/

For container execution, install Docker Desktop using the [official Docker documentation](https://docs.docker.com/get-docker/).

**Linux**

Install Git using your distribution's package manager.

Install uv using the official instructions:

https://docs.astral.sh/uv/getting-started/installation/

Then:

```bash
uv python install 3.13
```

For container execution, install Docker Engine or an appropriate Docker Desktop installation.

**Windows**

Install Git and uv using their official installation guides:

- Git: https://git-scm.com/install/
- uv: https://docs.astral.sh/uv/getting-started/installation/

Install Python:

```powershell
uv python install 3.13
```

For Docker-based execution, use Docker Desktop with a supported Linux container backend.

### Verify prerequisites

For local Python development:

```bash
git --version
uv --version
uv python list --only-installed
```

Confirm that a compatible Python interpreter is available.

For Docker:

```bash
docker --version
docker info
```

Ensure the Docker daemon is available before attempting to build or run containers.

**Platform validation:** Local Python setup and Docker execution have been verified on macOS. Linux and Windows instructions are provided for portability but have not been independently validated.

## 3. Clone and Install

Clone the repository:

```bash
git clone https://github.com/Abishek2905/portfolio-worker.git
cd portfolio-worker
```

Install dependencies:

```bash
uv sync --locked
```

This command creates the project virtual environment if needed and installs the dependencies specified in `uv.lock`.

The project's required Python version is declared in `pyproject.toml`.

The virtual environment is managed automatically by `uv`, so manual activation is unnecessary.

For Docker-only execution, host-side dependency installation is unnecessary because the Docker build installs the required dependencies and Worker package.

## 4. Environment Configuration

The Worker uses `PORTFOLIO_ENV` to determine its runtime environment.

| Value | Description |
|---|---|
| `development` | Local development |
| `test` | Test execution |
| `production` | Production environment identifier |

If the variable is absent, the Worker defaults to `development`.

Values are normalized by removing surrounding whitespace and converting them to lowercase.

Unsupported or explicitly empty values raise `ValueError`.

### Setting the environment

On macOS or Linux:

```bash
PORTFOLIO_ENV=test uv run python -m portfolio_worker
```

On Windows PowerShell:

```powershell
$env:PORTFOLIO_ENV = "test"
uv run python -m portfolio_worker
```

### Environment example file

The repository includes `.env.example` documenting the supported configuration values.

The Worker uses `os.getenv()` and does not automatically load `.env` or `.env.example`.

Creating either file alone does not configure the running process. Supply environment variables to the process using your shell or process manager.

Local environment files are excluded from Git through `.gitignore`, while `.env.example` remains trackable.

Do not commit credentials, tokens, passwords, or other secrets.

Selecting `production` does not itself configure production infrastructure or enable production background processing.

### Docker environment configuration

The container uses the same `PORTFOLIO_ENV` configuration as the local application.

When the environment variable is omitted, it defaults to `development`.

To supply an environment value to the container, use Docker's `-e` option:

```bash
docker run --rm \
  -e PORTFOLIO_ENV=test \
  portfolio-worker:port15
```

Expected output:

```text
Portfolio worker started in test environment
```

The Dockerfile does not hardcode a specific value for `PORTFOLIO_ENV`.

This preserves the existing environment-driven configuration behavior.

Invalid configuration is expected to produce a diagnostic failure and a nonzero process exit code.

## 5. Run the Worker

Execute the Worker:

```bash
uv run python -m portfolio_worker
```

Expected output when `PORTFOLIO_ENV` is unset:

```text
Portfolio worker started in development environment
```

Run using the test environment:

```bash
PORTFOLIO_ENV=test uv run python -m portfolio_worker
```

Expected output:

```text
Portfolio worker started in test environment
```

The Worker currently prints the selected environment and exits with status code `0` on successful execution.

It does not remain active or process jobs.

### Invalid environment

Running with an unsupported environment value results in a `ValueError`.

For example:

```bash
PORTFOLIO_ENV=invalid uv run python -m portfolio_worker
```

The command should fail with a nonzero exit status and report an invalid `PORTFOLIO_ENV`.

### Worker lifecycle

The current Worker is deliberately short-lived.

Its execution consists of:

1. Start the Python module.
2. Read and validate `PORTFOLIO_ENV`.
3. Print the environment-specific startup message.
4. Exit with status code `0` if successful.
5. Exit with a nonzero code when invalid configuration prevents execution.

This lifecycle is intentional.

A successful Worker execution does not require a continuously running process.

Background processing, queues, and long-running execution will be introduced only when corresponding functionality is implemented.

## 6. Automated Testing

Run the complete test suite:

```bash
uv run pytest -v
```

For concise output:

```bash
uv run pytest -q
```

The current tests cover:

- Default environment selection.
- Normalization of supported environment values.
- Rejection of invalid environment values.
- Successful execution of the module entry point.
- Expected Worker startup output.
- Failure behavior when the environment is invalid.

Latest verified local result:

```text
...... [100%]
6 passed in 0.03s
```

All six existing tests passed during PORT-15 validation using the local Python development environment.

Automated tests are maintained in the repository's development environment.

The production container intentionally excludes pytest.

## 7. Dependency and Package Management

Application dependencies and development dependencies are declared in `pyproject.toml`.

The committed `uv.lock` file records the resolved dependency versions.

Use:

```bash
uv sync --locked
```

to reproduce the locked development environment.

Hatchling is configured as the package build backend.

The Worker currently has no third-party runtime dependencies.

Future dependencies should be added only when required by implemented functionality, with the lockfile updated accordingly.

### Development and runtime dependencies

The current dependency configuration includes:

```toml
[project]
name = "portfolio-worker"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[dependency-groups]
dev = [
    "pytest>=9.1.1",
]
```

The `dev` dependency group contains testing tools that are unnecessary for normal Worker execution.

The Docker build excludes that group from the production virtual environment.

### Reproducible dependency installation

The Docker builder first executes:

```bash
uv sync --locked --no-dev --no-install-project
```

This:

- Uses the committed lockfile.
- Excludes development dependencies.
- Defers installation of the current Worker package.

After the source files are copied, the builder executes:

```bash
uv sync --locked --no-dev --no-editable
```

This installs the Worker as a regular package within the virtual environment rather than relying on an editable reference to the original source directory.

The final runtime image does not require uv, pytest, or the original source checkout.

## 8. Docker Containerization

PORT-15 introduces a multi-stage Docker build for the existing Worker application.

The objective is to provide a reproducible container image that executes the current Worker module without introducing unimplemented background-processing functionality.

The container uses Python 3.13 slim and the locked uv dependency environment.

### Docker build architecture

The Dockerfile contains two stages:

| Stage | Responsibility |
|---|---|
| `builder` | Install locked dependencies and the Worker package |
| `runtime` | Execute the installed Worker using a non-root account |

The builder and runtime stages use the same Python image family.

The final runtime image does not include the complete development environment.

### Builder stage

The builder stage:

- Uses `python:3.13-slim`.
- Sets `/app` as the working directory.
- Copies uv executables from the pinned `ghcr.io/astral-sh/uv:0.9.17` image.
- Copies `pyproject.toml` and `uv.lock`.
- Synchronizes non-development dependencies.
- Copies the Worker source directory.
- Installs the Worker package in non-editable mode.

Separating dependency installation from source installation allows Docker to reuse cached dependency layers when only application source files change.

### Runtime stage

The runtime stage:

- Uses a fresh `python:3.13-slim` image.
- Sets `/app` as the working directory.
- Copies `/app/.venv` from the builder stage.
- Adds `/app/.venv/bin` to `PATH`.
- Creates a non-root `appuser` account with UID 10001.
- Runs the application using `python -m portfolio_worker`.

The runtime does not require the original `/app/src` directory.

### Dockerfile

The PORT-15 Dockerfile is:

```dockerfile
FROM python:3.13-slim AS builder
WORKDIR /app

COPY --from=ghcr.io/astral-sh/uv:0.9.17 /uv /uvx /usr/local/bin/

COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project

COPY src/ ./src/
RUN uv sync --locked --no-dev --no-editable

FROM python:3.13-slim AS runtime
WORKDIR /app

COPY --from=builder /app/.venv /app/.venv

ENV PATH="/app/.venv/bin:$PATH"

RUN useradd --uid 10001 --no-create-home appuser
USER appuser

CMD ["python", "-m", "portfolio_worker"]
```

The Dockerfile is located in the repository root.

### Build-context exclusions

The repository includes `.dockerignore` to prevent unnecessary local files from entering the Docker build context.

Excluded files include:

- Local virtual environments.
- Python bytecode and caches.
- pytest, mypy, and Ruff caches.
- Build and distribution outputs.
- Test coverage artifacts.
- Git metadata.
- Local environment files and potential secrets.
- Editor and operating-system files.

The following required build files remain available:

- `pyproject.toml`
- `uv.lock`
- `src/`
- `Dockerfile`

### Build the image

From the repository root:

```bash
docker build --progress=plain -t portfolio-worker:port15 .
```

Command behavior:

| Argument | Purpose |
|---|---|
| `docker build` | Build a container image |
| `--progress=plain` | Display detailed build output |
| `-t portfolio-worker:port15` | Name and tag the image |
| `.` | Use the current repository as the build context |

Docker reads `.dockerignore`, builds the Python package in the builder stage, and creates the runtime image.

### Verify the image

```bash
docker images portfolio-worker
```

Initial PORT-15 validation produced:

| Property | Result |
|---|---|
| Repository | `portfolio-worker` |
| Tag | `port15` |
| Image ID | `e7aaee472775` |
| Reported image size | 202 MB |

These values reflect one local build. Image identifiers and sizes can change when images are rebuilt or base images are updated.

### Run the Worker container

Execute:

```bash
docker run --rm portfolio-worker:port15
```

Expected output:

```text
Portfolio worker started in development environment
```

The container should complete execution and exit successfully.

Docker's `--rm` option removes the container after it exits.

### Validate the default environment and exit code

Run:

```bash
docker run --rm portfolio-worker:port15
echo "Exit code: $?"
```

Expected:

```text
Portfolio worker started in development environment
Exit code: 0
```

The exit-code check must run immediately after the Docker command because `$?` refers to the most recently executed command.

An exit code of `0` indicates successful completion.

### Validate the test environment

Run:

```bash
docker run --rm \
  -e PORTFOLIO_ENV=test \
  portfolio-worker:port15
```

Expected:

```text
Portfolio worker started in test environment
```

To verify the exit code:

```bash
docker run --rm \
  -e PORTFOLIO_ENV=test \
  portfolio-worker:port15

echo "Exit code: $?"
```

Expected exit code: `0`.

The test-environment startup output was verified during PORT-15 validation. Its exit code was not separately captured in the reported terminal output.

### Validate invalid environment handling

Run:

```bash
docker run --rm \
  -e PORTFOLIO_ENV=invalid \
  portfolio-worker:port15

echo "Exit code: $?"
```

Expected diagnostic:

```text
ValueError: Invalid PORTFOLIO_ENV: invalid. Expected development, test, or production.
```

Expected exit code: nonzero.

During PORT-15 validation, the invalid environment produced the expected `ValueError`, and the reported exit code was `1`.

The container must not silently accept unsupported environment values.

### Validate non-root execution

The Dockerfile creates an application user:

```dockerfile
RUN useradd --uid 10001 --no-create-home appuser
USER appuser
```

Verify the runtime identity:

```bash
docker run --rm \
  --entrypoint id \
  portfolio-worker:port15
```

Observed output:

```text
uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)
```

This confirms the default container runtime identity is non-root.

Running as an unprivileged user reduces unnecessary privilege exposure but does not by itself guarantee complete container security.

### Validate the Python virtual environment

Run:

```bash
docker run --rm \
  --entrypoint python \
  portfolio-worker:port15 \
  -c "import sys; print(sys.executable); print(sys.version)"
```

The runtime Python executable should be:

```text
/app/.venv/bin/python
```

During PORT-15 validation, the image reported Python 3.13.18.

This demonstrates that the virtual environment is being used instead of an unrelated system Python interpreter.

### Verify development dependencies are excluded

The Worker uses pytest for development testing.

It should not be installed in the production runtime environment.

Run:

```bash
docker run --rm \
  --entrypoint python \
  portfolio-worker:port15 \
  -c "import importlib.util; print('pytest installed:', importlib.util.find_spec('pytest') is not None)"
```

Expected:

```text
pytest installed: False
```

This result was confirmed during PORT-15 validation.

### Why not use `pip show pytest`?

The uv-managed virtual environment does not necessarily contain pip.

During validation, running:

```bash
python -m pip show pytest
```

inside the container produced:

```text
No module named pip
```

This indicates that pip is unavailable in the virtual environment. It does not independently establish whether pytest is installed.

Using `importlib.util.find_spec()` provides a direct check of whether pytest is importable.

### Verify the original source directory is excluded

The final runtime image should not depend on the builder's original `/app/src` directory.

Run:

```bash
docker run --rm \
  --entrypoint sh \
  portfolio-worker:port15 \
  -c 'test ! -d /app/src && echo "PASS: Source directory excluded"'
```

Expected:

```text
PASS: Source directory excluded
```

This check passed during PORT-15 validation.

The Worker was also successfully executed from its installed package location under:

```text
/app/.venv/lib/python3.13/site-packages/portfolio_worker/
```

This confirms that the runtime package works without the original source checkout.

### Container lifecycle and exit behavior

Unlike the Web and API components, the Worker does not currently listen on a network port or run continuously.

Its intended lifecycle is:

1. Docker starts the container.
2. Python imports the installed Worker module.
3. The Worker validates its environment.
4. The Worker prints a startup message.
5. The process exits.

On valid configuration, the expected exit code is `0`.

On invalid configuration, the expected exit code is nonzero.

A stopped Worker container is not automatically a failure.

Container health should be assessed through its execution result and expected exit behavior rather than continuous uptime.

The Dockerfile intentionally does not define an `EXPOSE` instruction or an HTTP health endpoint.

### Docker validation summary

The following results were recorded during PORT-15 development:

| Validation | Result |
|---|---|
| Docker image build | PASS |
| Default environment execution | PASS |
| Default environment exit code | PASS — 0 |
| Explicit test environment output | PASS |
| Invalid environment diagnostics | PASS |
| Invalid environment exit code | PASS — 1 |
| Non-root runtime identity | PASS — UID/GID 10001 |
| Python executable path | PASS |
| Python version | PASS — 3.13.18 |
| pytest excluded from runtime | PASS |
| Original source directory excluded | PASS |
| Installed Worker executable | PASS |
| Existing pytest suite | PASS — 6 tests |

These validations establish the current Worker's standalone container behavior.

They do not demonstrate background job processing, task queues, database connectivity, Docker Compose integration, or production deployment readiness.

Those capabilities remain outside PORT-15.

## 9. Troubleshooting

### `uv` is not found

Ensure uv is installed and accessible in your terminal's PATH.

Refer to the installation instructions in Section 2.

For Docker execution, uv is only needed during the builder stage and does not have to be installed on the host or final runtime image.

### Python version is incompatible

Check the installed Python interpreters:

```bash
uv python list --only-installed
```

Install Python 3.13 if needed:

```bash
uv python install 3.13
```

For Docker builds, verify that the Dockerfile uses a compatible Python base image.

### Dependencies fail to install

Ensure you're in the repository root and that both `pyproject.toml` and `uv.lock` are present.

Review the error before modifying the lockfile.

For Docker builds, inspect the output from:

```bash
docker build --progress=plain -t portfolio-worker:port15 .
```

### `No module named portfolio_worker`

For local development, synchronize dependencies:

```bash
uv sync --locked
```

Then execute:

```bash
uv run python -m portfolio_worker
```

For Docker, confirm the builder includes:

```dockerfile
COPY src/ ./src/
RUN uv sync --locked --no-dev --no-editable
```

Confirm the runtime includes:

```dockerfile
COPY --from=builder /app/.venv /app/.venv
ENV PATH="/app/.venv/bin:$PATH"
```

Rebuild the image after correcting configuration errors.

### Invalid `PORTFOLIO_ENV`

Check that the environment variable is one of:

- `development`
- `test`
- `production`

An explicitly empty or unsupported value is invalid.

For Docker, pass the value using:

```bash
docker run --rm \
  -e PORTFOLIO_ENV=test \
  portfolio-worker:port15
```

### Changes to `.env` have no effect

The Worker does not automatically load local `.env` files.

Supply environment variables directly to the process.

For Docker, use `-e` or another explicitly configured environment-injection mechanism.

### Worker exits immediately

This is the expected behavior of the current implementation.

Continuous processing and background job execution have not yet been implemented.

Check the container exit code and stdout/stderr output to distinguish successful execution from failures.

### Docker build fails

Verify:

```bash
docker --version
docker info
```

Then rebuild with detailed output:

```bash
docker build --progress=plain -t portfolio-worker:port15 .
```

Common causes include:

- Docker daemon unavailable.
- Invalid Dockerfile syntax.
- Incorrect Python image tag.
- Unavailable uv source image.
- Lockfile inconsistency.
- Missing `pyproject.toml`, `uv.lock`, or `src/`.
- Python package installation failures.

Review the actual failure rather than bypassing dependency or build validation.

### pytest is unavailable inside the container

This is intentional.

The Docker build uses:

```bash
uv sync --locked --no-dev --no-editable
```

The `--no-dev` option excludes the development dependency group containing pytest.

Run automated tests from the local development environment:

```bash
uv run pytest -q
```

Do not add pytest to the runtime image solely to execute the existing tests.

### Runtime cannot locate the Worker package

Ensure the project is installed in non-editable mode during the builder stage.

Verify that `/app/.venv` is copied into the runtime image.

The original `/app/src` directory is intentionally excluded from the runtime.

### Container runs as the wrong user

Verify the Dockerfile includes:

```dockerfile
RUN useradd --uid 10001 --no-create-home appuser
USER appuser
```

Check the effective runtime identity:

```bash
docker run --rm \
  --entrypoint id \
  portfolio-worker:port15
```

Expected UID:

```text
10001
```

### Tests fail

Run:

```bash
uv run pytest -v
```

Inspect failing tests and resolve the underlying issue.

Do not bypass existing tests to make containerization appear successful.

## 10. Repository Responsibilities

| Repository | Responsibility |
|---|---|
| `portfolio-worker` | Background-processing component |
| `portfolio-api` | Backend APIs and application logic |
| `portfolio-web` | Frontend application |
| `portfolio-platform` | Cross-repository orchestration and integration setup |

Each repository owns its component-specific configuration, dependencies, source code, and tests.

The `portfolio-worker` repository owns its Dockerfile and Worker runtime configuration.

The `portfolio-platform` repository owns cross-repository orchestration and integration setup.

This separation preserves component ownership and prevents the orchestration repository from becoming a shared application-code repository.

## 11. Development Roadmap

Future Worker capabilities will be introduced incrementally through the Portfolio Platform backlog.

Planned areas include background task execution and integration with other platform components.

PORT-15 establishes the Worker's independently executable Docker container.

The initial container supports:

- Locked dependency installation.
- A non-editable package installation.
- Environment-driven execution.
- Diagnostic configuration failures.
- Non-root runtime operation.
- Predictable successful process termination.

Future system integration work includes Docker Compose orchestration with the Web, API, and PostgreSQL components.

The Worker's current one-shot lifecycle must not be replaced with invented background processing simply to keep its container running.

This README documents the current executable baseline rather than functionality that has not yet been implemented.

Implementation progress and validation evidence are tracked in Jira comments, GitHub pull requests, and the existing Portfolio Platform Confluence roadmap.
