---
name: local-latex-maker
description: Use when the user asks to generate, create, compile, export, or make a PDF locally, especially when they say "生成 PDF/生成pdf", "编译 tex", or want a reproducible LaTeX-built PDF folder. Use the user's local LaTeX engines such as xelatex, pdflatex, lualatex, or latex according to the document content, and organize outputs as .tex + final PDF + copied input sources + buffer/intermediate files.
---

# Local_latex_maker

## Overview

Use this skill to create a reproducible local LaTeX PDF package. Choose the LaTeX engine from the content and local tool availability, compile on the user's machine, keep intermediates in `buffer/`, and keep the final `.tex` and `.pdf` in the result folder.

## Output Contract

Create one result folder near the user's requested location, source file, or current workspace:

```text
<target_dir>/<topic>_pdf/
  <topic>.tex
  <topic>.pdf
  buffer/
    *.aux
    *.log
    *.out
    ...
  <copied input files, when the user supplied sources>
```

Rules:
- Always keep LaTeX intermediates in `buffer/`.
- Keep the final `.tex` and `.pdf` in the result folder root.
- If the user supplied source files such as an article PDF, images, CSV/XLSX data, bibliography files, or existing `.tex`, copy those source inputs into the result folder unless the user explicitly says not to.
- Do not leave scratch extraction files, render-check PNGs, helper scripts, or duplicate temporary files outside the agreed result folder.
- Use an ASCII LaTeX `-jobname` on Windows to avoid log/output failures with non-ASCII file names.

## Engine Selection

Check local engines first with `where.exe xelatex`, `where.exe lualatex`, `where.exe pdflatex`, and `where.exe latex`.

Choose conservatively:
- Use `xelatex` for Chinese, Japanese, Korean, mixed Unicode text, `ctex`, system fonts, or documents likely to need UTF-8 font handling.
- Use `lualatex` when the document needs modern Unicode/font features and the project already uses LuaLaTeX packages.
- Use `pdflatex` for mostly English LaTeX documents with classic packages and no CJK/system-font requirement.
- Use `latex` only when the source is DVI-oriented or explicitly requires a classic `latex -> dvipdfmx/dvips` workflow.

If `latex.exe` is present but the document contains Chinese or general Unicode prose, prefer `xelatex.exe` from the same TeX Live installation.

## TeX Source Requirements

At the top of every generated `.tex`, include a short comment naming the intended compiler and jobname, for example:

```tex
% Compile engine: xelatex
% Compile jobname: analysis
% Compile from: buffer/ with the absolute path to this .tex file
```

Use robust LaTeX syntax:
- Escape `%`, `_`, `#`, `&`, `{`, `}`, and other special characters in prose/table cells.
- Avoid fragile Unicode symbols inside math; use standard LaTeX math commands.
- For Chinese PDFs, prefer `ctexart` with `xelatex`.
- For generated reports, use A4 paper, moderate margins, readable section headings, and tables only when they improve scanning.

## Compile Workflow

Compile from `buffer/` so all intermediates stay there. Run enough passes for references and outlines; two passes are the default.

PowerShell pattern:

```powershell
$base = '<target_dir>\<topic>_pdf'
$buffer = Join-Path $base 'buffer'
$tex = Join-Path $base '<topic>.tex'
$job = 'analysis'
New-Item -ItemType Directory -Path $buffer -Force | Out-Null
Remove-Item -LiteralPath (Join-Path $buffer '*') -Recurse -Force -ErrorAction SilentlyContinue
Push-Location $buffer
try {
  & '<path-to-selected-engine.exe>' -interaction=nonstopmode -halt-on-error "-jobname=$job" $tex
  & '<path-to-selected-engine.exe>' -interaction=nonstopmode -halt-on-error "-jobname=$job" $tex
} finally {
  Pop-Location
}
Move-Item -LiteralPath (Join-Path $buffer ($job + '.pdf')) -Destination (Join-Path $base '<topic>.pdf') -Force
```

For classic `latex.exe`, compile to DVI in `buffer/`, then convert to PDF with the appropriate local converter such as `dvipdfmx` when available.

## Verification

Before reporting completion:
- Confirm the compile command exited with code 0.
- Run `pdfinfo` on the final PDF and report the page count.
- Run `pdftotext -layout` on the first page or representative pages and confirm text is readable.
- For layout-sensitive documents, render representative pages with `pdftoppm`, inspect them, and delete render-check files afterward.
- Confirm the result folder contains only the intended `.tex`, `.pdf`, copied source inputs, and `buffer/`.
