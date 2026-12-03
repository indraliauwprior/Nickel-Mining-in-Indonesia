---
layout: default
title: "Does Processing Create Local Growth? Satellite Evidence from Indonesian Nickel, 2000–2025"
---

# Does Processing Create Local Growth?

### Satellite Evidence from Indonesian Nickel, 2000–2025

**Indra Liauw-Prior** · Spatial Economist · MSc Local Economic Development, LSE

[CV](LINK) · [LinkedIn](https://www.linkedin.com/in/indra-liauw-prior-1a2b3c) · [Portfolio home](https://indraliauwprior.github.io/) · [GitHub](https://github.com/indraliauwprior) · [Email](mailto:indraliauwprior@gmail.com)

*MSc dissertation, London School of Economics. Awarded a Distinction.*

---

## Key findings

Indonesia's nickel ore export ban was meant to move processing onshore and build local industry. Using satellite data across 22,292 hexagonal grid cells around Indonesia's smelters, I find:

1. **The ban spatially reorganised the industry towards processing.** Mining-zone clearance concentrated around sites that would later host smelters. Only 2 of the 13 smelter clusters existed in 2014, so extraction moved in anticipation of processing.
2. **Smelters show the spatial signature of agglomeration; mines do not.** Night-time light decays steadily out to 30 km from smelters and new construction out to 15 km. Light in the closest distance band is over 53 times that of the furthest. Around mining concessions these effects are close to absent.
3. **Local activity follows smelter commissioning, not policy dates.** Aligned to commissioning, the event study shows a flat pre-period and steady growth afterwards. The ban worked through the facilities it induced, which explains why its local effects appear late and uneven.

![Night-time light around nickel smelters, Maluku](images/Maluku.png)
*Night-time light intensity around nickel smelters in Maluku. [Add years shown and what the colour scale means.]*

---

## The question

Indonesia holds the world's largest nickel reserves. Its downstreaming policy (*hilirisasi*) banned raw ore exports in 2014, partly relaxed the ban in 2017 and reimposed it in full in 2020. The aim was to capture more value at home, and a wave of smelter construction followed.

Whether this created local growth is debated. One view is that smelters form agglomerations, drawing suppliers, workers and services into a connected local economy. The other is that they remain extractive enclaves with few links to their surroundings (Phelps, Atienza and Arias, 2015). This project tests which spatial pattern the evidence supports.

---

## Data

Detailed local economic data does not exist for most of these regions, so I use satellite measures as proxies. Night-time light is well established as an economic proxy in spatial economics. Remote-sensed built-up probability is a newer measure, used here as a check on the light results. Forest clearance captures the footprint of mining itself.

![Data sources](images/Data%20Sources.png)

---

## Method

I build a hexagonal grid of 117,346 cells [add cell size] and keep the 22,292 cells within 50 km of a smelter. Three outcomes are tracked across the policy sequence: night-time light, built-up probability and forest clearance.

- **Policy-period difference-in-differences.** Compares mining zones with non-mining areas across the 2009 announcement, the 2014 ban, the 2017 relaxation and the 2020 reimposition. Estimated with both OLS and PPML.
- **Distance bands.** Measures how each outcome decays with distance from smelters and from mining concessions, to compare their spatial structure.
- **Staggered event study.** Aligns treatment with each smelter's commissioning date, which ranges from 2015 to 2020. I use the Sun and Abraham (2021) estimator, because standard two-way fixed effects can be biased when treatment timing is staggered. [Confirm this is the estimator you used.]
- **Placebo.** Repeats the clearance analysis outside mining zones.

---

## Results

### Mining clearance anticipated processing

The gradient in mining-zone clearance steepens across the policy sequence. The largest change comes at the first ban, and both estimators show a reversal in direction at the 2009 announcement, as firms built forward linkages ahead of the ban. The placebo outside mining zones shows no comparable movement. This result rests on the OLS specification; the PPML estimates are less clear.

### Smelters and mines have different spatial structures

Light and construction both decline steadily with distance from smelters: light out to 30 km and construction out to 15 km. Around mining concessions, there is little effect beyond a small spread of light. Extraction produces clearance and a light signature with no built environment. Processing produces both, well beyond the industrial core.

### Activity tracks commissioning

![Staggered difference-in-differences event study](images/DID.png)
*Event study aligned to smelter commissioning. [Add one line: what the y-axis measures and what the confidence bands show.]*

Aligned to commissioning, the pre-period is flat and growth is steady afterwards. An event study aligned to the 2020 reimposition shows no significant increase. That is consistent with the commissioning result: smelters opened at different times between 2015 and 2020, so a single policy date averages across facilities at different stages.

---

## Limitations

These results establish spatial form, not economic linkages. Procurement, employment and local supply relationships are not observed, so the agglomeration pattern is consistent with linkages but does not prove them. The quality of these clusters is also untested, and building lasting agglomerations is more complex than co-location alone (Markusen, 1996).

The growth has come at a significant environmental cost. Mining clearance expanded rapidly alongside the industry, most smelters still run on coal and much output goes to steel rather than EV batteries (Schreier et al., 2025). Smelters themselves may create few direct jobs (Bosker et al., 2025), so any employment gains likely depend on spillovers through local linkages.

---

## Policy implications

The export ban did not raise local activity directly. It induced smelter construction, and local activity followed once those facilities began operating. This matters for policymakers, because it suggests the gains come from developing processing sites rather than from the ban itself.

Governments wary of trade disputes like the one Indonesia faces with the EU at the WTO (WTO, 2026) could pursue site-focused policy instead of broad export bans. Local economic policy can also build on existing clusters with practical measures rather than mandated divestment to local firms (Khalil, 2025). One example is the polytechnic opened near the Morowali Industrial Park (Saputra, 2025).

---

## Code and full paper

- [Full dissertation (PDF)](LINK)
- [R code: grid construction, estimation and figures](LINK)
- [Google Earth Engine scripts: satellite data extraction](LINK)

---

## References

Abdurrachman, F. (2023) ‘Assessing nickel downstreaming in Indonesia | East Asia Forum’, 28 
September. Available at: 
https://eastasiaforum.org/2023/09/28/assessing-nickel-downstreaming-in-indonesia/ (Accessed: 
10 August 2026). 
Allcott, H. and Keniston, D. (2018) ‘Dutch Disease or Agglomeration? The Local Economic Effects of 
Natural Resource Booms in Modern America’, The Review of Economic Studies, 85(2), pp. 
695–731. Available at: https://doi.org/10.1093/restud/rdx042. 
Arias, M., Atienza, M. and Cademartori, J. (2014) ‘Large mining enterprises and regional development in 
Chile: between the enclave and cluster’, Journal of Economic Geography, 14(1), pp. 73–95. 
Atika, R.K., Werner, T. and Matsubae, K. (2026) ‘Dynamics of land transformation and carbon stock loss 
from nickel laterite open-pit mining in Indonesia’, Environmental Research Letters, 21(1), p. 
014036. Available at: https://doi.org/10.1088/1748-9326/ae318f. 
Auty, R.M. (1994) ‘Industrial policy reform in six large newly industrializing countries: The resource 
curse thesis’, World Development, 22(1), pp. 11–26. Available at: 
https://doi.org/10.1016/0305-750X(94)90165-1. 
Bosker, M., Herik, E.-M.V.D., Pelzl, P. and Poelhekke, S. (2025) ‘DP20791 The (Un)intended 
Consequences of Export Restrictions: Evidence from Indonesia’. Available at: 
https://cepr.org/publications/dp20791 (Accessed: 10 August 2026). 
Braunstein, J. and Chuchko, M. (2025) ‘Resource curse in the age of critical minerals: Geopolitical forces 
and market maturity’, Energy Research & Social Science, 127, p. 104247. Available at: 
https://doi.org/10.1016/j.erss.2025.104247. 
Brown, C.F., Brumby, S.P., Guzder-Williams, B., Birch, T., Hyde, S.B., Mazzariello, J., Czerwinski, W., 
Pasquarella, V.J., Haertel, R., Ilyushchenko, S., Schwehr, K., Weisse, M., Stolle, F., Hanson, C., 
Guinan, O., Moore, R. and Tait, A.M. (2022) ‘Dynamic World, Near real-time global 10 m land 
use land cover mapping’, Scientific Data, 9(1), p. 251. Available at: 
https://doi.org/10.1038/s41597-022-01307-4. 
Callaway, B. and Sant’Anna, P.H.C. (2021) ‘Difference-in-Differences with multiple time periods’, 
Journal of Econometrics, 225(2), pp. 200–230. 
Callaway, B., Goodman-Bacon, A. and Sant’Anna, P.H.C. (2024) ‘Difference-in-differences with a 
Continuous Treatment’. National Bureau of Economic Research (Working Paper Series). 
Available at: https://doi.org/10.3386/w32117. 
Cheng, Y.-T., Hoang, N.T., Shinoda, Y., Islam, K., Motoshita, M., Kadoya, T. and Kanemoto, K. (2026) 
‘Mapping global resource driven nature loss in the mining sector from 2001 to 2022’, Nature 
Communications, 17(1), p. 6936. Available at: https://doi.org/10.1038/s41467-026-73792-9. 
De Haas, R. and Poelhekke, S. (2019) ‘Mining matters: Natural resource extraction and firm-level 
constraints’, Journal of International Economics, 117(C), pp. 109–124. 
Doraisami, A. (2015) ‘Has Malaysia really escaped the resource curse? A closer look at the political 
economy of oil revenue management and expenditures’, Resources Policy, 45, pp. 98–108. 
Available at: https://doi.org/10.1016/j.resourpol.2015.03.008. 
Dutu, R. (2015) Making the most of natural resources in Indonesia. OECD Publishing. 
Elvidge, C.D., Zhizhin, M., Ghosh, T., Hsu, F.-C. and Taneja, J. (2021) ‘Annual Time Series of Global 
VIIRS Nighttime Lights Derived from Monthly Averages: 2012 to 2019’, Remote Sensing, 13(5), 
p. 922. Available at: https://doi.org/10.3390/rs13050922. 
ESRI (2026) World Imagery - Overview, arcgis. Available at: 
https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9#overview 
(Accessed: 10 August 2026). 
Gibson, J., Alimi, O. and Boe-Gibson, G. (2025) ‘Lost in Translation? A Critical Review of Economics 
Research Using Nighttime Lights Data’, Remote Sensing, 17(7), p. 1130. Available at: 
https://doi.org/10.3390/rs17071130. 
Gibson, J., Olivia, S. and Boe‐Gibson, G. (2020) ‘NIGHT LIGHTS IN ECONOMICS: SOURCES AND 
USES1’, Journal of Economic Surveys, 34(5), pp. 955–980. Available at: 
https://doi.org/10.1111/joes.12387. 
Global Administrative Areas. GADM (2026). University of California, Berkley. Available at: 
https://gadm.org/ (Accessed: 10 August 2026). 
Global Trade Update (June 2026): The shifting dynamics of critical minerals trade (June 2026). (2026). 
UN trade and Development. Available at: 
https://unctad.org/publication/global-trade-update-june-2026-shifting-dynamics-critical-minerals
trade (Accessed: 10 August 2026). 
Hansen, B.E. (2022) ‘Jackknife standard errors for clustered regression’, University of Wisconsin 
[Preprint]. 
Hansen, M.C., Potapov, P.V., Moore, R., Hancher, M., Turubanova, S.A., Tyukavina, A., Thau, D., 
Stehman, S.V., Goetz, S.J., Loveland, T.R., Kommareddy, A., Egorov, A., Chini, L., Justice, C.O. 
and Townshend, J.R.G. (2013) ‘High-Resolution Global Maps of 21st-Century Forest Cover 
Change’, Science, 342(6160), pp. 850–853. 
Hansen, M.C., Stehman, S.V. and Potapov, P.V. (2010) ‘Quantification of global gross forest cover loss’, 
Proceedings of the National Academy of Sciences, 107(19), pp. 8650–8655. Available at: 
https://doi.org/10.1073/pnas.0912668107. 
He, T., Song, H. and Guo, A. (2022) ‘Can Small Industrial Platforms Achieve Large Space Spillover? 
Identifying the Spatial Spillover Scope of Characteristic Towns Using the Gradient Difference 
Method’, Remote Sensing, 14(16), p. 3851. Available at: https://doi.org/10.3390/rs14163851. 
Hengl, T. (2006) ‘Finding the right pixel size’, Computers & Geosciences, 32(9), pp. 1283–1298. 
Available at: https://doi.org/10.1016/j.cageo.2005.11.008. 
Hill, H., Resosudarmo, B. and Vidyattama, Y. (2008) ‘Indonesia’S Changing Economic Geography’, 
Bulletin of Indonesian Economic Studies, 44(3), pp. 407–435. 
Hirschman, A.O. (1987) ‘Linkages’, The New Palgrave Dictionary of Economics. Palgrave Macmillan, 
London, pp. 1–10. Available at: https://doi.org/10.1057/978-1-349-95121-5_916-1. 
Hutasavi, S. and Chen, D. (2024) ‘Exploring the industrial growth and poverty alleviation through 
space-time data mining from night-time light images: a case study in Eastern Economic Corridor 
(EEC), Thailand’, International Journal of Remote Sensing, 45(21), pp. 7803–7825. Available at: 
https://doi.org/10.1080/01431161.2022.2112111. 
Iammarino, S. and McCann, P. (2013) ‘Multinationals and Economic Geography’, Books [Preprint]. 
Available at: https://ideas.repec.org//b/elg/eebook/15181.html (Accessed: 10 August 2026). 
Khalil, S.B. and Broughel, A. (2025) ‘Stainless success, battery lag: Evaluation of Indonesia’s resource 
nationalism in nickel’, The Extractive Industries and Society, 23, p. 101677. Available at: 
https://doi.org/10.1016/j.exis.2025.101677. 
Kowalski, P. and Legendre, C. (2023) Raw materials critical for the green transition: Production, 
international trade and export restrictions. OECD Trade Policy Papers 269. Available at: 
https://doi.org/10.1787/c6bb598b-en. 
Lehnert, P., Niederberger, M., Backes-Gellner, U. and Bettinger, E. (2023) ‘Proxying economic activity 
with daytime satellite imagery: Filling data gaps across time and space’, PNAS Nexus, 2(4), p. 
pgad099. Available at: https://doi.org/10.1093/pnasnexus/pgad099. 
Liu, X. (2016) ‘Chapter 3 - Linear mixed-effects models’, Methods and Applications of Longitudinal 
Data Analysis. Oxford: Academic Press, pp. 61–94. Available at: 
https://doi.org/10.1016/B978-0-12-801342-7.00003-4. 
Liu, Y., Hu, C., Zhan, W., Sun, C., Murch, B. and Ma, L. (2018) ‘Identifying industrial heat sources using 
time-series of the VIIRS Nightfire product with an object-oriented approach’, Remote Sensing of 
Environment, 204, pp. 347–365. Available at: https://doi.org/10.1016/j.rse.2017.10.019. 
Manubag, N.M. (2026) Indonesia – Mining by the numbers, 2024, S&P Global Market Intelligence. 
Available at: 
https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/01/indonesia-mini
ng-by-the-numbers-2024 (Accessed: 10 August 2026). 
Markusen, A. (1996). Sticky Places in Slippery Space: A Typology of Industrial Districts. Economic 
Geography, 72(3), 293–313. https://doi.org/10.2307/144402 
Minerba (2026) Minerba One. Kementrian Energi dan Sumber Daya Mineral Republik Indonesia 
(ESDM). Available at: https://momi.minerba.esdm.go.id/gisportal/home/ (Accessed: 10 August 
2026). 
Moats, M.S. and Davenport, W.G. (2014) ‘Chapter 2.2 - Nickel and Cobalt Production’, in S. 
Seetharaman (ed.) Treatise on Process Metallurgy. Boston: Elsevier, pp. 625–669. Available at: 
https://doi.org/10.1016/B978-0-08-096988-6.00026-2. 
Morris, M., Kaplinsky, R. and Kaplan, D. (2012) ‘“One thing leads to another”—Commodities, linkages 
and industrial development’, Resources Policy, 37(4), pp. 408–416. Available at: 
https://doi.org/10.1016/j.resourpol.2012.06.008. 
Mudd, G.M. (2009) ‘Nickel sulfide versus laterite: the hard sustainability challenge remains’. 
Proceedings of the 48th Conference of Metallurgists, Metallurgical Society of CIM Westmount, 
QC, Canada, pp. 23–26. 
Nur, H., Chaturvedi, A. and Pavlov, V. (2025) ‘Addressing geographical challenges in locating strategic 
nickel industrial parks: a case study of Indonesia’, Cogent Business & Management, 12(1), p. 
2547088. Available at: https://doi.org/10.1080/23311975.2025.2547088. 
Owen, J.R., Kemp, D., Lechner, A.M., Harris, J., Zhang, R. and Lèbre, É. (2023) ‘Energy transition 
minerals and their intersection with land-connected peoples’, Nature Sustainability, 6(2), pp. 
203–211. Available at: https://doi.org/10.1038/s41893-022-00994-6. 
Pambudi, P.A. (2025) ‘The Paradox of Nickel Investment in Indonesia’, Environmental Pollution Journal, 
5(3), pp. 299–319. Available at: https://doi.org/10.58954/epj.v5i3.339. 
Pesaresi, M., Schiavina, M., Politis, P., Freire, S., Krasnodębska, K., Uhl, J.H., Carioli, A., Corbane, C., 
Dijkstra, L., Florio, P., Friedrich, H.K., Gao, J., Leyk, S., Lu, L., Maffenini, L., Mari-Rivero, I., 
Melchiorri, M., Syrris, V., Van Den Hoek, J. and Kemper, T. (2024) ‘Advances on the Global 
Human Settlement Layer by joint assessment of Earth Observation and population survey data’, 
International Journal of Digital Earth, 17(1), p. 2390454. Available at: 
https://doi.org/10.1080/17538947.2024.2390454. 
Phelps, N. A., Atienza, M., & Arias, M. (2015). Encore for the Enclave: The Changing Nature of the 
Industry Enclave with Illustrations from the Mining Industry in Chile. Economic Geography, 
91(2), 119–146. https://doi.org/10.1111/ecge.12086 
Potter, A., & Watts, H. D. (2014). Revisiting Marshall’s Agglomeration Economies: Technological 
Relatedness and the Evolution of the Sheffield Metals Cluster. Regional Studies, 48(4), 603–623. 
https://doi.org/10.1080/00343404.2012.667560   
Prebisch, R. (1950). The economic development of Latin America and its principal problems. United 
Nations. 
Pustejovsky, J.E. and Tipton, E. (2018) ‘Small sample methods for cluster-robust variance estimation and 
hypothesis testing in fixed effects models’, Journal of Business & Economic Statistics, 36(4), pp. 
672–683. Available at: https://doi.org/10.1080/07350015.2016.1247004. 
Qin, X., Wang, X. and Kwan, M.-P. (2023) ‘The contrasting effects of interregional networks and local 
agglomeration on R&D productivity in Chinese provinces: Insights from an empirical spatial 
Durbin model’, Technological Forecasting and Social Change, 193(C). Available at: 
https://ideas.repec.org//a/eee/tefoso/v193y2023ics0040162523002937.html (Accessed: 10 August 
2026). 
Resosudarmo, B.P. (2006) The Politics and Economics of Indonesia’s Natural Resources. Resources for 
the Future. 
Ross, M.L. (2004) ‘How Do Natural Resources Influence Civil War? Evidence from Thirteen Cases’, 
International Organization, 58(1), pp. 35–67. 
Santos Silva, J.M.C. and Tenreyro, S. (2011) ‘Further simulation evidence on the performance of the 
Poisson pseudo-maximum likelihood estimator’, Economics Letters, 112(2), pp. 220–222. 
Saputra, E.E. (2025) Technological Innovation and Talent: The Spearhead of Downstream Processing in 
Morowali, Kompas.id. Kompas. Available at: 
https://www.kompas.id/artikel/en-inovasi-teknologi-dan-talenta-ujung-tombak-hilirisasi-di-moro
wali (Accessed: 10 August 2026). 
Schreier, M., Amin, D., Shah, K., Brown, C., Rader, A., Cui, R. and Hultman, N. (2025) ‘Increasing 
transparency and traceability of nickel smelter projects in Indonesia’, Center for Global 
Sustainability, University of Maryland. 
Singer, H. W. (1950). The Distribution of Gains between Investing and Borrowing Countries. The 
American Economic Review, 40(2), 473–485. 
Stanimirova, R., Harris, N., Reytar, K., Wang, K. and Barbanell, M. (2024) ‘Mining Is Increasingly 
Pushing into Critical Rainforests and Protected Areas’. Available at: 
https://www.wri.org/insights/how-mining-impacts-forests (Accessed: 4 August 2026). 
Talitha, T., Firman, T. and Hudalah, D. (2020) ‘Welcoming two decades of decentralization in Indonesia: 
a regional development perspective’, Territory, Politics, Governance, 8(5), pp. 690–708. 
Available at: https://doi.org/10.1080/21622671.2019.1601595. 
Thompson, J.A., Leyrat, C., Fielding, K.L. and Hayes, R.J. (2022) ‘Cluster randomised trials with a 
binary outcome and a small number of clusters: comparison of individual and cluster level 
analysis method’, BMC Medical Research Methodology, 22, p. 222. Available at: 
https://doi.org/10.1186/s12874-022-01699-2. 
United Nations Data (2026) UNData app. Available at: https://data.un.org/en/moreinfo.html (Accessed: 
10 August 2026). 
Ursu, C.-D., Benedek, J. and Temerdek-Ivan, K. (2025) ‘Accuracy Assessment of Four Land Cover 
Datasets at Urban, Rural and Metropolitan Area Level’, Remote Sensing, 17(5), p. 756. Available 
at: https://doi.org/10.3390/rs17050756. 
van der Ent, A., Baker, A.J.M., Reeves, R.D., Pollard, A.J. and Schat, H. (2013) ‘Hyperaccumulators of 
metal and metalloid trace elements: Facts and fiction’, Plant and Soil, 362(1), pp. 319–334. 
Available at: https://doi.org/10.1007/s11104-012-1287-3. 
Venables, A.J. (2016) ‘Using Natural Resources for Development: Why Has It Proven So Difficult?’, The 
Journal of Economic Perspectives, 30(1), pp. 161–184. Available at: 
https://doi.org/10.1257/jep.30.1.161. 
Warburton, E. (2024) ‘Nationalist enclaves: Industrialising the critical mineral boom in Indonesia’, The 
Extractive Industries and Society, 20, p. 101564. Available at: 
https://doi.org/10.1016/j.exis.2024.101564. 
World Trade Organisation (2026) WTO | dispute settlement - DS592: Indonesia - Measures Relating to 
Raw Materials. Available at: https://www.wto.org/english/tratop_e/dispu_e/cases_e/ds592_e.htm 
(Accessed: 10 August 2026). 
Xu, N., Zhang, S. and Jiang, S. (2024) ‘Estimating GDP by Fusing Nighttime Light and Land Cover 
Data’, Canadian Journal of Remote Sensing, 50(1), p. 2377641. Available at: 
https://doi.org/10.1080/07038992.2024.2377641. 
Yildirim, F. and Kaya, A. (2008) ‘Selecting Map Projections in Minimizing Area Distortions in GIS 
Applications’, Sensors (Basel, Switzerland), 8(12), pp. 7809–7817. Available at: 
https://doi.org/10.3390/s8127809.
