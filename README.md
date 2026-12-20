# course-workflows

Reusable GitHub Actions workflows for the course books (`stat`, `ts`, `ta`, ...).

## Use

Copy `templates/pr-build.yml` and `templates/publish.yml` into `.github/workflows/` of a course repository.
Each is a stub that calls a workflow here, pinned to the major tag `@v1`.

The course repository needs `pyproject.toml` (Python version and dependencies, used by `uv sync`) and
`quarto-extensions.txt` (one `owner/repo@tag` per line; installed from a temporary directory, see `build.yml`).

## Inputs

- `quarto-version` (default `1.11.9`)
- `apt-packages` (default none): extra Ubuntu packages, space separated
- `use-r` (default `false`): sets up the conda environment from `environment.yml`, for courses that need R

Example for a course with R:

```yaml
jobs:
  build:
    uses: febse/course-workflows/.github/workflows/build.yml@v1
    with:
      use-r: true
```

## Releasing

Tag `vX.Y.Z` and move the major tag (`git tag -f v1 && git push -f origin v1`). Courses that pin `@v1`
get the change at their next run. Pin `@v1.0.0` to freeze a course.
