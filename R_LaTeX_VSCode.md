# Working with R and LaTeX in Visual Studio Code

Visual Studio Code (VS Code) can be configured to provide a productive workflow for both R programming and LaTeX authoring. The sections below outline the key extensions, configuration tips, and workflows to help you work effectively with both languages in the same editor.

## Prerequisites
- Install the latest version of [R](https://cran.r-project.org/) for your operating system.
- Install a LaTeX distribution such as TeX Live (Linux), MacTeX (macOS), or MiKTeX (Windows).
- Install VS Code from the [official website](https://code.visualstudio.com/).

## Recommended VS Code Extensions

### R Development
- **R (by R Extension for Visual Studio Code)**: Provides syntax highlighting, code completion, R Markdown support, and integration with the R language server.
- **R LSP Client** (optional if not bundled): Enables Language Server Protocol features like IntelliSense and diagnostics.
- **R Tools (Radian)** (optional): Use the `radian` console for an enhanced R terminal experience. Configure VS Code to use `radian` by setting `"r.rterm.option"` to point to the radian executable.

### LaTeX Authoring
- **LaTeX Workshop**: Offers LaTeX compilation, preview, snippet support, and forward/inverse search.
- **Spell Right** (optional): Adds spell checking for prose sections in LaTeX documents.

Install extensions by opening the Extensions view (`Ctrl+Shift+X` or `Cmd+Shift+X`) and searching for the names above.

## Configuring R Support
1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **R: Create R Terminal** to start an R session.
2. To use the R language server, ensure the `languageserver` R package is installed:
   ```r
   install.packages("languageserver")
   ```
3. Optional: Install `radian` with `pip install radian` and update VS Code settings:
   ```json
   "r.rterm.linux": "/usr/bin/radian",
   "r.rterm.option": []
   ```
   Adjust the path according to your system.
4. Enable format-on-save and linting by installing packages such as `lintr` and configuring the extension settings (`R: Enable Format on Save`).

## Working with R Markdown
- Open `.Rmd` files directly in VS Code. The R extension provides syntax highlighting and code chunk execution.
- Use the **R: Knit** command to render R Markdown to HTML, PDF, or Word.
- For PDF output, ensure your LaTeX distribution is installed because R Markdown uses LaTeX to produce PDFs.

## Configuring LaTeX Workflow
1. Install LaTeX Workshop and configure it via `settings.json` if you need custom build recipes. Example snippet to use `latexmk`:
   ```json
   "latex-workshop.latex.recipes": [
     {
       "name": "latexmk (pdf)",
       "tools": ["latexmk"]
     }
   ],
   "latex-workshop.latex.tools": [
     {
       "name": "latexmk",
       "command": "latexmk",
       "args": ["-pdf", "-interaction=nonstopmode", "-synctex=1", "%DOC%"],
       "env": {}
     }
   ]
   ```
2. Use the Command Palette to run **LaTeX Workshop: Build LaTeX project** (`Ctrl+Alt+B`).
3. Preview the PDF output in the built-in viewer (`View LaTeX PDF`). Forward and inverse search can be enabled by installing a compatible PDF viewer (SumatraPDF on Windows, Skim on macOS) and configuring the `latex-workshop.view.pdf.external.viewer.command` setting.

## Integrating R and LaTeX
- **R Markdown** allows you to mix R code chunks with Markdown and LaTeX. Use triple backticks with `{r}` to define executable chunks.
- For pure LaTeX documents that need R output, consider using **knitr** via a `.Rnw` file. Configure LaTeX Workshop to run a custom build recipe that executes `Rscript -e "library(knitr); knit('document.Rnw')"` before compiling with LaTeX.
- Use the `tinytex` R package (`install.packages("tinytex")`) to manage a lightweight LaTeX distribution directly from R if you prefer.

## Useful Tips
- Configure code snippets for common LaTeX structures (e.g., `figure`, `table`) using VS Code's snippet settings.
- Enable `editor.codeActionsOnSave` to run linters or formatters automatically.
- Use workspaces to separate project-specific settings, especially when different projects require different LaTeX engines or R versions.
- Version control your LaTeX and R projects with Git. Add `.gitignore` entries for generated files such as `*.aux`, `*.log`, `*.synctex.gz`, and `*.pdf` to keep the repository clean.

With these extensions and configurations, VS Code becomes a powerful environment for authoring LaTeX documents, running R scripts, and generating reproducible reports.
