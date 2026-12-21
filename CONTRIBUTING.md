# Contributing to django-tags-input

Bug reports, code and documentation contributions are welcome. Using the
development version and reporting what breaks helps too.

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/django-tags-input/issues) first, then open
a [new issue](https://github.com/wolph/django-tags-input/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/django-tags-input/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

Please include the relevant `TAGS_INPUT_MAPPINGS` entry and the model it
points at.

## Setting up

```bash
git clone git@github.com:<YOU>/django-tags-input.git
cd django-tags-input
uv sync --all-groups
uv run lefthook install
```

`uv sync --all-groups` installs the package in editable mode together with the
test, docs and dev tooling. `lefthook install` sets up the git hooks: Ruff and
codespell run on commit, Ruff, mypy and a quick test run on push.

## Running the tests

The quick loop during development:

```bash
uv run pytest                 # tests with the 100% coverage gate
uv run ruff check . && uv run ruff format --check .
uv run python tools/check_types.py mypy
uv run python tools/check_types.py pyright
uv run python tools/check_types.py pyrefly
uv run codespell
uv run python tools/build_docs.py
```

The full matrix is what CI runs. tox drives it and provisions any missing
Python through uv:

```bash
uv run --group tox tox -p auto   # everything: Django x Python matrix + checks
uv run --group tox tox -m check  # static checks only
uv run --group tox tox -m test   # the Django x Python matrix only
uv run --group tox tox -e py312-django61,lint
```

The documentation build requires Python 3.11+ and Node.js 24. It compiles the strict
TypeScript browser example and stages checksum-verified Python wheels.
The documentation and its browser package come from the same checkout.

Run the browser checks after building the documentation:

```bash
cd playground
npm ci
npm run check
npm exec playwright install chromium firefox webkit
npm test
```

These tests run actual Django in Pyodide, including storage and reset checks.
The `typing310` tox environment checks the oldest supported Python with
compatible Django stubs. Default type-check environments use newer stubs.

The project holds a strict 100% branch coverage bar and every type checker
must stay clean.

## The example project

The test suite runs against the `example` project, which doubles as a demo:

```bash
uv run python example/manage.py migrate
uv run python example/manage.py migrate --database=other
uv run python example/manage.py loaddata example/fixtures.json
uv run python example/manage.py runserver
```

Log in to <http://localhost:8000/admin/> with `admin` / `admin`.

## Capturing the documentation examples

Build the docs and serve the output on port 8779, then run the capture script
in another terminal:

```bash
uv run python tools/build_docs.py
uv run python -m http.server 8779 --bind 127.0.0.1 --directory docs/_build/html
# In another terminal:
node tools/capture_docs.mts
```

The script starts a fresh browser, uses the real form and saves screenshots
and a WebM recording under `docs/_static/`. Responsive review captures go to
`docs/_build/visual/`. The native admin screenshots use the seeded showcase
on localhost. The inline screenshot uses the regression project's fixtures.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/django-tags-input/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->
