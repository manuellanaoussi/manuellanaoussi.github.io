# Manuella Naoussi — Data Science Portfolio

This release includes the complete Quarto website source, five project case studies, updated About page, and a prebuilt static website in `docs/`.

## Preview

- Extract this ZIP, then open `docs/index.html` in a browser to see the included static preview.
- For the original Quarto workflow, open a terminal in the extracted portfolio folder, install Quarto if required, and run `quarto preview`.
- Run `quarto render` to regenerate the website in `docs/` whenever you edit the QMD files.

The bundled HTML was built with Pandoc and a matching stylesheet because Quarto was not installed in the review environment. All internal links, image paths and stylesheet references were validated. Responsive CSS is included; a browser-based visual check was not possible in the review environment. A future Quarto render may show small differences in navbar and listing styling.

## Publish on GitHub Pages

Upload the extracted folder contents (not the ZIP itself) to your portfolio repository. Keep the `docs/` directory and its contents intact. In the repository settings, under Pages, set the source to deploy from a branch, choose the branch containing the files (usually main), and choose `/docs`. If you already have Pages configured, preserve the existing configuration or adjust it only if needed.

The portfolio links to the four verified public coursework repositories. The Southern Company capstone is an aggregate-only case study with no company datasets, code, or internal dashboard. A professional monogram is retained until a portrait is provided.
