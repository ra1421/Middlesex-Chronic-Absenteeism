---
Title: Chronic Absenteeism in Middlesex County
---

# Chronic Absenteeism and Neighborhood Socioeconomic Conditions in Middlesex County, NJ

Raiha Malik | Command-Line GIS | Rutgers University | Final Project

## About the project

My final project focused on the variation of chronic absenteeism among public schools in Middlesex County. I was also interested in whether schools with higher absenteeism rates are generally in lower-income neighborhoods. I chose median household income as my Census variable to explore this question.

Students missing 10% or more of the days they are enrolled in school is generally referred to as chronic absenteeism. For this project, I used the chronic absenteeism rate for All Students for the 2024–25 school year. Crucially, the income data describes the Census tract where each school is located, not necessarily where its students live.

## Data sources and preparation

| Dataset | Source and time period | Data preparation |
| --- | --- | --- |
| Chronic absenteeism | [NJ Department of Education School Performance Reports](https://www.nj.gov/education/spr/download/), 2024–25, released May 21, 2026 | I extracted the Chronic Absenteeism Trends worksheet from the Excel database and saved it as a CSV. I filtered the data to Middlesex County, 2024–25 and All Students, removed the percent signs from the rates and created a state school ID using the county, district and school codes. |
| School locations | [NCES EDGE Public School Locations, 2024–25](https://catalog.data.gov/dataset/public-school-locations-2024-25) | I downloaded the school point data from the NCES ArcGIS service as a GeoJSON file and filtered it to Middlesex County. The file contains school coordinates and federal school IDs. |
| School directory | [NCES Common Core of Data, 2024–25](https://nces.ed.gov/ccd/Data/zip/ccd_sch_029_2425_w_1a_073025.zip), July 2025 file | I used the CSV file from the ZIP archive to connect the state school IDs in the NJDOE data with the federal school IDs in the NCES location data. |
| Census tract boundaries | [U.S. Census Bureau 2024 TIGER/Line shapefiles](https://www2.census.gov/geo/tiger/TIGER2024/TRACT/tl_2024_34_tract.zip) | I downloaded the New Jersey tract shapefile, selected the 192 tracts in Middlesex County using county FIPS code 023 and saved them as GeoJSON. |
| Median household income | [U.S. Census Bureau, 2020–2024 ACS 5-year estimates, table B19013](https://data.census.gov/table/ACSDT5Y2024.B19013), released January 2026 | I retrieved the estimates and margins of error through the Census API, saved the JSON response as a CSV and joined the data to the Census tracts using the 11-digit GEOID. Income is reported in 2024 inflation-adjusted dollars. |

### Spatial processing and data quality

My final sample of NJDOE data consisted of 184 schools with usable chronic absenteeism rates, four of which were charter schools. There were 213 school points in the NCES location data. Using the CCD directory, I matched all 184 schools by ID. I excluded the other 29 NCES school locations because they did not have a matching record in my selected NJDOE data. No duplicate school IDs were found in the final matched dataset.

I converted the school points and Census tracts to the same coordinate reference system (New Jersey State Plane, EPSG:3424) before doing the spatial join. Then, I spatially joined the schools to their respective Census tracts. Every school (184 total) was matched to a tract. The resulting school points were used in the second static map and the interactive map. To form a county boundary, I also dissolved the boundaries of the Census tract. I converted the data back to EPSG:4326 for the interactive map in Folium.

I also wanted to check the reliability of the ACS income figures, as they are estimates. To find the coefficient of variation (CV), I took the margin of error, divided it by 1.645 to get the standard error, divided that by the income estimate, and multiplied by 100.

Of the 192 Census tracts:

- 186 had income estimates with a CV below 40%.

- One had a CV of 40% or higher.

- Four did not have an income estimate.

- One had an upper-coded income estimate of $250,000+ without a usable margin of error.

The negative special codes in the Census data were excluded from my actual income estimates and margins of error. To distinguish the missing income estimates from the two tracts with reliability exceptions, I used different map symbols.

## Static map 1: Median household income by Census tract

![Median household income by Census tract in Middlesex County](median_household_income.png)

To make this map, I used quantiles to divide median household income into five groups. Rather than use fixed income categories, I wanted to show how income varies across the county. Middlesex County contains several higher-income tracts in the western and southern regions, while some lower-income tracts are concentrated in the central and eastern regions. Even within these areas, however, there is quite a bit of variation.

Gray represents the four tracts without income estimates. The tract with a CV of 40% or more was colored with red diagonal hatching, while the tract where the CV could not be calculated was cross-hatched. I excluded the tract with an income of $250,000+ from my numerical income comparison, but included it in the highest income group on the map.

## Static map 2: Chronic absenteeism across public schools

![Chronic absenteeism rates among public schools in Middlesex County](chronic_absenteeism.png)

This map shows chronic absenteeism rates for the 184 schools included in the analysis. The rates range from 1.2% to 41.8%, with an average of about 12.7% across schools. This is the average of the individual school rates and should not be interpreted as the overall countywide student absenteeism rate. Of the 184 schools, 16 had a chronic absenteeism rate of 20% or higher.

Some of the higher rates can be seen in New Brunswick, Highland Park, Perth Amboy and the Woodbridge area. What I also found interesting was that schools located close to each other sometimes had very different absenteeism rates.

Two pairs of schools share the same coordinates. For the static map, I placed the higher absenteeism category on top so that it would be visible. Both school records can be viewed in the interactive map.

## Interactive map: Chronic absenteeism and median household income

To make it easier to see how both factors interact, I created this interactive map that allows you to easily investigate schools and their surrounding neighborhoods.

Hovering over a school displays its name and chronic absenteeism rate. Clicking on a school displays additional details, such as its district, school level and absenteeism rate, along with its Census tract ID and median household income. Information on income estimates and their reliability is also available in the Census tract layer.

When the map first opens, both layers are visible, but either layer can be turned off, and you can switch between the gray Esri basemap and OpenStreetMap. Clicking on the marker of schools with shared coordinates will show the records of both schools.

<iframe src="interactive_school_map.html" title="Interactive map of chronic absenteeism and median household income in Middlesex County" width="100%" height="740" style="border:1px solid #d1d5db; border-radius:4px;"></iframe>

[Open the interactive map separately](interactive_school_map.html)

## Findings and limitations

After looking at both maps, I wanted to see if the relationship between income and chronic absenteeism was also reflected in the numbers. I took the 180 schools that are in Census tracts with usable income estimates and CVs under 40%. The Pearson correlation between chronic absenteeism and median household income was about −0.29. This suggests a relatively weak but negative relationship between the two variables.

While schools in the highest income group had a 10.0% average chronic absenteeism rate, schools in the lowest tract-income group averaged about 14.2%. Schools in the middle income group, however, had an average rate of 15.7%. The pattern, however, was not consistent across all five income groups.

This analysis has several limitations. First, I used the income of the Census tract where a school is located. This does not tell us the household income of the students themselves, because students attending that school may live in other Census tracts. Furthermore, some schools share a Census tract and thus have the same income estimate. I didn't take into consideration the variation in school size, grade level, student body characteristics or other aspects that might be related to chronic absenteeism.

Overall, some evidence of a relationship between neighborhood income and school-level chronic absenteeism in Middlesex County was found. Nevertheless, the variation in school absenteeism rates cannot be solely attributed to income. I think more detailed data would help us study this relationship in greater depth.

---

Maps created using Python, pandas, GeoPandas, Matplotlib and Folium. Interactive basemap tiles are provided by Esri and OpenStreetMap. All education data used in this project are publicly available school-level data. No individual student records were used.
