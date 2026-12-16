# First paper

## Discussion

- [ ] Restore one point comment per Discussion paragraph — `17_discussion.md`.
  Test: Every paragraph in 17_discussion.md follows a point comment, and no marker remains.

## Supplementary

- [ ] Fill the permit table `XXX` — `19_supplementary.md`.
  Test: Every row of the permit table lists a permit number. Grep 19_supplementary.md for XXX and find none.
- [ ] Add the trip-summary table to the supplementary: mean, standard deviation, minimum, quartiles, median, and maximum of duration, total distance, and maximum distance — `data/processed/trips_summary_all.csv`, `19_supplementary.md`.
  Test: 19_supplementary.md lists mean, standard deviation, minimum, quartiles, median, and maximum for the three variables over every foraging trip.

# Second paper

- [ ] Create the binary hot-spot map script `src/plot_gfw_apparent_fishing_effort_hotspot_binary.R` (not started)
  Test: The file src/plot_gfw_apparent_fishing_effort_hotspot_binary.R exists. A paper cites the map it writes.
- [ ] Exclude fishing-gear records outside the Laysan albatross breeding season from the second-paper analysis — `src/create_vessel_joined.R`, `src/remove_gulf_of_california_from_longline_events.R`, `src/remove_gulf_of_california_from_gfw_fishing_effort.R`, `papers/second-paper/23_methods.md`.
  Test: The three filtering scripts restrict VMS and GFW records to the same breeding-season month window, and `papers/second-paper/23_methods.md` states that window.
- [ ] Run per-year temporal analysis only for years whose trip sample size is sufficient, and otherwise state that the second paper is spatial only — `data/processed/trips_summary_all.csv`, `papers/second-paper/23_methods.md`.
  Test: `papers/second-paper/23_methods.md` states the trip sample-size threshold and the years included in per-year analysis, or states that no per-year analysis runs; no per-year analysis includes a year below the threshold.

# Third paper

- [ ] Compare the Global Fishing Watch classification algorithm with the TDA-based classification proposed for the third paper — `papers/third-paper/`, `references.bib`.
  Test: `papers/third-paper/` contains a comparison of both classification algorithms and names where their classifications differ.
- [ ] Plot the frequency distribution of the distance a Laysan albatross can fly in 10 minutes from the GPS tracking data — `data/raw/gps-albatros-guadalupe.csv`, `data/raw/gps-albatros-clarion.csv`, `data/raw/gps-albatros-san-benedicto.csv`.
  Test: A script reads the three GPS CSVs and writes `reports/figures/flight_distance_10_min_histogram.png` with the distance classes and frequencies.

# Presentation

- [ ] Key the survey numbers to an artifact — `presentations/presentation.mustache.md`.
  Test: Grep `presentation.mustache.md` for `272 encuestas`, `5% redes`, `5% redes industriales`, `0% palangre` and find none.
- [ ] Key the activity numbers to an artifact — `presentations/presentation.mustache.md`.
  Test: Grep `presentation.mustache.md` for `6 dependencias` and `17 personas` and find none.

# Not visible in the papers

## Style guide

- [ ] Propose `check_*` to islas.dev/guia_de_estilo/STYLEGUIDE as the level-2 verb for a validator whose artifact is an exit code; until the guide lists it, `AGENTS.md` carries the deviation.
  Test: The STYLEGUIDE lists check_* among its level-2 verbs. Open islas.dev/guia_de_estilo/STYLEGUIDE and look under Level 2.

## Figures

- [ ] Retitle the two unused first-paper figures to the foraging area and update their DOCS lines — `reports/figures/gps_albatross_50_percent_potential_kba_ars_all_without_mpa.png`, `reports/figures/gps_albatross_50_percent_potential_kba_ars_guadalupe_with_mpa.png`, `src/plot_potential_kba_all.R`, `src/plot_kba_guadalupe_mpa_intersection.R`, `DOCS.md`.
  Test: Grep DOCS.md and the two figure paths for potential_kba and find none. Both headings name the foraging area.

## Exploratory analysis

- [ ] Plot the distribution of duration, total distance, and maximum distance from `data/processed/trips_summary_all.csv` as a box plot.
  Test: A script reads data/processed/trips_summary_all.csv and writes a box-plot PNG of the three variables.

## Bycatch package

- [ ] Make `bycatch::compute_potential_kba()` write `threshold_population_percent` as an attribute of `kba_polygons_all.gpkg`; then delete `src/create_foraging_component_threshold.R`, `data/processed/foraging_component_threshold.json`, and their Makefile rule, read the attribute in `src/create_first_paper_values.R`, and drop the threshold bullet from `AGENTS.md` — `Dockerfile`, `Makefile`, `AGENTS.md`.
  Test: `kba_polygons_all.gpkg` carries `threshold_population_percent`; `src/create_foraging_component_threshold.R` and `data/processed/foraging_component_threshold.json` no longer exist.

## Makefile

- [ ] Retire or archive the two dangling PNG targets: `reports/figures/kba_and_vms_union_hotspot_map.png` and `reports/figures/kba_and_gfw_apparent_fishing_effort_hotspot_map.png` are prerequisites of `reports/second_paper.pdf` but no `papers/**/*.md` file references them — `Makefile`.
  Test: Grep papers/ and DOCS.md for each dangling name. Either a paper cites it or the Makefile drops it.

## README

- [ ] Replace the `bycatch` reference in `README.md` with its Zenodo DOI once the package record exists.
  Test: The Package record in README.md links to doi.org. Grep that record for doi.org and find it.

## Zenodo release: Academic record (native GitHub integration)

Released `v0.4.0`: concept DOI `10.5281/zenodo.23485336`, version DOI `10.5281/zenodo.23485337`.

- [ ] Update `version` in `.zenodo.json` and `CITATION.cff` to `0.5.0` at the next tagged release.
  Test: Grep .zenodo.json and CITATION.cff for the version and find 0.5.0. The tag v0.5.0 exists.

## Zenodo release: Report record (out of scope for now)

- [ ] Publish `v0.4.0` of `10.5281/zenodo.18776466` with only the `make all` PDFs and PNGs; supply the consolidated report PDF from a private Docker image or a Google Drive link.
  Test: The Zenodo record 10.5281/zenodo.18776466 shows version 0.4.0. It holds only the PDFs and PNGs from make all.
- [ ] Update the report record metadata for conservation managers: report-only description, remove `code:codeRepository`, link it to the academic record, keep CC-BY-4.0, GECI as creator, and `islasgeci`.
  Test: The report record metadata shows no code:codeRepository. It links to the academic record and still reads CC-BY-4.0.
- [ ] Decide what to do about the 25 `references/*.pdf` files inside `bycatch_thesis.zip` in `v0.3.0` (request removal from Zenodo support or accept them).
  Test: bycatch_thesis.zip in the report record no longer holds the 25 reference PDFs. Or a note records that we accepted them.

