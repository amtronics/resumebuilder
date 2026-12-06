# Resume Builder

This project uses [RenderCV](https://github.com/rendercv/rendercv) to create a
resume PDF from [`Resume.yaml`](./Resume.yaml).

## Setup

RenderCV requires Python 3.12 or newer. This project uses
[uv](https://docs.astral.sh/uv/) to manage Python and project dependencies, so
you do not need `pip` installed in the system Python.

1. Install uv using its [official installation instructions](https://docs.astral.sh/uv/getting-started/installation/).
2. From this directory, install Python 3.12 and sync the project environment:

   ```sh
   uv python install 3.12
   uv sync
   ```

## Edit and render

Replace the example details in `Resume.yaml` with your own, then generate the
PDF and other output formats:

```sh
uv run rendercv render Resume.yaml
```

RenderCV writes generated files to `rendercv_output/`. To rebuild automatically
whenever you save the YAML file, run:

```sh
uv run rendercv render Resume.yaml --watch
```

The RenderCV JSON Schema is linked in `Resume.yaml` to enable editor
validation and completion.

## GitHub Actions

Pushing a root-level `.yaml` or `.yml` file automatically runs the
[Render CV and publish preview workflow](./.github/workflows/render-cv.yml).
The workflow renders every root-level YAML file and publishes an HTML preview
and PDF to GitHub Pages from the `main` branch. Open the **Resume previews**
link in the workflow run summary to view or download them in your browser. The
PDF is also uploaded as the `resume-pdfs` artifact on each workflow run, so it
remains available from the run's **Artifacts** section until the repository's
artifact retention period expires. You can start the workflow manually from
the repository's **Actions** tab.

The Pages preview is publicly accessible. Enable GitHub Pages for the
repository with **Settings → Pages → Build and deployment → Source: GitHub
Actions** if Pages has not been enabled yet.
