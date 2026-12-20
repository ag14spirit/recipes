# Recipes

Family recipes in [RecipeMD](https://recipemd.org/specification.html) format, published at https://cook.mcfam.cc by [recipe-web](https://github.com/ag14spirit/recipe-web).

One recipe per `.md` file (lowercase, hyphenated name, e.g. `chicken-tortilla-soup.md`). This README is skipped by the site.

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

The site rebuilds automatically a few minutes after any change to this repo (and every 3 days as a fallback).
