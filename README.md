# Are West Virginia's Spring Birds Arriving Earlier?
## A Data Analysis of Climate Change and Bird Migration Timing

## Table of Contents
* [Motivation](#motivation)
* [Questions](#questions)
* [Acquiring and Normalizing the Data](#acquiring-and-normalizing-the-data)
* [Problems and Challenges](#problems-and-challenges)
* [Technologies Used](#technologies-used)
* [Data Sources](#data-sources)

## Motivation
West Virginia is home to some of the most diverse bird populations in the eastern United States. Every spring, millions of migratory birds pass through or settle in the state's forests and valleys. As a West Virginian, I wanted to know whether the timing of that annual arrival is shifting — and whether rising spring temperatures might be the reason. Birds are ecosystem engineers: they control insects, disperse seeds, and pollinate plants. If they arrive too early or too late relative to their food sources, the consequences can ripple through entire forests and farms. This project uses 15 years of citizen science bird data alongside climate data to explore whether that mismatch is already happening in West Virginia.

## Questions
1) Have average spring high temperatures in West Virginia changed between 2010 and 2024?

2) Are migratory bird species arriving earlier in spring over that same period?

3) Is there a measurable correlation between warmer springs and earlier arrival dates, and how does it vary by species?

## Acquiring and Normalizing the Data
Bird observation data was downloaded from eBird, a citizen science platform run by the Cornell Lab of Ornithology where birders submit checklists of every species they see. I filtered the data to approved checklists where the observer reported all species present, which removes casual or incomplete sightings and makes record counts more comparable across years.

I narrowed the dataset to five fully migratory species that breed in West Virginia and reliably arrive in spring:

- Ruby-throated Hummingbird
- Chimney Swift
- Wood Thrush
- Red-eyed Vireo
- Eastern Phoebe

Two originally considered species — American Robin and Common Grackle — were excluded because they are year-round West Virginia residents, making their "arrival dates" unreliable. You can't arrive if you're already here!

Records were clipped to spring months (March, April, May) and to the years 2010–2024. Years before 2010 were excluded because some species had fewer than 100 spring records per year, which is not enough to calculate a reliable arrival date estimate.

To estimate arrival day I used the 5th percentile of sighting dates each year instead of just earliest sighting that season. This makes the our arrival reference point less affected by outlier early sightings.

Temperature data came from WorldClim, a global climate dataset distributed as monthly raster files (.tif) at 5-arcminute resolution. For each bird observation I looked up the average maximum temperature at that sighting's latitude and longitude for the corresponding month.

## Problems and Challenges
1) **File size:** The WorldClim dataset totaled roughly 600 MB of GeoTIFF files (180 images covering avg max temperature for each month from 2010 to 2024). Loading and processing this required careful memory management — reading only the relevant pixels rather than loading each full global file into memory.

2) **Processing speed:** An early version of the temperature lookup looped row by row through the bird observations, opening a new raster file for each one. With over 160,000 rows this unsurprisingly went nowhere fast. The fix was to group observations by year and month first, opening each raster file once per group rather than once per row.

3) **Species selection:** The original dataset included 7 species. After a realization, I remembered that the American Robin and Common Grackle are not true migrants in West Virginia and can overwinter in the state, making their spring arrival dates meaningless for this analysis. 

4) **Temperature trend:** The spring temperature chart showed a slight cooling trend over 2010–2024 rather than the warming trend initially expected. This is consistent with known year-to-year variability in Appalachian spring weather over short windows and does not contradict longer-term climate trends. It just means 15 years is a short window for detecting a clean signal in local temperature data.

## Technologies Used
1) **Python / Jupyter Notebook:** Data loading, filtering, and analyses were done in Jupyter notebooks using pandas, numpy, matplotlib, and rasterio for GeoTIFF.

2) **Power BI:** Used to build visualizations of arrival trends, temperature overlays, and correlation results.

3) **GitHub:** Used to host this project!

## Data Sources
1) eBird Basic Dataset: https://ebird.org/data/download

2) WorldClim Historical Monthly Weather Data (5-minute resolution): https://www.worldclim.org/data/monthlywth.html

3) MapWV.gov shape file for West Virginia
