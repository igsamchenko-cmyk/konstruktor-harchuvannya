# Food data provenance and limitations

The built-in food table is a product-planning dataset, not a laboratory database. Values represent common foods and practical portions; recipes and brands can differ materially.

Fields `k`, `p`, `f`, `cb`, and `fb` describe energy, protein, fat, carbohydrate, and fiber per 100 g. The quality fields `na`, `sf`, and `sug` are explicit only where present. When absent, the UI's quality indicator uses documented heuristics and must remain labelled as an estimate.

## Provenance policy for future records

Every new or revised record should be reviewed against a named authoritative composition source or a photographed manufacturer label and should carry, in a versioned source table:

- stable product ID;
- source organization or brand;
- source URL or label reference;
- retrieval/review date;
- prepared/raw basis and serving basis;
- confidence: measured label, authoritative database, recipe estimate, or heuristic;
- reviewer and change reason.

The current legacy table does not yet provide that metadata per record. Until it does, sodium, saturated-fat, and free-sugar totals must not be represented as clinical measurements. Version history belongs in Git and material data changes belong in [CHANGELOG.md](CHANGELOG.md).

## Reviewed quality metrics

USDA FoodData Central SR Legacy reference values reviewed on 2026-12-01. Sodium and saturated fat are per 100 g of the stated food. Free sugar is zero for the plain oil and intact, unsweetened produce according to the [WHO definition](https://www.who.int/news-room/fact-sheets/detail/healthy-diet).

| Product ID | Food and basis | Source | Sodium (mg) | Saturated fat (g) | Free sugar (g) |
| --- | --- | --- | ---: | ---: | ---: |
| `f01` | Plain olive oil | [USDA FDC 171413](https://fdc.nal.usda.gov/food-details/171413/nutrients) | 2 | 13.808 | 0 |
| `v01` | Raw cucumber with peel | [USDA FDC 168409](https://fdc.nal.usda.gov/food-details/168409/nutrients) | 2 | 0.037 | 0 |
| `r01` | Raw apple with skin | [USDA FDC 171688](https://fdc.nal.usda.gov/food-details/171688/nutrients) | 1 | 0.028 | 0 |

Each daily quality card reports how many nonzero portions use an estimated value for that metric. Explicit values on other legacy records can still be approximations. Brand-specific ingredients and cross-contact are outside the preset data. Built-in dietary exclusions are recorded on individual products and recipes under `excludes`.
