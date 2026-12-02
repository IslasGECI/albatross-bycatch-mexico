
# Introduction

<!-- I_hook — Point: Seabirds are among the most threatened birds, and several human pressures drive their decline. -->
Seabirds are one of the most threatened groups of birds globally.
Bycatch from fishing activities [@birdlife2018phoebastria; @naughton2007conservation; @safina1995world; @mendez2022population], introduced predators [@birdlife2018phoebastria; @naughton2007conservation; @mendez2022population], as well as direct feather and egg harvesting [@birdlife2018phoebastria; @naughton2007conservation] have reduced seabird numbers.
Industrial fishing has depleted fish stocks worldwide [@safina1995world].
Forage-fish depletion below about one-third of maximum prey biomass reduces seabird breeding success [@cury2011global; @votier2023overview].
Globally, an estimated 31% of seabird species are threatened and 47% are in decline [@dias2019threats].

<!-- I_pelagic_gap — Point: MPAs protect coastal species better than pelagic ones, which the reserves seldom reach. -->
To address these impacts, bycatch mitigation, invasive species control or eradication, legal and area protection, monitoring, biosecurity, and education are among the strategies implemented [@naughton2007conservation; @mendez2022population; @dias2019threats; @phillips2024incidental].
In particular, marine protected areas (MPAs) are considered an important tool for seabird conservation [@critchley2018marine].
However, protected areas for seabirds usually only include nesting colonies on land.
They extend from the coast towards a relatively small marine area around a colony [@critchley2018marine].
This is even more critical for pelagic species, such as albatrosses.
Given their wide-ranging movements and migratory habits, they receive even less protection through MPAs than coastal species do [@critchley2018marine; @lascelles2012hotspots].
Protecting habitats near colonies may not safeguard the seabirds most at risk, especially pelagic species whose offshore feeding grounds shift with ocean conditions [@critchley2018marine; @lascelles2012hotspots].

The Laysan albatross is a large seabird with a widespread oceanic distribution.
It remains on the open ocean most of its life, returning to land only to breed [@pitman2004population].
Albatrosses are renowned for long-distance trips that can span thousands of kilometers [@jouventin1990satellite].
During the breeding season, Laysan albatross nest on islands where males and females take turns taking care of their nests.
Some of their colonies are within protected areas where strict conservation measures are implemented (e.g. low ecotourism is allowed, invasive species removal, etc.).
Once they venture into the open ocean, it is likely that a large portion of their travels falls outside protected areas [@croxall2005global].
The Laysan albatross depends on the success of these trips to ensure the survival of the next generation.
Understanding where they are traveling to and identifying the critical grounds they use, such as feeding and resting areas, during these trips is warranted.
Moreover, exploring the overlap of seabirds and marine protected areas would inform conservation planning.
Such information would help design targeted strategies for this species and other seabirds with similar life cycles.

<!-- I_why_tracking — Point: Telemetry identifies the areas seabirds use, making protected-area coverage testable. -->
Identification of critical grounds, such as foraging areas, for seabirds is done by tracking them using satellite telemetry [@lascelles2016applying].
Examples of simpler satellite tracking on other seabirds first just to ID foraging areas.
Satellite telemetry has also helped us to understand ecological processes like competition and partitioning of foraging space.
For instance, telemetry has revealed how gannets (_Morus spp_.) use and divide the sea for foraging [@gremillet2004offshore; @wakefield2013space].
With the important areas identified, it is possible to compare them against the MPAs, providing a testable evaluation based on tracking data.
[[ R54 — "Identification of critical grounds" — Me gusta este párrafo, que sea el de telemetría y zonas críticas de forrajeo, pero empecemos por ejemplos más sencillos, que solo busquen esas zonas, el estudio de los "gannets" es más sofisticado, que sea la segunda parte mejor, va? ]]
[[ R55 — "Examples of simpler satellite tracking on other seabirds first just to ID foraging areas" — citas… ]]

