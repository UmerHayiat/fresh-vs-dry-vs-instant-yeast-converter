# Fresh vs Dry vs Instant Yeast Converter

Free tool: [The Yield Grid](https://theyieldgrid.com/fresh-vs-dry-vs-instant-yeast-converter/)

Convert yeast between fresh cake, active dry and instant dry by weight, volume or retail packaging — with the dough-water adjustment that the swap quietly requires.

## How the conversion works

Every conversion normalizes through instant dry yeast as the base:

- `baseIdy = srcGrams / POTENCY[srcType]`
- `tgtGrams = baseIdy * POTENCY[tgtType]`

Potency constants: instant dry 1.0, active dry 1.25, fresh cake 3.0. Fresh yeast is mostly water, so swapping types also moves dough hydration: `waterDiff = (tgtGrams * MOISTURE[tgtType]) - (srcGrams * MOISTURE[srcType])` with moisture constants 0.05 (instant dry), 0.08 (active dry) and 0.70 (fresh cake).

Retail and spoon units normalize to grams first: 1 US packet = 7.0 g, 1 US fresh cake = 17.0 g, 1 EU block = 42.0 g, dry yeast spoons at 3.111111 g/tsp (7.0 / 2.25), crumbled fresh yeast at 3.80 g/tsp, tablespoons at 3x tsp.

## Worked examples

**10 g instant dry → fresh cake.** Base IDY is 10 / 1.0 = 10 g, so fresh = 10 * 3.0 = **30.0 g**. The water adjustment is 30 * 0.70 - 10 * 0.05 = **20.5 g** — hold back about 20 g of dough water or the dough runs wetter than the recipe intended.

**10 g instant dry → active dry.** 10 * 1.25 = **12.5 g**, and active dry needs blooming: the tool reserves max(15, round(12.5 * 4)) = **50 mL** of warm water for proofing.

**One 7 g packet of instant dry → fresh.** 7 * 3.0 = **21.0 g** fresh cake — just over one 17 g US cake. In spoons, that same packet is 7 / 3.111111 = **2.25 tsp** of instant dry.

**Baker's percentage check.** 10 g instant dry on 500 g flour is 2.0% — inside the normal band. The tool flags high-yeast danger above 3.0% (instant dry), 3.75% (active dry) or 9.0% (fresh cake), and cold-fermentation territory under 0.15% instant dry.

## Notes

- Source quantity validates from 0.05 to 5,000 g; optional flour weight from 10 to 100,000 g.
- Teaspoon results round to quarter-spoon thresholds (0.125 / 0.375 / 0.625 / 0.875) so spoon measures stay practical.
- Measuring fresh cake by spoon triggers a crumb-density caution — weigh it when you can.
- High-sugar dough triggers an osmotic stress warning; standard yeast struggles there and osmotolerant strains exist for a reason.
