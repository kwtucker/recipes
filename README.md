# Recipes

English | [Español](README-spanish.md)

The collection of recipes made up of a hodgepodge of disparate elements or ingredients.
Every recipe is plain Markdown written to be read on GitHub — no build step, no app.

## Recipes

| Recipe | What it is |
| --- | --- |
| [Aileen's Hummus](recipes/aileen-hummus/recipe.md) | Smooth hummus with tahini, lemon, garlic, and paprika. |
| [Alicia's Banana Bread](recipes/alicia-banana-bread/recipe-english.md) | Banana bread with cinnamon and nutmeg. |
| [Butternut Squash Stuffed Shells](recipes/butternut-squash-stuffed-shells/recipe.md) | Jumbo shells with roasted squash, ricotta, and Parmesan cream sauce. |
| [Carne Asada](recipes/carne-asada/recipe.md) | Grilled steak with cilantro-lime rice, pineapple pico, and guacamole. |
| [Friyay Pizza](recipes/friyay-pizza/recipe.md) | Hand-mixed dough for one 12-inch pizza. |
| [Taco Casserole](recipes/taco-casserole/recipe.md) | Chicken, peppers, and black beans with tortilla chips and cheese. |
| [Tater Brick Bites](recipes/tater-brick-bites/recipe.md) | Crispy cross-hatched potatoes with Cajun butter and a tangy sauce. |

## Layout

```text
recipes/
  recipe-name/
    recipe.md            # original language
    recipe-english.md    # optional translation (or recipe-spanish.md)
    images/              # optional photos
templates/
  recipe.md              # start here for English
  recipe-spanish.md      # start here for Spanish
```

## Adding a recipe

1. Create `recipes/recipe-name/`, the kebab-case slug of the recipe's title, and
   copy the template for its language (`templates/recipe.md` or
   `templates/recipe-spanish.md`) into it as `recipe.md`.
2. Fill in the sections and delete any you don't need.
3. Put photos in `recipes/recipe-name/images/` and reference them relatively,
   e.g. `![Recipe Name](images/hero.jpg)`.

## Recipe format

`templates/recipe.md` is the canonical shape, with
`templates/recipe-spanish.md` as its Spanish counterpart. These rules keep the
collection consistent and readable:

- **Folder names** are the lowercase kebab-case slug of the recipe's `# Title`
  (`butternut-squash-stuffed-shells`, `aileen-hummus`), while the title itself
  uses Title Case (`Butternut Squash Stuffed Shells`). Write `Aileen's Hummus`
  in the title and `aileen-hummus` in the path. Credit a personal name with an
  optional `From` field.
- **Translations** keep the original as `recipe.md` and add `recipe-english.md`
  or `recipe-spanish.md` beside it, mirroring the same title, metadata, and
  structure. Folder names and `# Titles` are never translated; only the body
  changes language, so a Spanish file has `## Ingredientes`, `## Instrucciones`,
  and `| Ingrediente | Cantidad | Preparación |`.
- **Metadata** is a bullet list directly under the title with `Time`, `Yield`,
  `Source`, and optional `From` and `Tags`. Leave a field out rather than
  guessing it.
- **Ingredients** are a GFM table with `Ingredient`, `Amount`, and `Prep`
  columns. Leave `Prep` empty when there is nothing to say, and escape a
  literal pipe as `\|`. The table is the grocery list; there is no separate
  shopping section.
- **Household staples** — salt, pepper, oil, butter, flour, sugar — are omitted
  from the table unless the amount matters. Say so in one line under the
  heading.
- **Multi-part meals** group both ingredients and instructions under `###`
  component headings. Simple recipes stay flat.
- **Instructions** are an ordered list. Write every item as `1.` so edits never
  require renumbering, and say how you know a step is done — colour, texture,
  time, or temperature.
- **Step-level amounts** are optional plain bullets, used only when an
  ingredient is divided or added in stages (`- 2 tsp olive oil`). The
  `Ingredients` table is the authoritative shopping list.
- **`To Serve`** holds optional toppings and garnishes. **`Notes`** holds
  storage, substitutions, and what to change next time.

Section order: description, metadata, `Ingredients`, `Instructions`, then any
optional sections such as `To Serve`, `Prep timeline`, and `Notes`.
