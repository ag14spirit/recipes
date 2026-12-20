# Recipes

Family recipes in [RecipeMD](https://recipemd.org/specification.html) format, published at https://cook.mcfam.cc by [recipe-web](https://github.com/ag14spirit/recipe-web).

One recipe per `.md` file (lowercase, hyphenated name, e.g. `chicken-tortilla-soup.md`). This README is skipped by the site.

Recipes are sorted into folders: `dinners`, `breakfast`, `sides-and-salads`, `appetizers-and-snacks`, `sauces-and-spices`, `desserts-and-baking` and `drinks` (with `drinks/department-of-magic`). Folders only tidy GitHub; the site shows one list, filtered by tags.

- Moving a file changes its page address on the site, and breaks any recipe that links to it by its old path.
- Don't put a `README.md` or any other non-recipe `.md` file inside a folder: the site lists it as a recipe.

## Format

```markdown
# Recipe Title

One-line description.

*tag one, tag two*

**4 servings**

---

- *1 cup* flour
- *2* eggs

## Sauce

- *2 tbsp* butter

---

1. First step.
2. Second step.
```

- Title: `#` heading, required.
- Tags: one italic line, comma-separated.
- Yield: one bold line.
- Ingredients sit between the two `---` lines. The amount goes in italics before the ingredient. `##` headings group ingredients.
- Instructions go after the second `---`.

The site rebuilds automatically about 10 minutes after any change to this repo (and every 3 days as a fallback).
