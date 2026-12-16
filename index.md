---
layout: default
title: "Does Processing Create Local Growth? Satellite Evidence from Indonesian Nickel, 2000-2025"
---

# Does processing create local growth?

### Satellite evidence from Indonesian nickel, 2000-2025

**Indra Liauw-Prior** · Spatial Economist · MSc Local Economic Development, LSE

[CV](https://github.com/indraliauwprior/indraliauwprior.github.io/blob/main/CV.pdf) · [LinkedIn](https://www.linkedin.com/in/indra-liauw-prior-1a2b3c) · [Portfolio home](https://indraliauwprior.github.io/) · [GitHub](https://github.com/indraliauwprior) · [Email](mailto:indraliauwprior@gmail.com)

*MSc dissertation, London School of Economics. Awarded a Distinction.*

---

## Summary

In 2014 Indonesia banned exports of raw nickel ore. The idea was to force processing onshore, and it worked in one sense: the number of smelters went from a handful to more than 50. What's less clear is whether those smelters are building local economies or just operating as enclaves cut off from their surroundings.

There's very little local economic data for the regions involved, so I used satellite data instead. I built a panel of 1.5 km hexagonal grid cells across Sulawesi and North Maluku, covering 2001 to 2025, and tracked four outcomes: forest clearance, built-up surface, built-up probability and night-time light. The main exposure is distance to the nearest smelter cluster.

The main results:

1. Activity is concentrated around smelters. Doubling the distance from a smelter is associated with 25% less built-up surface, 67% less night-time light and 11% lower built-up probability.
2. Smelters and mines look very different from space. Light and construction spread out from smelters, light up to about 30 km and construction up to about 15 km. Around mining concessions there is almost nothing beyond a small amount of light.
3. Mining clearance moved towards future smelter sites after the 2009 announcement and peaked shortly after the 2014 ban. Only 2 of the 13 smelter clusters existed in 2014, so extraction was reorganising ahead of processing.
4. Night-time light follows smelter commissioning, not policy dates. Once I line events up by the year each smelter opened, the pre-period is flat and light rises steadily afterwards.

![Night-time light around nickel smelters, North Maluku](images/Maluku.png)

*Night-time light around the smelter park in North Maluku, 2017 and 2025.*

---

## Background

Indonesia is the world's largest nickel producer. The export ban was legislated in Mining Law No. 4 of 2009, enforced in 2014, relaxed in 2017 and reinstated in full in 2020. It was the centrepiece of the government's downstreaming policy (*hilirisasi*), and it led to a dispute with the EU at the WTO.

The debate over whether it has helped local development comes down to two competing views. One is that smelters form industrial clusters that pull in suppliers, workers and services. The other is that they are enclaves with few links to the places around them (Phelps, Atienza and Arias, 2015), or "nationalist enclaves" in Warburton's (2024) phrase. These two views predict different spatial patterns. A cluster should produce activity that spreads out and decays with distance. An enclave shouldn't produce much at all outside its fence. That difference is something satellite data can pick up.

---

## Data

| Dataset | What it measures | Resolution | Years |
|---|---|---|---|
| VIIRS annual night-time light v2.1 (Elvidge et al., 2021) | Night-time luminosity | 750 m | 2013-2025 |
| Hansen Global Forest Change v1.13 (Hansen et al., 2013) | Forest loss, split into inside and outside mining concessions | 30 m | 2001-2025 |
| GHSL built-up surface (Pesaresi et al., 2024) | Built-up area | 100 m | 2000, 2005, 2010, 2015, 2020 |
| Dynamic World (Brown et al., 2022) | Probability a pixel is built-up | 10 m | 2016-2025 |
| Smelter locations (Schreier et al., 2025) | Location of every known smelter | Points | I added commissioning dates myself |
| Mining concessions (ESDM, 2026) | Legal concession boundaries | Polygons | Current |

Each dataset has gaps, which is why I used four of them. Forest clearance is the only one covering the whole policy period. Night-time light and Dynamic World only start after the ban, so they can't show what happened before it, but they are the better measures of economic activity. Night-time light also tends to undercount rural and agricultural activity, which makes it more useful here for picking up structural change than for measuring output.

---

## Method

### Grid and sample

I built a 1.5 km hexagonal grid over Sulawesi and North Maluku in ArcGIS (117,522 cells) and aggregated each satellite dataset to the grid in Google Earth Engine. The analysis sample keeps the 22,292 cells within 50 km of a smelter cluster. It also drops cells within 1 km of a smelter, so that the results pick up activity around the industrial core rather than the glare from the plants themselves.

Smelters were grouped into 13 clusters with DBSCAN, so that an industrial park with a dozen smelters counts as one site rather than twelve. Search distances of 3, 5 and 8 km all gave the same 13 clusters.

Mining clearance is forest loss inside a concession boundary, and non-mining clearance is forest loss outside it. This rests on the assumption that clearance inside concessions is mining-related, so I also test buffers of 1, 2 and 5 km around the boundaries.

### Estimation

The main estimator is Poisson pseudo-maximum likelihood (PPML), because most cells are zero in most years and PPML handles that well (Santos Silva and Tenreyro, 2011). I report OLS on asinh-transformed outcomes as a check on direction and significance. Every model has kabupaten (district) and year fixed effects, and standard errors are clustered by smelter cluster.

$$
E[Y_{it}] = \exp(\beta_1 \ln \text{distsmelter}_i + \beta_2 \ln \text{distmine}_i + \mu_d + \tau_t)
$$

On top of the baseline gradient, I ran four designs:

- **Policy periods.** The distance gradient is interacted with each policy period (announcement, first ban, relaxation, second ban) to see how it changes over time.
- **Distance bands.** Cells are grouped into 2-5, 5-15, 15-30 and 30-50 km bands to show where effects stop.
- **Staggered event study.** Treatment is aligned to the year each smelter cluster was commissioned, using the Callaway and Sant'Anna (2021) estimator. Commissioning dates range from 2010 to 2024, with most after 2019.
- **Placebo.** The same clearance models are run on forest loss outside mining concessions.

### Inference with 13 clusters

Having only 13 clusters is the main statistical weakness, since clustered standard errors can be too small with so few groups. To deal with it, I evaluate test statistics against a t distribution with 12 degrees of freedom, re-run every main result 13 times dropping one cluster each time, and use joint Wald tests for the period coefficients rather than reading individual stars.

---

## Results

### Activity is concentrated around smelters, not mines

| | Clearance | Built-up surface | Night-time light | Built-up probability |
|---|---|---|---|---|
| Log distance to smelter | -0.870*** | -0.406*** | -1.598*** | -0.161*** |
| Log distance to mine | | 0.025 | -0.090* | 0.005 |

*PPML with kabupaten and year fixed effects. \* p < 0.05, \*\*\* p < 0.001. The clearance and mine distance pairing is left out because active mines are defined by clearance.*

All four outcomes fall off with distance from smelters. Distance from mines matters for almost nothing, apart from a small effect on light. The night-time light result holds when the 20 brightest cells are dropped, which rules out the effect coming only from industrial flaring.

### Light and construction spread out, then stop

In the distance bands, night-time light in the 2-5 km band is about 54 times that of the 30-50 km band, after fixed effects. The effect drops sharply after 15 km and is close to zero by 30 km. Built-up probability follows the same pattern but fades out earlier, by about 15 km. Splitting the sample into rings confirms this: there is no significant gradient between 25 and 50 km.

### Mining clearance moved towards future smelter sites

![Mining clearance by distance from smelter](images/clearance_bands.png)

*Mean mining clearance by distance band. Dashed lines mark the 2009 announcement, the 2014 ban, the 2017 relaxation and the 2020 reinstatement.*

Before 2009, the clearance gradient shows no clear trend. After the announcement, clearance rose most in the cells closest to sites that would later host smelters, and it peaked in 2015-16. Non-mining clearance shows no such pattern.

This result is weaker than the others. The OLS period coefficients change significantly over time (joint test p = 0.01 with the few-cluster correction), but the PPML ones don't (p = 0.11). So the evidence for reorganisation depends on functional form.

### Light follows commissioning

![Event study aligned to smelter commissioning](images/DID.png)

*Effect on night-time light (asinh) in cells within 15 km of a smelter cluster, by years since commissioning. Shaded area is a 95% simultaneous confidence band.*

There is no pre-trend in the eight years before commissioning, and only a slight rise in the year before, which fits construction. After commissioning, light rises steadily. The overall average effect is 0.12 (95% CI 0.02 to 0.22). The estimates furthest out rest on only the earliest clusters, so they are less reliable.

This also explains why the period estimates for night-time light look uneven. Smelters opened at different times, so any single policy date averages over sites at very different stages.

---

## Limitations

- **Spatial form, not linkages.** The data show activity spreading out from smelters, which is what a cluster would look like. It doesn't show procurement, employment, wages or supplier relationships, which would need firm-level data.
- **Location isn't random.** Smelters are built near coasts, ports and existing towns, all of which are linked to economic activity anyway. District fixed effects absorb differences between districts but not within them.
- **Distance is fixed over time.** Distance to the nearest smelter is measured for the whole period, even though most smelters opened after 2019. Before then, it measures proximity to future processing capacity. The commissioning event study is the design that addresses this.
- **Uneven coverage.** Only forest clearance spans the whole policy period, so night-time light and built-up results can't be compared directly with the clearance results over time.
- **Clearance isn't labelled by cause.** Hansen data record forest loss, not why it happened, so concession boundaries are an imperfect way to separate mining from everything else.
- **13 clusters.** The corrections help, but the results are specific to Sulawesi and North Maluku. These regions hold most of Indonesia's smelters but not all of them.

The growth has also come at an environmental cost. Mining clearance expanded quickly, most smelters still run on coal, and most output goes to steel rather than EV batteries (Schreier et al., 2025).

---

## What this means for policy

The ban didn't raise local activity directly. It led to smelters being built, and local activity followed once they started running. That suggests the local gains come from the processing sites themselves, which matters for countries that want downstream industry without a broad export ban and a WTO dispute (WTO, 2026). Policy aimed at the sites, such as the polytechnic opened near the Morowali Industrial Park (Saputra, 2025), may do more for local development than requirements to divest to domestic firms (Khalil and Broughel, 2025).

---

## Tools

ArcGIS (grid construction, DBSCAN clustering, distance calculations) · Google Earth Engine (satellite extraction) · R (fixest, did, tidyverse, ggplot2)

## Code and full paper

- [Full dissertation (PDF)](https://github.com/indraliauwprior/Nickel-Mining-in-Indonesia/blob/main/Dissertation%20Write%20Up.pdf)
- [R code: estimation, robustness checks and figures](https://github.com/indraliauwprior/Nickel-Mining-in-Indonesia/blob/main/code/regression.rmd)
- [Google Earth Engine scripts: satellite data extraction](https://github.com/indraliauwprior/Nickel-Mining-in-Indonesia/blob/main/code/gee_code.md)

---

## References

Bosker, M., van den Herik, E.-M., Pelzl, P. and Poelhekke, S. (2025) 'The (un)intended consequences of export restrictions: Evidence from Indonesia', CEPR Discussion Paper DP20791.

Brown, C.F. et al. (2022) 'Dynamic World, near real-time global 10 m land use land cover mapping', *Scientific Data*, 9(1), p. 251.

Callaway, B. and Sant'Anna, P.H.C. (2021) 'Difference-in-differences with multiple time periods', *Journal of Econometrics*, 225(2), pp. 200-230.

Elvidge, C.D., Zhizhin, M., Ghosh, T., Hsu, F.-C. and Taneja, J. (2021) 'Annual time series of global VIIRS nighttime lights derived from monthly averages: 2012 to 2019', *Remote Sensing*, 13(5), p. 922.

ESDM (2026) *Minerba One*. Kementerian Energi dan Sumber Daya Mineral Republik Indonesia.

Hansen, M.C. et al. (2013) 'High-resolution global maps of 21st-century forest cover change', *Science*, 342(6160), pp. 850-853.

Khalil, S.B. and Broughel, A. (2025) 'Stainless success, battery lag: Evaluation of Indonesia's resource nationalism in nickel', *The Extractive Industries and Society*, 23, p. 101677.

Markusen, A. (1996) 'Sticky places in slippery space: A typology of industrial districts', *Economic Geography*, 72(3), pp. 293-313.

Pesaresi, M. et al. (2024) 'Advances on the Global Human Settlement Layer by joint assessment of Earth Observation and population survey data', *International Journal of Digital Earth*, 17(1), p. 2390454.

Phelps, N.A., Atienza, M. and Arias, M. (2015) 'Encore for the enclave: The changing nature of the industry enclave with illustrations from the mining industry in Chile', *Economic Geography*, 91(2), pp. 119-146.

Santos Silva, J.M.C. and Tenreyro, S. (2011) 'Further simulation evidence on the performance of the Poisson pseudo-maximum likelihood estimator', *Economics Letters*, 112(2), pp. 220-222.

Saputra, E.E. (2025) 'Technological innovation and talent: The spearhead of downstream processing in Morowali', *Kompas.id*.

Schreier, M. et al. (2025) *Increasing transparency and traceability of nickel smelter projects in Indonesia*. Center for Global Sustainability, University of Maryland.

Warburton, E. (2024) 'Nationalist enclaves: Industrialising the critical mineral boom in Indonesia', *The Extractive Industries and Society*, 20, p. 101564.

WTO (2026) *DS592: Indonesia - Measures relating to raw materials*. World Trade Organization.
