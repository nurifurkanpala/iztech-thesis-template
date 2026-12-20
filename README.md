# Disclaimer
This is a LaTeX template for graduate theses at İzmir Institute of Technology (IZTECH).

This template is provided for guidance and convenience only; the contributor(s) assume no liability for thesis formatting rejections. **There may still be bugs, formatting discrepancies, or errors.** Always cross-check your final document against the official thesis writing guidelines.

# Installation Guide (Tested on Ubuntu and TeXstudio)
This LaTeX template has been tested on **Linux (Ubuntu)** and works properly when following these steps:

1. **Install LaTeX Distribution:**
   For Ubuntu, the most complete installation is:
   `sudo apt install texlive-full`

2. **Install TeXstudio:**
   You may use TeXstudio as your editor:
   `sudo apt install texstudio`

3. **Configure Bibliography Tool (Biber):**
   This template uses **Biber** via `biblatex` for reference management.  
   In TeXstudio, configure it via:
   - Options -> Configure TeXstudio -> Build
   - Set **Default Bibliography Tool** to **Biber**

# Usage
- Edit the designated metadata and settings in `preferences.tex` (e.g., title, author, supervisor, department).
- Work within `thesis-print.tex` to structure your thesis. 
- To add a new chapter, create a `.tex` file in the `chapters/` directory and include it in `thesis-print.tex` using `\input{...}` (similar to `guide.tex`).
- Refer to `guide.tex` for practical examples of core LaTeX essentials (tables, figures, equations, and citations).

# Printed Thesis and CD Version
The Graduate School asks for two PDFs of the same thesis:

| File | Compile | Use |
|---|---|---|
| `thesis-print.pdf` | `thesis-print.tex` | For printing. Every preliminary page (title page, approval page, abstract, etc.) is followed by a blank back. |
| `thesis-cd.pdf` | `thesis-cd.tex` | For the CD. The same thesis without the blank backs of the preliminary pages. |

Everything else (margins, page numbers, the blank pages that make chapters start on an odd page, etc.) is identical in both PDFs. Write the thesis only in `thesis-print.tex`; `thesis-cd.tex` just loads it and should not be edited.

How to get both PDFs:
- **Terminal:** run `latexmk` in the template folder. It builds both PDFs (see `.latexmkrc`).
- **TeXstudio:** open `thesis-print.tex` and compile it (Build & View), then open `thesis-cd.tex` and compile it. If you set a master document (Options -> Root Document), switch it to the file you want to compile.
- **Overleaf:** compile with `thesis-print.tex` as the main document, then change the main document to `thesis-cd.tex` (Menu -> Main document) and compile again. Download each PDF after its compilation.
