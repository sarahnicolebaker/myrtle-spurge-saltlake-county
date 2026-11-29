# myrtle-spurge-saltlake-county
This repository hosts a small GIS analysis of where myrtle spurge (Euphorbia myrsinites) has been observed in Salt Lake County. 

### Background
Utah classifies myrtle spurge as a Class 4 (prohibited) noxious weed.[^udaf] It is crowding out native plants along the Wasatch Front[^black] that wildlife and pollinators rely on for food, pollen, nectar, and shelter.[^slco] In City Creek Canyon, myrtle spurge displaces vegetation important to big game.[^wri7353] Its sap can also cause a mild-to-severe rash, with extreme cases resulting in skin ulcers and necrosis.[^weber]

Salt Lake City Public Utilities lists myrtle spurge as a priority weed in City Creek Canyon and has planned herbicide treatments, including by drone on steep cliffs.[^wri7353] Volunteers have also pulled it by hand near major water sources, like City Creek and Big Cottonwood Creek.[^soc]

After several years of joining Salt Lake City Public Utilities to “Purge the Spurge,” I wanted to know how removal could be optimized to use volunteer and contractor resources as efficiently as possible.
 
<img width="320" height="240" alt="Volunteers (including me) removing myrtle spurge in Big Cottonwood Canyon" src="https://github.com/user-attachments/assets/c4285a34-9ff6-421e-9238-f07ffe3ea920" />

 
### Question:
At which elevation, slope, and aspect has myrtle spurge been observed in Salt Lake County?

### Data: 
 
  | Dataset | Source | Notes |
  | :---  | :---  | :---  |
  | Myrtle spurge observations |iNaturalist export, October 30, 2026 | 817 research-grade, wild observations in Salt Lake County (2000–2026) |
  | Elevation (10 m DEM)	| Utah Geospatial Resource Center (derived from USGS 3DEP) |	Two tiles, mosaicked |
  | County boundary | US Census Bureau cartographic boundary file (cb_2025_us_cousub_500k) | 	County subdivisions for Salt Lake County | 

### Methods

This is a descriptive analysis combining ArcGIS Pro (data preparation, terrain, mapping) and Python (cleaning, summaries, charts). 

1.	Clean observations: Kept records with positional accuracy of 100 m or less (595 of 817), then removed those outside the county boundary (593 remained).
2. Derive terrain: Trimmed the elevation data to the county boundary, calculated slope and aspect, and extracted elevation, slope, and aspect at each observation.
3.	Compare with the county: Extracted the same values at 5,000 random background points (1,000 in each of five county subdivisions, at least 100 m apart). Removed 148 points: 143 on flat ground, which has no aspect (direction a slope faces), and 5 with missing values. This left 4,852 points. Aspect was grouped into north, east, south, and west.
4.	Map matching terrain: Highlighted areas that meet all three conditions common among observations: 1,400–1,900 m elevation, 2–30° slope, and a south- or west-facing aspect (135–315°).
5.	Identify priority areas: Kept matching terrain within 500 m of an observation from 2023 onward.


 ### Results

  | Feature | Observations (n=593) | Background (n=4852) |
  | :---  | :---  | :---  |
  | Elevation, median (10th–90th percentile)| 1,529 m (1,370–1,765)	 | 	1,798 m (1,288–2,706) |
  | Slope, median (10th–90th percentile)| 	16.9° (3.2–33.0) |		14.9° (0.4–35.9) |
  | South or west facing | 77.7% | 45.1% | 
  | North facing | 9.8% | 27.8% | 


<img width="1489" height="396" alt="Distribution of myrtle spurge observations" src="https://github.com/user-attachments/assets/7824cfcb-dacf-432d-b740-24450aa25534" />


The first map shows matching terrain (meeting the elevation, slope, and aspect ranges above) across the county.
<img width="3300" height="2550" alt="Layout3" src="https://github.com/user-attachments/assets/2528f711-5ece-46c0-bd6a-05718e4ccde0" />


The second map shows priority areas (matching terrain within 500 m of an observation from 2023 onward), focusing on foothill and canyon areas of the Wasatch Range with many observations.
<img width="3300" height="2550" alt="Bonneville Shoreline Myrtle Spurge" src="https://github.com/user-attachments/assets/98d6c378-4c60-417e-8ee2-6525f715df41" />

### Limitations
- Sampling bias: iNaturalist data only captures where people recorded the plant, not where it is absent. Observations likely favor accessible areas, over half were made in April or May, and some patches may be recorded more than once.
- Descriptive only: No statistical tests or model validation were performed. The results of this analysis only highlight terrain resembling where the plant has been observed, not a prediction that it is present. 
- Location accuracy: The 100 m cutoff was a judgment call and its effect was not tested at different accuracy values.
- Limited factors: Only elevation, slope, and aspect were considered, tree cover, proximity to watershed, disturbance, or proximity to hiking trails.
- Priority areas: The 2023 start date and 500 m buffer were judgment calls. Treatment history and volunteer or contractor effort were not included, so the map suggests where to look first but does not measure removal efficiency.





### References
[^black]: Black, Riley. “The Curious Case of Myrtle Spurge.” Natural History Museum of Utah. https://nhmu.utah.edu/articles/curious-case-myrtle-spurge (accessed November 1, 2026).
[^slco]: Salt Lake County Parks & Recreation. “Myrtle Spurge Treatment.” Salt Lake County. https://www.saltlakecounty.gov/parks-recreation/open-space/weeds/myrtle/ (accessed November 1, 2026).
[^soc]: Save Our Canyons. “2026 Wasatch Stewardship Program – Myrtle Spurge Weed Pull with Salt Lake Public Utilities & Volunteers.” Save Our Canyons. https://saveourcanyons.org/2026-wasatch-stewardship-program-myrtle-spurge-weed-pull-with-salt-lake-public-utilities-volunteers/ (accessed November 29, 2026).
[^summit]: Summit Cooperative Weed Management Area. “Myrtle Spurge.” Summit CWMA.  https://summitcwma.org/weeds/myrtle-spurge  (accessed November 29, 2026).
[^udaf]: Utah Department of Agriculture and Food. “State of Utah Noxious Weed List.” UDAF. https://ag.utah.gov/plant-industry/noxious-weed/state-of-utah-noxious-weed-list/ (accessed November 29, 2026).
[^wri6560]: Utah’s Watershed Restoration Initiative. “Big Cottonwood Restoration Surveys FY24.” Project 6560. Utah Department of Natural Resources. https://wri.utah.gov/wri/project/completion.html?id=6560 (accessed November 1, 2026).
[^wri7353]: Utah’s Watershed Restoration Initiative. “City Creek Watershed Restoration Project FY26-27 (2 Year Proposal).” Project 7353. Utah Department of Natural Resources. https://wri.utah.gov/wri/reports/ProjectSummaryReport.html?id=7353 (accessed November 1, 2026).
[^weber]: Weber, Benedikt, Christoph Sinz, Wolfgang M. Bauer, Stefanie Kancz, Harald Kittler, Tamar Kinaciyan, and Alessandra Handisurya. “*Euphorbia myrsinites* Sap-Induced Phytodermatitis: A Prototype of Irritant Contact Dermatitis?” *Dermatitis* 30, no. 2 (March–April 2019): 155–61. https://pmc.ncbi.nlm.nih.gov/articles/PMC6420095/ (accessed November 25, 2026).



