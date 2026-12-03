# NASA Eyes on Mosquito Habitats

In the earlier chapters, we mapped GLOBE mosquito observations and looked at satellite data one layer at a time. In this chapter, we put them together to build a **model**: a set of rules, learned from data, that estimates how likely a place is to have mosquito larvae.

By the end of the chapter, you will have:
1. Cleaned GLOBE Mosquito Habitat Mapper observations so they are ready for modeling
2. Matched each observation with NASA Earth observation data from the weeks before it
3. Explored which conditions are different at sites with and without larvae
4. Trained and tested a model in a fair and honest way
5. Used the model to make a map of mosquito habitat across Florida

## What Do Mosquito Larvae Need?

Mosquitoes lay their eggs in or near still water. The eggs hatch into larvae, which live in the water for about one to two weeks before they become adults. So a good mosquito habitat needs water that stays long enough, and conditions that help the larvae grow.

Satellites can't see mosquito larvae. But they can measure the conditions that larvae need. Here is how each condition connects to NASA data:

| Condition | Why it matters | What we measure | NASA data |
|---|---|---|---|
| Recent rain | Rain fills containers, puddles, and ditches | Total rainfall over the 7 and 30 days before a visit | GPM IMERG |
| Wet ground | Water drains away slowly from wet soil, so puddles last longer | Average soil moisture over the 7 days before | SMAP |
| Warmth | Larvae grow faster in warm water, and very hot, sunny places dry out quickly | Day and night land surface temperature over the 16 days before | MODIS (Terra satellite) |
| Humid air | Adult mosquitoes dry out and die sooner in dry air | Average dew point over the 7 days before (a higher dew point means more humid air) | MERRA-2 |
| Plants nearby | Leaves give shade, keep water cool, and drop food into the water | Vegetation (NDVI) and water (NDWI) within 100 m, over the 30 days before | HLS (Landsat and Sentinel-2) |
| Low ground | Water collects in places that are lower than their surroundings | Elevation, and elevation compared with the area within 1 km | NASADEM |
| People nearby | Many mosquitoes that bite people breed in containers around homes | Lights at night within 500 m, over the year before | VIIRS |

We also use one piece of information from the volunteer: **the type of water**. A bucket in a backyard and a pond in a park are very different habitats. In the GLOBE data, larvae are found much more often in containers than in ponds and lakes.

```{note}
MERRA-2 is a NASA *reanalysis*: a computer model that combines many satellite and weather station measurements into a complete map of the weather every hour. It is used here because it is updated every month, while Daymet (which we used in Chapter 4) is only updated once a year.
```

## Look Back in Time, Look Around the Point

Two ideas from [Chapter 4, Lesson 2](../ch4/lesson2.ipynb) are the foundation of this chapter:

- **Look back in time.** Larvae found today came from eggs laid one to two weeks ago, in water from rain that fell before that. So we always use data from the days and weeks *before* a GLOBE visit, never after.
- **Look around the point.** A phone's GPS can be off by tens of meters, and a satellite pixel can be larger than a backyard. So for some variables, we average over a small area around each observation.

Different variables also need different amounts of time and space. Rain from a single storm can fill a bucket, so we look at both the past week and the past month. Elevation doesn't change, so we only need it once.

## Why Train with Data from the Southeast US?

EMERGE focuses on Florida, and our final map is of Florida. So why not use only Florida observations to build the model?

Because a model can only learn from the examples it sees. Florida has fewer than 250 GLOBE site visits with a larvae count. That is not enough to learn reliable patterns: a few unusual observations could change the whole model.

So we will also use observations from nearby states with a similar warm, humid climate: the part of the United States **south of 36° N latitude and east of 100° W longitude**. This area includes Florida, Georgia, Alabama, Mississippi, Louisiana, South Carolina, and much of Texas, Oklahoma, Arkansas, Tennessee, and North Carolina. It gives us more than 1,200 site visits from almost 300 volunteers.

Then, to make sure the model really works in Florida, we will test it on Florida observations that it never saw during training.

## What Does "Accurate" Mean?

It's tempting to judge a model by one number, like "90% accurate." But a single number can be misleading:

- **It depends on what you compare it to.** If only 10% of sites had larvae, a "model" that always guesses "no larvae" would be 90% accurate, and completely useless. We will always compare our model with a simple **baseline**.
- **It depends on how you test it.** A model tested on observations very close (in place and time) to the ones it learned from will look better than it really is. Nearby observations are similar, so the test is too easy. We will test on places and years that the model has not seen.

Volunteer data also have limits. Volunteers look for mosquitoes near homes, schools, and parks, not everywhere. Some may miss larvae that are there. A model trained on these data learns about the places where people looked.

So our goal is not the highest possible score. Our goal is a score that we can **trust**, and a model that we can **explain**.

## Lessons in This Chapter

1. **NASA Eyes on Mosquito Habitats** (this lesson)
2. **Preparing GLOBE Data for Modeling:** choosing a region, removing errors and duplicates, and setting aside data for testing
3. **Building the Environmental Feature Table:** matching NASA data to every GLOBE observation in Google Earth Engine
4. **Exploring Relationships:** which conditions differ between sites with and without larvae?
5. **An Interpretable Habitat Model:** logistic regression and a random forest, tested fairly
6. **Mapping and Validating Predictions:** testing on Florida and on 2025 to 2026, and making a map of Florida

```{tip}
This chapter focuses on careful, explainable models. To learn more advanced machine learning methods for mosquito habitats, such as species distribution models and explainable AI, see the [EMERGE GeoAI textbook](https://geo-di-lab.github.io/emerge-geoai/).
```