<!-- I_mexican_case — Point: The three Mexican colonies sit in protected areas, and their adjacent waters are fished. -->
In Mexico, the Laysan albatross nests on the islands of Guadalupe, Clarion, and San Benedicto [@pitman2004population].
All three islands are within protected areas, and their surrounding waters are MPAs [@castillo2026breeding; @mendez2022population].
Guadalupe Island is part of the Guadalupe Island Biosphere Reserve, while Clarion and San Benedicto are part of the Revillagigedo National Park [@mendez2022population; @castillo2026breeding].
While no fisheries are allowed within the latter, the waters within the former MPA are subject to commercial fishing.
The fishing on Guadalupe Island is restricted to artisanal low impact fishing for abalone (_Haliotis_ spp.) using hookah diving and lobster (_Panulirus interruptus_) trapping.
To our knowledge, no negative interaction has been reported between Guadalupe Island artisanal fishing and seabirds, although such bycatch is often unreported [@pott2017information; @pereira2025seasonal].
[[ R56 — "In Mexico, the Laysan albatross nests on the islands of Guadalupe, Clarion, and San Benedicto" — Este párrafo va mejor aquí por que siguiendo la estructura del reloj de arena es algo ya mucho más específico, en este  párrafo ya hablamos de tu área de estudio, mientras que los dos párrafos anteriores siguen siendo sobre la especie y el marcaje acústico. ]]

While these protected areas in the Mexican Pacific offer relevant protection to breeding Laysan albatross, they were not delineated based on seabird tracking data [@mendez2022population].
Ideally, marine protected areas should incorporate information on the level of protection they offer to the overall cycle of species of interest.
This includes Laysan albatross [@critchley2018marine; @lascelles2016applying].
Therefore, we do not know whether the MPAs in the Mexican Pacific cover the areas important for Laysan albatross.
Without this information, we cannot determine whether the MPAs are spatially adequate.
We also cannot tell if additional conservation measures are needed for the species.

<!-- I_novelty — Point: This study pools three colonies over a longer series and applies track2KBA for the first time. -->
@hernandez2019sexual identified a 50% kernel composed of three areas based on a 5-year time series from the colony on Guadalupe Island.
The largest is located northwest of Cedros Island, close to the coast of the Baja California Peninsula.
The medium-sized one is found northwest of Guadalupe Island, and the smallest is located off the port of Ensenada.
@castillo2026breeding identified areas based on a 4-year time series from the colony on Clarion Island.
The primary foraging areas during the incubation period were located within the California Current System.
A high density of use occurred between San Francisco and Los Angeles.
During the brooding period, the main area was located to the southeast of the colony.
This study incorporates and extends the data from @hernandez2019sexual and @castillo2026breeding.
This study is the first to use {{n_tracking_span_years}} years of tracking data from three colonies to identify the areas important for Laysan albatross in Mexico.
Furthermore, it is the first to use *track2KBA* [@beal2021track2kba] to identify the Laysan albatross core areas.
*track2KBA* is a population-level method, developed from individual trajectories and extrapolated to the population scale.
It is designed for evaluation against quantitative criteria of regional or global significance, such as the Key Biodiversity Areas (KBA) standard [@butchart2026extent].
This standardized package allows comparisons with other regions or species that custom analyses do not allow.
[[ R57 — "This study incorporates and extends the data from Hernández Montoya et al. (2019) and Castillo-Guerrero et al. (2026)" — Creo que esto irá mejor en la discusión... ]]

<!-- I_question — Point: We ask where the foraging area lies and how much of it MPAs cover, expecting limited coverage. -->
We asked two questions: where is the Laysan albatross foraging area in the Mexican Pacific, and what proportion of it falls inside MPAs?
Given that the MPAs were not designed with these foraging areas in mind, we hypothesize that this proportion will be low.
To answer them, we delineate the foraging area from pooled GPS tracking and measure its overlap with the MPA layer.
