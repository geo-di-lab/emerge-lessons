# What is GLOBE Observer?

In this lesson, we’ll introduce [GLOBE Observer](https://observer.globe.gov/), a NASA-supported citizen science app that empowers you contribute to environmental research.

View an [interactive dashboard of GLOBE data here](https://experience.arcgis.com/experience/15c3e38176ec44d1a2f250c218343b4b).

Read on to learn what GLOBE Observer is, why the data you collect are so valuable, and how community observations – especially using the [Land Cover](https://observer.globe.gov/do-globe-observer/land-cover) tool and the [Mosquito Habitat Mapper](https://observer.globe.gov/do-globe-observer/mosquito-habitats) – support both cutting-edge science and local action.

Your smartphone and curiosity can help ground-truth satellite data, strengthen public health, and build environmental resilience.

## A NASA Citizen Science Program for Everyone

Source for this section: [CitizenScience.gov](https://www.citizenscience.gov/catalog/64/#)

GLOBE Observer is part of the broader GLOBE Program, which stands for Global Learning and Observations to Benefit the Environment.

Launched in 1995 and sponsored by NASA (with partners like NOAA and NSF), GLOBE began as a worldwide network connecting students, teachers, and scientists in hands-on environmental science.

Over the decades, participants in 119 countries have contributed more than 145 million measurements to the GLOBE data – a vast citizen-generated dataset covering atmosphere, water, soil, and other environmental observations.

Originally, most GLOBE data came from schools and research stations. In 2016, GLOBE expanded to individual community members of all ages through the GLOBE Observer mobile app. In other words, anyone can now be a GLOBE observer.

The GLOBE Observer app (free on Android and iOS) provides an easy entry point: you create a login, choose a protocol (observation type), and follow step-by-step instructions on your phones.

No prior experience is needed – the app includes tutorials and guidance. By taking observations with your smartphone, you join a global community of citizen scientists and contribute real data to the GLOBE database.

In fact, observations you collect and submit with this app are designed to help scientists better understand NASA’s satellite data from space.

The data you gather – along with millions of other points – form an open geospatial dataset (data tied to specific locations on Earth) that scientists, students, and even local decision-makers can access and use.

> Key Idea: Citizen Science Data as “Ground Truth.” Data from GLOBE Observer often serve as ground truth for satellite observation “Ground truthing” means checking what satellites see from space against real conditions on the ground. By comparing citizen observations to images or measurements from satellites, scientists can verify and improve the accuracy of satellite data. Your contributions help make remote sensing (what we observe from satellites) more reliable by adding the on-the-ground perspective.

## Why GLOBE Observer Data Are So Valuable
Collecting environmental data at ground level is crucial because satellites can’t see everything. Satellites provide frequent, planet-wide observations, but they have limits on resolution and scope. For example, many global land cover maps have a resolution of hundreds of meters per pixel – a small city park or pond might be too tiny to appear.

Similarly, a satellite can infer where conditions might be good for mosquitoes (warm temperatures, standing water, green vegetation), but it “doesn’t see mosquitoes” or larvae themselves from orbit. That’s where you come in.

By making local observations with GLOBE Observer, you supply fine-detail information that complements what satellites show. In other words, you help fill in the gaps and details that automated sensors miss.

Ground observations from the public have several advantages. They can be made more frequently and at higher detail than satellite data alone.

You can take photos or measurements any time, even daily, whereas a satellite might pass over your area once every few days. And you can observe features that are hard for satellites to interpret.

For instance, certain land cover types – a community garden, a small stream under tree cover, or a cluster of mixed urban vegetation – might confuse an automated algorithm, but an observer on the ground can recognize and report them.

GLOBE data is also “bottom-up”: it reflects real conditions as people see them, which can sometimes challenge or refine scientists’ assumptions. Because each GLOBE observation is tagged with a location, date, and time (making it geospatial data), it can be mapped and directly compared to satellite imagery or fed into models.

In short, GLOBE Observer creates a powerful bridge between eyes in the sky and eyes on the ground.

The GLOBE Observer dataset’s value isn’t just theoretical. NASA and other researchers actively use it to improve environmental monitoring.

Some GLOBE measurements are used to verify NASA satellite products – for example, citizen observers’ reports of cloud cover and soil moisture have been compared to satellite sensor readings to check their accuracy.

In the case of land cover, scientists use GLOBE’s on-the-ground photos to refine global land cover maps, making them more detailed and accurate at local scales.

In the case of mosquito data, scientists combine your reports of mosquito larvae with weather and climate data to better predict where disease-carrying mosquitoes may surge. All of this helps ensure that scientific models and maps are grounded in reality.

Finally, GLOBE Observer data is open and accessible. Anyone – from a NASA researcher to a local school teacher – can explore and download data through GLOBE’s website. Students around the world have used GLOBE data for their own research projects, investigating everything from bacteria in the Mississippi River to microplastics in the Adriatic Sea.

By contributing, you’re not only advancing science globally; you’re also creating a resource that communities and learners can use to understand and improve their local environment.

## How GLOBE and NASA Satellites Work Together

NASA satellites and GLOBE observers measure the same planet in two different ways. Satellites see large areas often, but only from far away. Observers see a small spot in great detail, but only where and when someone goes outside. Each one helps the other.

**How ground observations help satellites**

- **Validation (checking the answer).** Scientists use satellite measurements to make products like land surface temperature, soil moisture, or land cover maps. To know if a product is right, they compare it with measurements taken on the ground at the same place and time. GLOBE observations are one source of these ground measurements.
- **Training data (teaching by example).** Computer programs that turn satellite images into land cover maps learn from examples. A GLOBE land cover photo labeled “forest” or “water” is the kind of example these programs need.
- **Satellite matches.** When you report clouds in the GLOBE Observer app, NASA can send you a “satellite match”: what a satellite saw over your location at about the same time. This lets you compare your view from the ground with the view from space.
- **A long history.** GLOBE has supported NASA missions for many years. For example, GLOBE created a soil moisture protocol so that students could collect measurements to compare with NASA’s SMAP (Soil Moisture Active Passive) satellite.

**How satellites help mosquito science**

Satellites can’t see mosquito larvae, but they can measure the conditions that larvae need. Throughout this book, we’ll combine GLOBE Mosquito Habitat Mapper observations with NASA Earth observation data such as:

| What larvae need | What the satellite measures | NASA data source |
|---|---|---|
| Warm water | Land surface temperature | MODIS (Terra and Aqua satellites) |
| Standing water from recent rain | Rainfall | GPM IMERG (Global Precipitation Measurement) |
| Wet ground where puddles last | Soil moisture | SMAP |
| Humid air, so adult mosquitoes live longer | Water vapor in the air | Daymet |
| Plants for shade and food | Vegetation greenness (NDVI) | Landsat, HLS, and MODIS |

When we put a GLOBE observation (larvae found or not found, at a certain place and date) next to the satellite measurements from the days before it, we can ask: *what conditions do places with larvae have in common?* This is the main idea behind the mosquito habitat models in this book.

## The Land Cover Tool: Mapping Our Environment
One of the main tools in the GLOBE Observer app is the Land Cover tool. Land cover simply describes what covers the ground in a given area – for example, is it forest, grass, water, pavement, buildings, or bare soil?

Monitoring land cover is important because it affects so many aspects of life. Changes in land cover can influence local climate and rainfall, alter how water flows (impacting flood risk), affect biodiversity, and even contribute to or mitigate climate change.

For instance, replacing a wetland with paved surfaces can increase flooding, and losing a forest means less carbon absorbed from the atmosphere (which worsens greenhouse warming). These are a couple of reasons scientists and planners study land cover.

Satellites do a good job of observing land cover patterns globally, but they can’t always see the fine details or recent changes. A satellite image might show a large green area and classify it as “forest,” but on the ground that area might include a mix of tree groves, lawns, and constructions – details that matter if you’re, say, a city official planning for urban heat or a conservationist tracking habitat.

GLOBE Observer’s Land Cover tool enables citizens to provide those details. Using the app, you take photos of the landscape in all directions (north, south, east, west, plus up toward the sky and down toward the ground) to capture a 360° view.

The app then asks you to classify what you see – how much of the area is covered by trees? by grass or shrubs? by buildings or roads? by water? You don’t need to be an expert; the app provides categories and examples to guide you, and even a basic description is useful.

Why take six photos instead of one? Having multiple angles helps create a more complete picture of the site. Your photos and classifications get uploaded with GPS coordinates and form a geo-tagged record of that location’s land cover. These observations are extremely useful for “ground truthing” land cover seen from above.

In fact, GLOBE Observer Land Cover was designed with a motto of “Adopt-a-Pixel” – you are essentially adopting the satellite’s pixel for your area, telling scientists what’s really there on the ground.

Scientists can use your observations to improve global land cover maps, filling in local gaps and correcting misclassifications.

High-resolution, community-verified maps help at all scales: globally, they improve climate and Earth system models, and locally, they provide better data for decisions like where to create green space or how to manage development.

Additionally, you can use the land cover data. The GLOBE website allows you to visualize your uploads and compare them to satellite land cover layers. This is a great learning tool – for example, you might discover that the satellite labeled your neighborhood as “urban” when in reality it has a lot of tree cover.

By submitting your observation, you flag that discrepancy for scientists. Over time, community land cover reports help make the satellite-derived maps more nuanced. And because land cover relates to community resilience (think of how vegetation can buffer heat and absorb floodwater, while concrete can’t), mapping these features is directly relevant to environmental resilience planning.

For example, local officials could use citizen-created land cover maps to identify which neighborhoods lack green space (and might be hotter or flood-prone) and track changes in those conditions year to year.

## The Mosquito Habitat Mapper: Tracking Breeding Sites
Another core tool – and especially relevant to public health – is the Mosquito Habitat Mapper (MHM). Mosquitoes are not just annoying pests; they are vectors of serious diseases like West Nile virus, dengue, Zika, and malaria.

In fact, mosquitoes are considered the world’s deadliest animals in terms of the diseases they spread (responsible for millions of deaths each year). Understanding where mosquitoes breed can help communities and scientists predict and prevent outbreaks.

The Mosquito Habitat Mapper turns citizen scientists into mosquito sleuths, helping find and eliminate breeding sites before they lead to more mosquitoes.

How does it work? The process is simple and empowering. Using the GLOBE Observer app, you search your surroundings for any standing water – it could be a puddle, a birdbath, a discarded tire full of rainwater, or even a bottle cap.

The app guides you to report key details: What type of water container or habitat is it? Is it natural (like a pond) or artificial (like a bucket)? Is there any visible mosquito larvae (the wriggling worm-like stage of mosquitoes) present? If you do see larvae, the app will prompt you, if you’re willing, to take a closer look: you can use a small eyedropper or spoon to collect a few larvae, place them in a clear container, and photograph them for identification. The Mosquito Habitat Mapper includes an identification guide to help estimate which genus of mosquito you might have (for example, Aedes mosquitoes, which often breed in containers, versus Culex, etc.). You can also count the larvae you found.

These steps are optional – even if you don’t identify the species, simply noting larvae presence or absence is extremely valuable. **Crucially, the app also asks (and encourages) you to eliminate the breeding site if possible – for example, by dumping out the water after you’ve made the observation.

This means that while you’re collecting data, you’re also performing an immediate public health service by reducing a potential mosquito habitat in your community.

Your mosquito habitat reports directly support both science and local action. When you submit an observation, it goes into the GLOBE database along with its location and time. Scientists combine these ground reports with satellite environmental data to get a fuller picture of mosquito dynamics.

As one NASA scientist put it, “Satellites don’t see mosquitoes” – but satellites can measure factors like temperature, rainfall, and vegetation that influence where mosquitoes could thrive.

By overlaying mosquito habitat observations on maps of rainfall or temperature, researchers can improve models that forecast a community’s risk of mosquito-borne diseases.

Your data essentially serve as checkpoints: they confirm where mosquitoes are breeding on the ground, which helps refine predictions of when and where outbreaks might occur. “By generating local, ground-based data with the help of citizen scientists, the app gives scientists supplementary data as they model mosquito population outbreaks,” explains Dr. Rusty Low, one of the scientists behind the Mosquito Habitat Mapper.

In other words, your on-the-ground reports make the science models more accurate for your area.

Just as important, these observations can inform local decisions. Through GLOBE (and projects like EMERGE), local health departments or vector control teams can access community-collected data on mosquito breeding.

For instance, if many users report mosquito larvae in a particular neighborhood, local officials can respond by focusing education or mosquito control efforts there. Communities can even organize “mosquito habitat cleanup” events using the app to both collect data and reduce risks.

In Florida and elsewhere, citizen mapping of mosquitoes has helped authorities identify Aedes mosquito invasion areas and take action to prevent diseases.

The idea of citizen science informing local public health is a key goal of EMERGE: using local mosquito mapping data to inform public health and resilience planning. Every habitat you report (and ideally remove) is one step toward a safer, healthier community.

*Using the GLOBE Observer Mosquito Habitat Mapper in the field. The app guides users to identify standing water sources and report any mosquito larvae observed. By contributing these observations, volunteers help pinpoint mosquito breeding sites and can even take action to eliminate them.*

## From Community Data to Community Action
Together, the Land Cover and Mosquito Habitat Mapper tools show the power of GLOBE Observer: ordinary people collecting scientifically valuable data. But the impact doesn’t stop at data collection. The real vision of projects like EMERGE is to turn these observations into actionable knowledge. By engaging with GLOBE Observer, you’re not only learning about your environment – you’re becoming part of an information network that spans from your neighborhood all the way to NASA.

On the scientific front, your contributions feed into research on environmental change and health. NASA scientists and others analyze GLOBE Observer data to improve climate models, track ecological changes, and develop early warning systems for disease. For example, GLOBE land cover photos have been used to train AI algorithms to automatically classify land use, combining human observations with machine learning. Mosquito habitat data have been studied to correlate with rainfall and temperature patterns, helping to validate satellite-based risk.

Because GLOBE data are public, university researchers and even student-scientists can download them to ask new questions. The end result is that community-collected data advances our understanding of Earth systems in ways that wouldn’t be possible otherwise – there are simply not enough professional scientists to observe every park, backyard, and puddle continuously, but with citizen scientists, it becomes feasible.

Equally important is the local impact. GLOBE Observer is designed to be a two-way street: it’s not just about you sending data up to “the cloud” and never seeing it again. The platform provides tools for you and your community to visualize and use the data. You can view maps of all GLOBE observations in your area, which might reveal patterns (e.g., where mosquito larvae were frequently found, or how land cover in your town has changed over time). This information can guide community action – maybe it motivates a neighborhood clean-up of trash that collects water, or informs a proposal to plant trees in a heavily paved district. Because the data are shared openly, community leaders, educators, and local agencies can incorporate them into their planning. In fact, EMERGE is helping to pilot this approach in Florida: libraries and local governments are working together to engage citizens in data collection and then use those data for resilience planning and public health.

Why is this community-driven approach so powerful? It creates a feedback loop. When people see their own observations being used in a meaningful way – like a map at a town hall meeting or a student science project influencing a real policy – it builds trust and encourages further participation. It also ensures that scientific inquiry is not isolated in a lab; it’s happening in the places we live, with the people who care about those places. EMERGE (Engaging Communities in Environmental Research and Geospatial Education) is built around this philosophy. As the project tagline puts it, we’re turning mosquito data, satellite imagery, and community knowledge into tools for public health and environmental resilience. GLOBE Observer is one of those key tools that makes this possible, by equipping citizens with an easy way to collect and share geospatial data.

## How to Get Involved and Learn More

Getting started with GLOBE Observer is easy. To join the effort, you can download the GLOBE Observer app (for Android or iPhone) and sign up for a free account. Within the app, you’ll find tutorials for each tool, including Land Cover and Mosquito Habitat Mapper, so you can practice before submitting real observations. The app also offers quick tips and safety guidance (for example, use insect repellent and gloves when checking mosquito habitats). When you’re ready, head outside and give it a try – even one observation is a valuable contribution.

If you’re interested in the science behind these tools or want to dive deeper, GLOBE Observer and the GLOBE Program provide a wealth of resources. The GLOBE Observer website has sections explaining the science of land cover and mosquito habitats, data visualization tools, and downloadable protocols that detail the measurement techniques. There are also educator guides and activities (for instance, a “Pace-a-Pixel” activity for land cover, or a mosquito trap activity for MHM) if you want to integrate these projects into a classroom or public event. You can explore real-world research that has used GLOBE data, or browse the student project database to see how youth have investigated questions using GLOBE observations. These examples might spark ideas for your own investigations – perhaps you’ll be the next to present a finding at a science fair or community meeting.

Finally, remember that when you use GLOBE Observer, you’re joining a global community. Keep an eye out for special GLOBE campaigns and challenges. NASA GLOBE Observer periodically runs events like the Land Cover Challenge or the Mosquito Habitat Photo Challenge, where volunteers around the world focus on collecting certain data over a period of time. By participating, you contribute to a concentrated dataset that scientists can analyze (and you often get a snazzy digital badge or a shout-out in return!). GLOBE also shares highlights in newsletters and social media – for example, they’ve featured top contributors or particularly interesting observations (like finding an invasive mosquito in a new location). Engaging with these opportunities can be fun and motivating, reinforcing that your data matter.

In summary, GLOBE Observer is a gateway to doing real science with a simple tool – your phone. It embodies the best of citizen science: accessible, impactful, and rooted in collaboration. By using tools like Land Cover and Mosquito Habitat Mapper, you’re helping NASA and other scientists monitor our changing planet, while also equipping your own community with knowledge to become safer and more resilient. It’s a perfect example of how local action (taking a photo, reporting a larva) can feed into global understanding, and how global data can come back around to empower local action. So if you’ve ever wondered whether one person’s observation can make a difference, GLOBE Observer resoundingly shows that it can – and when thousands of us work together, we are truly advancing science and our collective well-being. Happy observing!

Links to Get Started:

- [GLOBE Observer App](https://observer.globe.gov/do-globe-observer/getting-started/creating-an-account): Download the app from the [GLOBE Observer website](https://observer.globe.gov/about/get-the-app).
- [GLOBE Land Cover](https://observer.globe.gov/do-globe-observer/land-cover): Read about the land cover tool and see tutorials on the GLOBE Observer website.
- [GLOBE Mosquito Habitat Mapper](https://observer.globe.gov/do-globe-observer/mosquito-habitats): Learn more about using this tool and find safety tips in the GLOBE Observer toolkit You can also find a Mosquito Habitat Mapper guide and even a fun mosquito bingo activity in the resources.
- [GLOBE Program Data](https://www.globe.gov/globe-data/retrieve-data): View and download GLOBE data (including Land Cover and Mosquito observations) via GLOBE’s visualization system and data access tools. Try looking at your own observation on the map!
- [Student Research Examples](https://www.globe.gov/web/united-states-of-america/home/student-research-symposia): Explore student projects that used GLOBE data for inspiration. (Perhaps your project will join this list in the future!)

Links to NASA Earth Observation Data:

- [NASA Earthdata](https://www.earthdata.nasa.gov/): NASA’s home for Earth science data. Search for datasets, read short guides about each topic (like rainfall or vegetation), and download data with a free Earthdata login.
- [NASA Worldview](https://worldview.earthdata.nasa.gov/): Browse daily satellite images of the whole Earth in your web browser, with no coding needed. Try finding your town on a cloudy day and a clear day.
- [NASA ARSET](https://www.earthdata.nasa.gov/data/projects/arset): NASA’s Applied Remote Sensing Training program. ARSET offers free online trainings, for beginners and beyond, on using satellite data for topics like health, water, and disasters.
- [GLOBE Observer Satellite Matching](https://observer.globe.gov/do-globe-observer/clouds/science#satellitematching): Learn how GLOBE cloud observations are matched with NASA satellite images.

By exploring these resources, you can deepen your involvement and make the most of what GLOBE Observer has to offer. Happy exploring – we can’t wait to see what you contribute to this global endeavor.
