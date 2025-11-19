# Malayalam Thesis Project

This repository contains the LaTeX source for a thesis written in Malayalam, focusing on the satirical works of V.K.N. (Vatakke Kootala Narayanan Nair). The thesis analyses his novel *Pithamahan* and explores satire in Malayalam literature.

## Project Structure

- `main.tex` – The primary LaTeX document that compiles the full thesis.
- `drafts/` – Contains draft text files, e.g., `main1119.txt`.
- `prabhandam_vkn.pdf` – The compiled PDF of the thesis (generated from `main.tex`).
- `.gitignore` – Excludes LaTeX auxiliary files, clipboard images, and other generated artifacts.

## Building the PDF

You need a LaTeX distribution with Unicode support (e.g., **TeX Live** or **MacTeX**). The project uses the `xelatex` engine for proper Malayalam font rendering.

```bash
# Compile the thesis and name the output PDF
xelatex -jobname=prabhandam_vkn main.tex
# Run twice to resolve references
xelatex -jobname=prabhandam_vkn main.tex
```

The resulting `prabhandam_vkn.pdf` will be created in the repository root.

## Contributing

1. Fork the repository.
2. Create a new branch for your changes.
3. Make edits to the LaTeX source or documentation.
4. Ensure the PDF builds without errors.
5. Submit a pull request.

## License

This work is provided for academic purposes. Please respect the original author's rights when using or distributing the content.
