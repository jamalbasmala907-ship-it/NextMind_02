Work inside: "C:\Users\jamal\OneDrive - Bar-Ilan University - Students\Desktop\NextMind-ex02"

Create a creative, visually attractive, and strictly accurate `README.md` for Team NextMind's Fuel&Go Assignment 02 project, save it locally, and push it to GitHub:

1. **Sync & Backup First:**
   - Run `git status` and `git pull --rebase origin main` so you are working on the latest repository state.
   - If `README.md` already exists, back it up to `backups/README.bak.md` before editing.
   - Save this exact prompt in `prompts/` using the next available numbered filename.

2. **Inspect the Actual Repository Contents (Zero Fabrication):**
   - Scan the current directory structure (`PRD.md`, `PLAN.md`, `TODO.md`, `main.tex`, `main.pdf`, `.cls` template, `chapters/`, `figures/`, `scripts/`, `skills/`, `prompts/`).
   - Read `PRD.md`, `PLAN.md`, `TODO.md`, and `main.tex` to extract the real project title, both authors (**Basmala Jamal** and **Maria Mnasra**), exact compilation commands (`lualatex` + `biber`), real figures/charts in `figures/`, real scripts in `scripts/`, real skills in `skills/`, and genuine multi-agent/QA evidence.
   - **Extract Visual Previews from `main.pdf`:** If `main.pdf` exists in the repository, render key pages (such as the cover page and pages containing figures/tables) into a `docs/previews/` or `assets/` folder as high-resolution PNG images (using `pdftoppm`, `pymupdf`/`fitz`, or existing figure PNGs in `figures/`) so they can be embedded directly in `README.md` via relative Markdown image links (`![Caption](path/to/image.png)`). Never link to non-existent images.

3. **Design & Write a "Fancy", Executive-Grade `README.md`:**
   - Use clean HTML/Markdown badges at the top (Course: Generative AI 875523402, Institution: Bar-Ilan University, Team: NextMind, Build: LuaLaTeX + Biber, Status, Authors).
   - Include a styled header banner / logo (using the real Fuel&Go logo if present in the repo) and a concise **Executive Overview** of the **Fuel&Go** unified fueling & EV charging report.
   - Include a **Visual Showcase & Report Previews** gallery embedding the rendered pages from `main.pdf` alongside the reproducible charts/diagrams from `figures/` (e.g., market sizing, competitor radar/scatter plots, architecture diagrams, Gantt/risk matrices — only those that actually exist in the repo).
   - Include a clean **Repository Architecture** tree and **Deliverables & Ownership Matrix** table (`PRD.md` — Basmala Jamal; `PLAN.md` & `TODO.md` — Maria Mnasra; `README.md` & Report Review — Joint).
   - Include **Deterministic Build & Reproduction Instructions** (exact PowerShell commands to compile `main.tex` with `lualatex` + `biber` and run Python figure scripts, plus a note on the external `agy-multi-agent-mesh/` utility excluded via `.gitignore`).
   - Include a **Multi-Agent Workflow & Quality Assurance Summary** highlighting the 5 roles (`Master`, `Research`, `Design`, `Detector`, `Fixer`), the QA Skills suite, and real prompt/QA evidence from the repository.
   - Clearly distinguish completed deliverables from items still in progress based on actual files on disk.

4. **Commit & Push to GitHub:**
   - Ensure `.gitignore` still excludes `agy-multi-agent-mesh/` and temporary build artifacts (`.aux`, `.log`, `.bbl`, `.bcf`, `.out`, `.toc`).
   - Stage `README.md`, the saved prompt, backup (if any), and any newly rendered preview images.
   - Commit with message: `docs: build rich visual README.md with main report previews and figures`
   - Push to `https://github.com/jamalbasmala907-ship-it/NextMind_02.git` (`origin main`).

5. **Report Back:**
   - Print the updated `README.md` path, list of embedded images/charts verified on disk, `git status`, and the commit hash pushed to GitHub.
