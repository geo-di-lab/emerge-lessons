# Our Eyes in the Sky & On the Ground
For more information, refer to [NASA's article about Remote Sensing](https://www.earthdata.nasa.gov/learn/earth-observation-data-basics/remote-sensing).

## Intro to NASA & Remote Sensing

Remote sensing is the acquisition of information from a distance. This is done from airplanes, satellites, or other spacecraft. Both imagery and measurements are collected from the surface of the Earth.

This information can be used across many different research topics, including meteorology, oceanography, terrestrial ecology, geology, geography, and more.

NASA, with an array of space-based platforms that record information about Earth, is very involved with remote sensing. The [Landsat](https://science.nasa.gov/mission/landsat/) satellite program, a partnership between NASA and the U.S. Geological Survey, has especially been a pillar of land change data since the 1970s. Since this data is open source, Landsat and other NASA imagery have been used all over the world for research, business, and education.

## What Do Satellites See and How Do They Work?

Remote sensing satellites observe and gather data from a distance, capturing electromagnetic radiation: ultraviolet, infrared, and visible wavelengths being reflected from Earth. Images will be taken simultaneously in multiple wavelengths using multispectral imaging. 

Multispectral imaging captures image data in specific wavelengths using either filters or instruments that are sensitive to particular wavelengths, drawing out latent information. Using different color filters, features like water, vegetation, soil, and more are distinctly emphasized for analysis. This distinction is possible because each feature reflects light differently.

![Electromagnetic spectrum](https://science.nasa.gov/wp-content/uploads/2023/04/intro_1-jpg.webp)

Image from [NASA Science](https://science.nasa.gov/ems/01_intro/)

## Typical Spectral Bands
Wavelengths are approximate and in parenthesis:
- Blue (450-515nm) is used for atmosphere and deep water imaging, it can reach depths of up to 150 feet in clear water.
- Green (515/520-590/600nm) is used for imaging vegetation and deep water structures, reaching up to 90 feet in clear water.
- Red (600/630-680/690nm) is used for imaging man-made objects, soil, vegetation, and water up to 30 feet.
- Near infrared or NIR (750-900nm) is used for imaging vegetation.
- Mid-infrared or MIR (1550-1750nm) is used for imaging vegetation, soil moisture content, and some forest fires.
- Far-infrared or FIR (2080-2350nm) is used for soil, moisture, geological features, silicates, clays, and fires.
- Thermal infrared (10,400-12,500nm) uses emitted radiation rather than reflected, it is used for geological structures,fires, night studies, and thermal differences in water currents.

## Spectral Band Usage

- False colors are a group of color rendering methods in order to distinguish parts of the electromagnetic spectrum, both visible and invisible. A false-color image shows a scene in colors different from its original version.

- True-color only uses red, green, and blue channels. These are easy to understand for beginner analysts since they’re plain color photographs. This method is good for analyzing man-made objects.

- Green-red-infrared replaces the blue channel with near infrared, which is often used to detect vegetation.

- Blue-NIR-MIR is when the blue channel uses visible blue, green uses NIR so that vegetation stays green, and MIR is shown as red. This makes it so water depth, vegetation coverage, fire presence, and soil moisture content can be viewed in one image.

## Resolution
Resolution of images plays a large role in how data from an instrument can be used. There are four types of resolution to consider in datasets.

**Radiometric resolution** is the amount of information in each pixel, the number of bits representing energy recorded. Each bit records an exponent of base 2, so the higher the radiometric resolution, the more values can be stored, allowing for better discrimination against energy differences (ex. subtle differences in ocean color).

![Space Archaeology: In the Realm of Resolution](https://eoimages.gsfc.nasa.gov/images/imagerecords/91000/91071/selselah_oli_2017024.png)

[NASA Earth Observatory images by Joshua Stevens](https://www.visibleearth.nasa.gov/images/91071/space-archaeology-in-the-realm-of-resolution/91074w)

**Spatial resolution** is defined by the size of each pixel within a digital image and the area on Earth’s surface represented by that pixel. One pixel represents a specific area on the ground, the finer the resolution (the lower the number), the more detail visible. In Landsat data for example, each pixel represents a 30-meter by 30-meter area of land.

![3 Landsat satellite images at 30m, 100m and 300m resolution](https://earthdata.nasa.gov/s3fs-public/styles/hds_large/public/2022-02/spatial_resolution.jpg)

Image from [NASA Earth Observatory](https://earthobservatory.nasa.gov/)

**Spectral resolution** is the ability of an instrument to discern finer wavelengths, having more and narrower bands. The narrower the range of a given band, the finer the spectral resolution. Many instruments are multispectral with 3 to 10 bands, while others are hyperspectral with hundreds. Below, the Airborne Visible/Infrared Imaging Spectrometer (AVIRIS) has 224 spectral channels, where distinctions are able to be made between rocks and minerals as well as vegetation types.
![A cube showing hyperspectral data depicting part of San Francisco](https://esto.nasa.gov/wp-content/uploads/2022/05/ImgSPEC_Image2.jpg)

Image from [NASA Jet Propulsion Laboratory](https://esto.nasa.gov/nasa-software-leverages-hyperspectral-data-to-better-understand-climate-change/)

**Temporal resolution** is the time that it takes for a satellite to complete an orbit and revisit an observation area depending on the orbit, the instrument’s individual characteristics, and the horizontal distance covering a satellite sensor. Polar orbiting platforms have temporal resolutions that vary from 1 to 16 days. A satellite with a temporal resolution of 16 days, for example, would be better for capturing bi-monthly changes rather than daily changes.

## NASA Data for Studying Mosquito Habitats

Mosquito larvae need standing water, warmth, and (often) nearby plants. No satellite can see a mosquito, but NASA missions measure each of these conditions. The table below lists NASA data that are useful for studying mosquito habitats. All of them are free, and all of them are available in Google Earth Engine, which we use in the coding lessons.

| Mission or product | What it measures | Pixel size | How often | Why it matters for mosquitoes | Earth Engine ID |
|---|---|---|---|---|---|
| [Landsat 8 and 9](https://landsat.gsfc.nasa.gov/) (NASA and USGS) | Visible and infrared light, and surface heat | 30 m | Every 8 days (both satellites together) | Vegetation, water, and land cover; the Landsat program has records back to 1972 | `LANDSAT/LC09/C02/T1_L2` |
| [HLS: Harmonized Landsat and Sentinel-2](https://www.earthdata.nasa.gov/data/projects/hls) | Landsat and Sentinel-2 images, adjusted by NASA so they can be used together | 30 m | About every 2 to 3 days | More cloud-free views of vegetation (NDVI) and water (NDWI) | `NASA/HLS/HLSL30/v002`, `NASA/HLS/HLSS30/v002` |
| [MODIS](https://www.earthdata.nasa.gov/data/instruments/modis) (Terra and Aqua satellites) | Land surface temperature | 1 km | Daily | Warm water helps larvae grow faster | `MODIS/061/MOD11A1` |
| MODIS vegetation index | Vegetation greenness (NDVI) | 250 m | Every 16 days | Plants give shade and food; a long, steady record since 2000 | `MODIS/061/MOD13Q1` |
| [GPM IMERG](https://gpm.nasa.gov/data/imerg) (NASA and JAXA) | Rainfall | About 10 km | Every 30 minutes | Rain fills containers and puddles where larvae live | `NASA/GPM_L3/IMERG_V07` |
| [SMAP](https://smap.jpl.nasa.gov/) | Soil moisture | 9 km | Every 3 hours | Wet soil means puddles last longer | `NASA/SMAP/SPL4SMGP/008` |
| [Daymet](https://daymet.ornl.gov/) (NASA ORNL DAAC) | Daily weather, including water vapor (humidity) | 1 km | Daily (North America) | Adult mosquitoes live longer in humid air | `NASA/ORNL/DAYMET_V4` |
| [VIIRS](https://www.earthdata.nasa.gov/data/instruments/viirs) (NASA and NOAA) | Lights at night | About 500 m | Monthly | Shows where people live; many mosquitoes that spread disease live near people | `NOAA/VIIRS/DNB/MONTHLY_V1/VCMSLCFG` |
| [NASADEM](https://www.earthdata.nasa.gov/data/catalog/lpcloud-nasadem-hgt-001) (from the SRTM mission) | Elevation (height of the land) | 30 m | Once (2000) | Water collects in low places | `NASA/NASADEM_HGT/001` |
| [SEDAC](https://www.earthdata.nasa.gov/centers/sedac-daac) population data | Number of people per square kilometer | About 1 km | Every 5 years | More people means more containers, and more people who could be bitten | `CIESIN/GPWv411/GPW_Population_Density` |

There are trade-offs between these datasets. For example, Landsat and HLS show small features like a single pond (30 m pixels) but can't see through clouds. GPM IMERG measures rain every 30 minutes, but each pixel covers about 10 km. When choosing data, think about the size of what you want to see and how quickly it changes.

This book also uses some data that do **not** come from NASA:

- **Sentinel-2** satellite images, from the European Space Agency's Copernicus program.
- **CHIRPS** rainfall, from the Climate Hazards Center at the University of California, Santa Barbara.
- **LCMS** land use and land cover maps, from the U.S. Forest Service.

It is good practice to always note which agency made the data you use.
