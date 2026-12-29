# Keto Companion: Food Scoring Model

A Python model that ranks 201 whole foods by how well they support a ketogenic diet, built from USDA nutrition data. It accompanies Keto Companion, a live nutrition tracker.

**[Try the live app](https://keto-companion-app.lovable.app)** · **[Read the notebook](kaggle-keto-analysis%20%283%29.ipynb)**

## Why

Keto cuts out most grains and fruit, which can leave gaps in nutrients such as magnesium and potassium. Most food lists rank by carbs alone. This model also scores protein, fat and the micronutrients keto tends to lack.

## Results

Top foods by score, from 0 (poor) to 1 (excellent):

| Food | Score |
| --- | --- |
| Anchovies, canned in olive oil | 0.922 |
| Egg yolk, dried | 0.915 |
| Swiss cheese | 0.905 |
| Whole egg, dried | 0.874 |
| Almonds, dry roasted, salted | 0.817 |

## How the score works

```
score = K × (0.6 × M + 0.4 × G)
```

| Part | What it measures |
| --- | --- |
| **M**: macros | The better of the food's protein and fat scores, so specialists like olive oil aren't penalized |
| **G**: micronutrient gaps | 11 nutrients keto tends to lack, as % of Daily Value, weighted in three tiers |
| **K**: keto gate | Full credit at 3 g net carbs or less per 100 g, falling to zero at 15 g |

Protein, fat and micronutrient values are scaled to 0–1 using the 5th and 95th percentiles, so outliers don't distort the ranking.

## Data

[USDA FoodData Central](https://fdc.nal.usda.gov/), Foundation Foods, April 2026 release. The notebook joins four tables: foods, nutrients, categories, and 170,469 nutrient records.

Two data problems shaped the cleaning:

- **Missing fiber values.** Dairy, egg and meat entries often have no fiber value, so a plain net-carb calculation would drop them. Missing fiber is treated as 0.
- **Mixed energy units.** "Energy" appears in both kcal and kJ under the same name, so values are selected by nutrient ID instead.

## Run it

The notebook was written on Kaggle. To run it elsewhere:

1. Download the Foundation Foods CSV files from [FoodData Central](https://fdc.nal.usda.gov/download-datasets).
2. Set `BASE` in the notebook to that folder.
3. Install the packages with `pip install pandas numpy matplotlib jupyter`, then run all cells.

## Limitations

- Scores are per 100 g, not per serving, so concentrated foods such as dried egg rank high.
- The weights are design choices, not clinically validated. This is not medical advice.
- The app was built with Lovable, and its source code is not in this repo.
