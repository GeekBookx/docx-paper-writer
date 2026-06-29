---
name: docx-paper-writer
description: "Generate undergraduate course design papers in Word format from a user-specified workspace. Use only when the user explicitly asks to generate/write a paper/report/thesis-style course design document and provides a concrete workspace directory path to start from. If no workspace path is provided, ask the user to provide the workspace path and do not run the workflow. Enforce workspace confinement, Python venv setup, full workspace review, Word template discovery, python-docx writing, versioned outputs, changelog maintenance, and subagent review loops."
---

# Docx Paper Writer

## Entry Gate

Run this skill only when both conditions are true:

1. The user asks to generate or write a course design paper/report/thesis-style document.
2. The user explicitly provides a concrete workspace directory path.

If the workspace path is missing, reply that the user must provide the workspace path and stop. Preserve any extra user requirements as task constraints for the whole run.

## Workspace Rules

Resolve the workspace to an absolute path before doing any work. Confine all reads, writes, package installs, generated files, logs, and analysis to that workspace unless the user explicitly changes the workspace.

Create a Python virtual environment at `<workspace>/.venv` before installing or running document-analysis tools. Use that environment for Python commands, including `python-docx` and libraries needed to read Excel, PowerPoint, Word, images metadata, or datasets. If the current tools are insufficient, install additional Python packages into this venv.

Do not modify original source artifacts or original template files. Write generated papers and changelogs only at the workspace root.

## Workspace Review

Before drafting, enumerate and inspect the workspace content. Exclude generated caches and the `.venv` directory, but review all user-provided materials that may affect the paper:

- Read instructions such as `AGENTS.md`, `CLAUDE.md`, `Gemini.md`, assignment requirements, grading rubrics, and experiment guides.
- Read code, scripts, notebooks, configs, logs, result files, datasets, charts, and generated outputs.
- View image files directly with model vision when their content matters.
- Read Word, Excel, and PowerPoint files with appropriate Python libraries from the venv.
- Build an understanding of the experiment purpose, methods, implementation, data, outputs, conclusions, and any extra user constraints.

Do not start writing until this review is complete. Base the paper only on verified workspace evidence and the actual understanding developed from this review; do not invent experiments, metrics, conclusions, or implementation details.

## Template Handling

Search the workspace for a Word paper template. The template may have any filename, but it should look like a complete paper example or required format file. Prefer files whose names or contents indicate a course design paper, thesis, report template, example, `摘要`, `目录`, chapter headings, figures, or tables.

If no plausible Word template is found, stop and tell the user no paper template was found.

If the template is `.doc`, first attempt to convert it to `.docx` inside the workspace root, then use the converted `.docx`. If conversion fails, stop and report the conversion failure. After conversion, all reading and writing must use `python-docx`.

Use the selected template as the formatting source. Keep the front matter intact, including cover pages, task forms, personal-information placeholders, and catalog pages. Begin replacing or writing paper body content from the first detected `摘要` section onward.

Do not generate or update Word TOC fields. Leave catalog/table-of-contents pages for the user to handle manually.

## Writing Requirements

Write in the tone of an undergraduate course design paper: formal, factual, and academically careful. Do not include self-referential filler, task narration, comments to the user, or phrases such as "to complete the user's request".

Follow the template's formatting strictly:

- Preserve Chinese and English font families, font sizes, paragraph spacing, line spacing, indentation, margins, heading hierarchy, and page layout as closely as possible.
- Avoid unwanted spaces between Chinese and English text and avoid full-width/half-width inconsistencies.
- Start each major section on a new page, including sections such as `摘要`, `目录`, chapters, `致谢`, and references when present in the template.
- Center figures and tables.
- Use captions in the form `图x.x 描述` and `表x.x 描述`, where the first number is the chapter and the second number is the sequence within that chapter.
- Format tables as standard three-line tables where the template or paper convention requires it.

Write the content from the workspace evidence: project background, requirements, environment, theory, design, implementation, testing/results, analysis, problems, conclusion, and references only as appropriate to the template and available materials.

## Versioning

Never edit a generated paper version in place. For each revision, copy the previous version and save a new file at the workspace root with an incrementing suffix, such as `paper_v1.docx`, `paper_v2.docx`, and `paper_v3.docx`. Use a clear base name derived from the template or paper topic when possible, but always keep the version suffix.

Maintain a Markdown changelog at the workspace root. Record every version, timestamp if practical, source version, and concrete changes made.

## Review Loop

After creating the first paper version, launch a subagent to review the paper. Give the subagent enough context to work independently: workspace path, selected template path, generated paper path, assignment/project summary, formatting requirements, and the exact review goal.

The subagent must inspect the generated paper for factual, structural, and formatting issues, especially template adherence, fonts, spacing, page breaks, Chinese/English spacing, figure/table alignment, captions, three-line tables, and unsupported claims.

If the subagent cannot be launched, stop and report the subagent launch failure.

After each subagent review:

1. Read the issue list.
2. Independently verify each issue against the document and workspace evidence.
3. Fix only issues that are real and feasible.
4. Save the fix as the next version at the workspace root.
5. Update the changelog.
6. Launch another subagent review on the new version.

Do not stop the loop until a subagent review reports no remaining issues. Then report the final version path and changelog path to the user.

## 设置
你好