# Amin Gholamzadeh — CV

> A version-controlled CV, built with [RenderCV](https://github.com/rendercv/rendercv) and automatically published with GitHub Actions.

## View the CV

| Format | Link |
| --- | --- |
| **Web preview** | [View the CV in your browser](https://amtronics.github.io/resumebuilder/cvs/master_cv/Amin_Gholamzadeh_CV.html) |
| **PDF** | [Open or download the PDF](https://amtronics.github.io/resumebuilder/cvs/master_cv/Amin_Gholamzadeh_CV.pdf) |
| **All published formats** | [Open the CV home page](https://amtronics.github.io/resumebuilder/) |

The site is public. The PDF is also uploaded as a `resume-pdfs` artifact on
each successful [workflow run](https://github.com/amtronics/resumebuilder/actions/workflows/render-cv.yml),
where it can be downloaded directly.

## About this project

The CV content lives in [`master_cv.yaml`](./master_cv.yaml). RenderCV turns
the YAML source into a professionally typeset PDF and a browser-friendly HTML
version. The source file includes a link to RenderCV's JSON Schema for editor
validation and completion.

When a root-level `.yaml` or `.yml` file is pushed to `main`, the workflow
automatically:

1. Validates and renders each resume as HTML and PDF.
2. Publishes the results to [GitHub Pages](https://amtronics.github.io/resumebuilder/).
3. Uploads the PDFs as the `resume-pdfs` workflow artifact.

The generated Pages links are also included in the workflow run summary. You
can trigger a render manually from the repository's
[Actions tab](https://github.com/amtronics/resumebuilder/actions/workflows/render-cv.yml).

## Edit and render locally

RenderCV requires Python 3.12 or newer. Install [`uv`](https://docs.astral.sh/uv/)
using its [installation guide](https://docs.astral.sh/uv/getting-started/installation/),
then set up the project environment:

```sh
uv python install 3.12
uv sync
```

Edit `master_cv.yaml` and render the CV:

```sh
uv run rendercv render master_cv.yaml
```

Output files are written to `rendercv_output/`. For live regeneration while
editing:

```sh
uv run rendercv render master_cv.yaml --watch
```

## Git pre-commit hooks

After `uv sync`, install the hooks once per clone:

```sh
uv run pre-commit install --hook-type pre-commit --hook-type commit-msg
```

The hooks check YAML syntax, whitespace, merge-conflict markers, and private
keys. Changes to `master_cv.yaml` are also rendered with RenderCV to catch
schema and content errors before committing. Commit subjects must follow
Conventional Commits, for example `feat: add resume export` or
`fix(render): correct date formatting`.
To run all file hooks manually:

```sh
uv run pre-commit run --all-files
```

## Tailor a CV for an application

Save the job description as `applications/company-role/job.md`, then run
`$tailor-cv` in Codex with this project open. The skill uses `master_cv.yaml`
to create a tailored `cv.yaml` and render it to `cv.pdf` beside `job.md`.
Applications with an existing YAML draft and a missing PDF are picked up too.

Run `$tailor-cv company-role` to select one application or refresh its PDF
from the existing YAML. Add `regenerate` to tailor the YAML again and render
a new PDF. Application files are git-ignored.

## Repository

[Source code and resume YAML on GitHub](https://github.com/amtronics/resumebuilder)
· [RenderCV documentation](https://docs.rendercv.com)
