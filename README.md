# Cookbook Recipes

Schema.org Recipe JSON-Dateien für 34 Rezepte.

## Dateien

- `recipes-schema-org.json` – Alle Rezepte im schema.org Recipe Format (`@graph`)

## Verwendung

Die JSON-Datei kann z.B. für:
- Structured Data / SEO (Google Recipe Rich Snippets)
- Meal-Planing-Apps
- Rezept-Verwaltungssysteme

verwendet werden.

## Format

Jedes Rezept enthält:
- `name` – Rezepttitel
- `recipeIngredient` – Zutatenliste
- `recipeInstructions` – Zubereitungsschritte (HowToStep)
- `recipeYield` – Portionsanzahl
- `recipeCategory` – Kategorien
- `suitableForDiet` – Geeignete Diäten (vegan, vegetarisch, glutenfrei)
- `nutrition` – Nährwerte (falls vorhanden)
- `totalTime` / `prepTime` / `cookTime` – Zeitangaben (ISO 8601)

## Quelle

Konvertiert aus einem Cookbook-Backup (34 Rezepte).
