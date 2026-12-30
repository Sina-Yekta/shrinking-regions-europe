# Where Europe loses people, and where homes are unoccupied

![Two maps of Europe: population change from 2014 to 2020, and the share of unoccupied homes in 2021](map_population_and_unoccupied_homes.png)

**Question:** Which European regions lost people in the years before the 2021 census, how many homes are unoccupied there, and were new homes still built in the same regions?

## What the data shows

1,203 regions (NUTS 3) in 31 countries, with 243 million homes:

- **42% of the regions lost people** from 2014 to 2020 (503 of 1,203).
- **26% of the homes in these regions are unoccupied.** In the other regions it is 15%.
- **4.3 million homes were built from 2011 on** in the regions that lost people.
- Regions that lost more people tend to have a higher share of unoccupied homes. This is true inside 17 of the 22 countries with at least 10 regions. The link is strong in Norway, Denmark and Sweden, and weak in France and Romania.

"Unoccupied" means that nobody has their usual residence there. It includes holiday homes and second homes, so it does not mean vacant.

![Chart: population change and share of unoccupied homes, one dot for each region](chart_change_and_unoccupied.png)

*One dot is one region.*

## The notebook

[`shrinking_regions_europe.ipynb`](shrinking_regions_europe.ipynb) goes step by step: load the data, check it, calculate, join it with the map, and draw the figures. It loads everything directly from Eurostat.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sina-Yekta/shrinking-regions-europe/blob/main/shrinking_regions_europe.ipynb)

**Why Step 3 checks the data first**

- With 2011 as the first year, almost all of Romania seemed to lose more than 10% of its people, but in 2011 its regions added up to 6% more than the country. That is why the maps use 2014 to 2020.
- The province around Sofia seemed to lose 29% of its people. In the table, about 130,000 people move from the city to the province in 2013 and come back slowly until 2021. This is not a real movement, so both Sofia regions are left out.

## Data

- Eurostat, population on 1 January by age and NUTS 3 region: `demo_r_pjanaggr3`
- Eurostat, 2021 census, homes by occupancy, period of construction and NUTS 3 region: `cens_21dwop_r3`
- Eurostat GISCO, NUTS 2021 regions. © EuroGeographics for the administrative boundaries

## Limits

- The census puts holiday homes, second homes and vacant homes together.
- Countries collect the data in different ways, so differences between countries can come from the method.
- A NUTS 3 region is still large. A growing city can hide shrinking villages around it.

## Next steps

1. Go to municipalities or the 1 km census grid, starting with Lazio.
2. Separate holiday homes from vacant homes.
3. Turn the number of homes into floor area and materials, and connect it with life-cycle carbon.

## About

Sina Yektaye Zarkahi, MSc candidate in Urban Regeneration, Sapienza University of Rome · [ORCID 0009-0003-8034-1082](https://orcid.org/0009-0003-8034-1082)

A first exercise in GIS and Python with real data, December 2026.
