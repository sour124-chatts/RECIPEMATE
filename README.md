# RecipeMate: Pantry Based Recipe Recommender

RecipeMate is a command line Python application for keeping a simple pantry inventory and finding recipes that fit what is on hand. It reports missing ingredient amounts and scales ingredient quantities to the serving count you choose.

**GitHub repository:** [Ashutoshkumar184/RecipeMate-Pantry-Recipe-Recommender](https://github.com/Ashutoshkumar184/RecipeMate-Pantry-Recipe-Recommender)

## Features

- Add, update, view, and remove pantry items.
- Save pantry data between runs in `data/pantry.json`.
- Recommend recipes by availability and percentage of ingredients covered.
- Show missing quantities for each recipe.
- Scale ingredients and directions for a requested number of servings.
- Validate amounts, serving counts, recipe data, and supported units.
- Use a bundled JSON recipe catalog; no internet connection or third-party package is needed.

## Requirements

- Python 3.10 or newer

## Run

From the project folder:

```bash
python src/recipemate.py
```

Choose **2** to add pantry ingredients. Amounts must be greater than zero. Supported units are `g`, `kg`, `ml`, `l`, `tsp`, `tbsp`, `cup`, `piece`, `clove`, and `pinch`. Common full names and plurals are accepted (for example, `grams`, `cups`, or `pieces`).

Choose **4** to request recommendations. Enter a positive whole number for servings. Recipe results are ranked with recipes that can be made first, followed by recipes with more of their required quantities available. Enter a recipe ID from the list to view its scaled ingredient list and directions.

## Data files

- `data/recipes.json` contains the sample recipe catalog and can be extended using the same structure.
- `data/pantry.json` is created automatically when a pantry item is saved. Each ingredient is stored with one quantity and unit.

The local pantry file is excluded by `.gitignore` so personal inventory entries are not committed by accident.

The project report is available in [`report/RecipeMate_Project_Report.md`](report/RecipeMate_Project_Report.md) and as an editable Word document in the same folder.

Ingredient names are matched after trimming and case normalization. Recipe quantities are compared only when the pantry and recipe units are compatible. The app converts between grams and kilograms, millilitres and litres, and teaspoons and tablespoons. Other unit combinations are treated as incompatible and reported as missing.

## Project structure

```text
RecipeMate/
├── data/
│   └── recipes.json
├── report/
├── src/
│   └── recipemate.py
├── .gitignore
└── README.md
```

## Example

If the pantry has `pasta: 200 g`, `tomato: 2 piece`, `onion: 1 piece`, `olive oil: 1 tbsp`, and `salt: 1 tsp`, the 2-serving Vegetable Pasta recipe is marked **READY**. Requesting 4 servings doubles each required amount, and the app reports any shortfall.

## Limitations and future improvements

The bundled catalog is a small sample. Ingredient substitutions, nutrition data, automatic ingredient synonym matching, and conversion between mass and volume are outside the current scope. A future version could add recipe search, more recipes, a graphical interface, and a richer ingredient database.
