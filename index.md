---
title: Chronic Absenteeism in Middlesex County
---

# Chronic Absenteeism and Neighborhood Socioeconomic Conditions in Middlesex County, NJ

**Raiha Malik | Command-Line GIS | Rutgers University | Final Project**

## About the project

For my final project, I wanted to see how chronic absenteeism varies across public schools in Middlesex County. I was also interested in whether schools with higher absenteeism rates tend to be located in lower-income neighborhoods. I chose median household income as my Census variable to explore this question.

Chronic absenteeism generally refers to students missing 10% or more of the days they are enrolled in school. For this project, I used the chronic absenteeism rate for All Students for the 2024–25 school year. One important thing to keep in mind is that the income data describe the Census tract where each school is located, not necessarily where its students live.

## Data sources and preparation

| Dataset | Source and time period | Data preparation |
| --- | --- | --- |
| Chronic absenteeism | [NJ Department of Education School Performance Reports](https://www.nj.gov/education/spr/download/), 2024–25, released May 21, 2026 | I extracted the Chronic Absenteeism Trends worksheet from the Excel database and saved it as a CSV. I filtered the data to Middlesex County, 2024–25 and All Students, removed the percent signs from the rates and created a state school ID using the county, district and school codes. |
| School locations | [NCES EDGE Public School Locations, 2024–25](https://catalog.data.gov/dataset/public-school-locations-2024-25) | I downloaded the school point data from the NCES ArcGIS service as a GeoJSON file and filtered it to Middlesex County. The file contains school coordinates and federal school IDs. |
| School directory | [NCES Common Core of Data, 2024–25](https://nces.ed.gov/ccd/Data/zip/ccd_sch_029_2425_w_1a_073025.zip), July 2025 file | I used the CSV file from the ZIP archive to connect the state school IDs in the NJDOE data with the federal school IDs in the NCES location data. |
| Census tract boundaries | [U.S. Census Bureau 2024 TIGER/Line shapefiles](https://www2.census.gov/geo/tiger/TIGER2024/TRACT/tl_2024_34_tract.zip) | I downloaded the New Jersey tract shapefile, selected the 192 tracts in Middlesex County using county FIPS code 023 and saved them as GeoJSON. |
| Median household income | [U.S. Census Bureau, 2020–2024 ACS 5-year estimates, table B19013](https://data.census.gov/table/ACSDT5Y2024.B19013), released January 2026 | I retrieved the estimates and margins of error through the Census API, saved the JSON response as a CSV and joined the data to the Census tracts using the 11-digit GEOID. Income is reported in 2024 inflation-adjusted dollars. |

### Spatial processing and data quality

After filtering the NJDOE data, I had 184 schools with usable chronic absenteeism rates, including four charter schools. The NCES location data had 213 school points. Using the CCD directory, I was able to match all 184 schools by ID. I excluded the remaining 29 NCES school locations because they did not have a matching record in my selected NJDOE data. I also checked for duplicate school IDs and found none in the final matched dataset.

Before doing the spatial join, I converted the school points and Census tracts to the same coordinate reference system (New Jersey State Plane, EPSG:3424). I then used a spatial join to identify the Census tract in which each school was located. All 184 schools were successfully assigned to a tract. I used the resulting school points in the second static map and the interactive map. I also dissolved the Census tract boundaries to create a county outline. For the interactive map in Folium, I converted the data back to EPSG:4326.

Since the ACS income figures are estimates, I also wanted to check their reliability. I calculated the coefficient of variation (CV) by dividing the margin of error by 1.645 to get the standard error, dividing the standard error by the income estimate and multiplying by 100.

Of the 192 Census tracts:

- 186 had income estimates with a CV below 40%.
- One had a CV of 40% or higher.
- Four did not have an income estimate.
- One had an upper-coded income estimate of $250,000+ without a usable margin of error.

I did not use the negative special codes in the Census data as actual income estimates or margins of error. I used different map symbols to distinguish missing income estimates and the two tracts with reliability exceptions.

## Static map 1: Median household income by Census tract

![Median household income by Census tract in Middlesex County](median_household_income.png)

For this map, I divided median household income into five groups using quantiles. I wanted to show how income varies across the county rather than use fixed income categories. There are several higher-income tracts in the western and southern parts of Middlesex County, while some lower-income tracts are concentrated in the central and eastern parts. However, there is quite a bit of variation even within these areas.

The four tracts without income estimates are shown in gray. I used red diagonal hatching for the tract with a CV of 40% or higher and cross-hatching for the tract where the CV could not be calculated. I included the tract with an income of $250,000+ in the highest income group on the map, but excluded it from my numerical income comparison.

## Static map 2: Chronic absenteeism across public schools

![Chronic absenteeism rates among public schools in Middlesex County](chronic_absenteeism.png)

This map shows chronic absenteeism rates for the 184 schools included in the analysis. The rates range from 1.2% to 41.8%, with an average of about 12.7% across schools. This is the average of the individual school rates and should not be interpreted as the overall countywide student absenteeism rate. Of the 184 schools, 16 had a chronic absenteeism rate of 20% or higher.

Some of the higher rates can be seen in New Brunswick, Highland Park, Perth Amboy and the Woodbridge area. What I also found interesting was that schools located close to each other sometimes had very different absenteeism rates.

Two pairs of schools share the same coordinates. For the static map, I placed the higher absenteeism category on top so that it would be visible. Both school records can be viewed in the interactive map.

## Interactive map: Chronic absenteeism and median household income

I created the interactive map to bring both variables together and make it easier to explore individual schools and their surrounding neighborhoods.

You can hover over a school to see its name and chronic absenteeism rate. Clicking on a school provides additional information, including its district, school level, absenteeism rate, Census tract ID and median household income. The Census tract layer also provides information about income estimates and their reliability.

Both layers are visible when the map first opens, but you can turn either layer off and switch between the gray Esri basemap and OpenStreetMap. For schools that share coordinates, clicking on the marker will display both school records.

<iframe src="interactive_school_map.html" title="Interactive map of chronic absenteeism and median household income in Middlesex County" width="100%" height="740" style="border:1px solid #d1d5db; border-radius:4px;"></iframe>

[Open the interactive map separately](interactive_school_map.html)

## Findings and limitations

After looking at both maps, I wanted to see whether the relationship between income and chronic absenteeism could also be seen in the numbers. I used the 180 schools located in Census tracts with usable income estimates and CVs below 40%. The Pearson correlation between median household income and chronic absenteeism was approximately −0.29. This suggests a negative relationship between the two variables, although the relationship is relatively weak.

Schools located in the lowest tract-income group had an average chronic absenteeism rate of about 14.2%, compared to 10.0% for schools in the highest income group. However, schools in the middle income group had an average rate of 15.7%. The pattern was therefore not consistent across all five income groups.

There are a few limitations to this analysis. First, I used the income of the Census tract where a school is located. Students attending that school may live in other Census tracts, so this does not tell us the household income of the students themselves. Also, some schools are located in the same Census tract and therefore have the same income estimate. I did not account for differences in school size, grade levels, student characteristics or other factors that may contribute to chronic absenteeism.

Overall, I found some evidence of a relationship between neighborhood income and school-level chronic absenteeism in Middlesex County. However, income alone does not explain the differences in absenteeism rates across schools. I think this would be an interesting relationship to explore further with more detailed data.

---

Maps created using Python, pandas, GeoPandas, Matplotlib and Folium. Interactive basemap tiles are provided by Esri and OpenStreetMap. All education data used in this project are publicly available school-level data. No individual student records were used.
