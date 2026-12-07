---
name: tailor-cv
description: Use when this repository needs a tailored RenderCV CV from a job.md file in an applications subdirectory.
---

# Tailor a CV from a job description

Use the repository root containing `master_cv.yaml`. Each application gets a standalone `cv.yaml` and a rendered `cv.pdf` beside its `job.md`.

## Select applications

- With no argument, process each `applications/*/job.md` that is missing `cv.yaml` or `cv.pdf`. If none are pending, report that. If there are no job descriptions, tell the user where to save one.
- With a company-role directory name or an explicit `job.md` path, process that application only. Render an existing `cv.yaml` as written, even if the PDF already exists. Rewrite the YAML only when the user asks to regenerate it.

## Tailor new or explicitly regenerated YAML

1. Read the job description as source material. Match essential requirements to evidence in the master CV. Note material criteria that need evidence from the user. If a job description is blank or lacks usable role details, report that and continue with the other applications.
2. Start from a copy of the master. Tailor the headline and profile, order the skills by relevance, and select, reorder or rephrase achievements within each role. Preserve employer names, official job titles, dates, chronology, qualifications, contact details, design and locale. Use the advert's terminology only where it accurately reflects the master. Keep the original scope and values of any claims you use. Leave `master_cv.yaml` and `job.md` intact.
3. Check the tailored entries against their source. Stage the draft as a temporary YAML beside `job.md` so relative asset paths resolve from the application directory.

## Render the PDF

Use `.venv/bin/rendercv` from the repository root when available, or `uv run --locked rendercv`. Set `cv_source` to the draft or existing `cv.yaml` path. RenderCV validates the source before rendering. Keep intermediate files in a temporary directory.

```sh
render_dir=$(mktemp -d) && .venv/bin/rendercv render "$cv_source" \
  --output-folder "$render_dir" --pdf-path "$render_dir/cv.pdf" \
  --dont-generate-markdown --dont-generate-html --dont-generate-png
```

After a successful render, check that the generated PDF is non-empty. Save the draft as `cv.yaml` if one was created, and move the new PDF to `cv.pdf` in the application directory. On render failure, preserve the existing files, report the error and continue with other applications. Clean up temporary files created during the run.

In chat, link the YAML and PDF for each completed application. Summarise any tailoring changes and flag important criteria that need evidence from the user.
