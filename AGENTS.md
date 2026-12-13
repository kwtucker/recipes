# Agent guide

This repository is a Markdown recipe collection meant to be read on GitHub.
Changes are content edits: keep the repository Markdown-only, with no build
step, tooling, or test harness.

## Before editing

Read `README.md` — the "Recipe format" section is the single source of truth for
structure and conventions. `templates/recipe.md` is the canonical example, and
`templates/recipe-spanish.md` is the Spanish-language starting point.

## Working rules

- Match the surrounding recipe's structure. New recipes start from the template
  in the language they are written in.
- Write for a human reading the file on GitHub: valid GFM, real tables, short
  paragraphs, no HTML beyond the hidden `<!-- -->` template hints.
- Keep quantities and times as written in the recipe. Add a `Time` or `Yield`
  field only when the recipe states or clearly supports it.
- Reference photos with relative paths under the recipe's own `images/`
  directory.
- Keep existing content — including language, personal notes, and source
  attribution — when tidying a recipe.

## Translations

Keep each recipe in its original language as `recipe.md`. Put a translation
beside it in the same folder:

- Spanish original → `recipe.md` plus `recipe-english.md`
- English original → `recipe.md` plus `recipe-spanish.md`

A translation mirrors the original: same title, same section order, tables, and
step order. Keep the folder name and the `# Title` exactly as the original — do
not translate either. Translate the prose, the ingredient names, and any
descriptive component headings. Each file is written in its own language,
including section headings, table columns, and metadata labels. Spanish files
use headings like `## Ingredientes` and `## Instrucciones`, the columns
`Ingrediente | Cantidad | Preparación`, and labels like `Tiempo` and `Rinde`.
English files use `Ingredients`, `Instructions`, `Ingredient | Amount | Prep`,
`Time`, and `Yield`. Start a Spanish-language recipe from
`templates/recipe-spanish.md`.

The root README follows the same pattern: `README.md` with `README-spanish.md`
beside it, each linking to the other at the top.

