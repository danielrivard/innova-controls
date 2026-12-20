# Building innova-controls

This project uses `uv` and `pyproject.toml` (PEP 621) for dependency management and package building.

## Installing uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

See https://docs.astral.sh/uv/ for more details.

## Setting up the environment

Creates the virtualenv and installs all dependencies (runtime + `dev` and `sim` groups):

```bash
uv sync --all-groups
```

Available dependency groups:

- *(runtime)*: `aiohttp` — installed by default
- `dev`: testing tools (`pytest`)
- `sim`: Innova device simulator (`flask`, `black`)

To install only a subset:

```bash
uv sync                    # runtime only
uv sync --group dev        # runtime + dev
uv sync --all-groups       # everything
```

## Testing

This project has no unit test suite; `test_main.py` is an integration script
that requires a real Innova device or the local simulator.

1. Start the simulator (in a separate terminal):

   ```bash
   uv run --group sim simulator/app.py
   ```

2. Run the test script in another terminal:

   ```bash
   uv run python test_main.py
   ```

## Building the package

Generates the sdist + wheel distributions in `dist/`:

```bash
uv build
```

## Publishing to PyPI

Releases are automated through GitHub Actions (`.github/workflows/release.yml`)
using [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) — no
tokens or `~/.pypirc` credentials involved.

To cut a release:

1. Push the workflow file and make sure the GitHub repository has an
   environment named `pypi`.
2. On PyPI, add a *pending publisher* for this project: owner `danielrivard`,
   repo `innova-controls`, workflow `release.yml`, environment `pypi`.
3. Tag and push:

   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

The workflow then builds the sdist + wheel with `uv build` and publishes it
via OIDC. (Integration tests will be added to the workflow once a proper unit
test suite exists.)

### Manual publish (local)

If you need to publish by hand instead, note that `uv publish` does **not**
read `~/.pypirc` (unlike twine). Options:

- pass a token: `uv publish --token pypi-...` (or `UV_PUBLISH_TOKEN`)
- use the system keyring: `keyring set https://upload.pypi.org/legacy/ __token__`
- keep twine for uploads: `uvx twine upload dist/*`

## Migration notes (from setup.py/setup.cfg)

- `requirements.txt` and `requirements-build.txt` have been removed: runtime
  dependencies now live in `[project.dependencies]`, build/dev ones in
  `[dependency-groups]`.
- `uv.lock` pins exact versions for reproducible builds; commit it to the repo.
- No need for `setuptools`, `build`, `wheel` or `twine` anymore: `uv build` and
  `uv publish` replace them, and `hatchling` is the build backend declared in
  `[build-system]`.
