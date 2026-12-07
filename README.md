# Do hazards travel in packs?

A hazard co-occurrence project on 191 countries

This is the second project in a series on disaster risk. The first one asked whether five capacity indicators really measure one thing. This one asks a different question about the same countries: do the hazard types a country faces arrive together, or is each hazard tied to its own geography?

## The question

If hazards come in packs, then preparing for one hazard also prepares a country for the others, and money and training can be aimed at countries with that combination. If each hazard has its own geography, then each country should prepare for its own type and nothing else. The two answers imply very different policies, so it is worth testing rather than assuming.

## Data

INFORM Risk, Mid-2026 release, the hazard and exposure side only. Nine components for 191 countries, each scored from 0 to 10: earthquake, river flood, tsunami, tropical cyclone, coastal flood, drought, epidemic, projected conflict probability and current conflict intensity.

Each component becomes zero or one at a cut-off of 5, and a country's hazard count is the number of components at 5 or more.

## Method

•⁠  ⁠The phi coefficient between every pair of hazard types, which is the correlation between two binary variables. Zero means no relation.
•⁠  ⁠A null test: 499 permutations where each hazard column is shuffled on its own. That keeps how many countries face each hazard, but destroys any relation between hazards. The observed separation is compared with that distribution.
•⁠  ⁠Countries are grouped by the similarity of their hazard profiles, using Jaccard distance and average linkage.
•⁠  ⁠The capacity score from the first project is rebuilt from the same World Bank and ILO files with the same rules, then related to the hazard count, raw and with the hazard level held fixed.

## What I found

*Hazards come in two families.* Inside the coastal and geophysical family the average phi is 0.227. Inside the inland and social family it is 0.258. Between the two families it is -0.014, which is no relation at all.

•⁠  ⁠Coastal and geophysical: earthquake, tsunami, coastal flood, tropical cyclone.
•⁠  ⁠Inland and social: river flood, drought, epidemic, projected conflict, conflict intensity.

![Heatmap of phi between the nine hazard types, with the two families separated by a line](hazard_similarity.png)

The strongest link in the whole table is 0.63 between projected conflict and current conflict intensity. Then 0.37 between tsunami and coastal flood, and 0.34 between earthquake and tsunami. Drought and tropical cyclone almost never meet: they share only India and Vanuatu.

*The separation is not chance.* The observed separation is 0.257. The mean under permutation is -0.001 and the 99th percentile is 0.058, so none of the 499 permutations came close. p is below 0.002.

*Countries group too.* Ten groups. The largest has 60 countries, mostly Africa and Asia, with a median of 5 hazard types out of 9. Another has 37, mostly Europe, Canada, Australia and Egypt, with a median of 2. Fifteen are small island states such as Fiji, Barbados and Belize. Five countries face none of the nine at 5 or more: Cabo Verde, Luxembourg, Palau, Portugal and Singapore.

![World map of the number of hazard types at 5 or more per country](multihazard_map.png)

India is the only country at 9 of 9. Iran, Mexico, Myanmar and Venezuela are at 8.

*The link to capacity flips, and this is the main result.* Raw, a higher hazard count goes with weaker capacity: Spearman -0.349. The hazard score itself goes with capacity at -0.507, so part of that is just the hazard level. Holding the hazard level fixed, the partial correlation between the hazard count and capacity is +0.15, with p = 0.0385.

![Left: capacity against the number of hazard types. Right: the same countries after removing the hazard score](count_vs_capacity.png)
So among countries at the same level of hazard, facing more types goes with slightly stronger capacity, not weaker. The count on its own is a misleading measure because it is close to the hazard level. What matters is severity, not variety.

## Limits

•⁠  ⁠The cut-off of 5 is a choice. The raw correlation is stable at other cut-offs, but the count itself moves.
•⁠  ⁠The epidemic component behaves like the conflict indicators rather than like a natural hazard. That is a result, not a mistake, but it means the social family is not only about conflict.
•⁠  ⁠The hazard count is close to the hazard score, so it is not a second independent measure of exposure.
•⁠  ⁠The country groups depend on the clustering method and on the cut-off.
•⁠  ⁠Nothing here is causal. This is association between published indicators.

## Code

The notebook ⁠ hazard_cooccurrence.ipynb ⁠ runs top to bottom in 24 cells. Packages: pandas, numpy, scipy, matplotlib, geopandas.

The first project is at https://github.com/alaamd-1000/hazard-capacity

Source: INFORM. 2026. INFORM Risk Index midterm 2026. https://drmkc.jrc.ec.europa.eu/inform-index
Data: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/
