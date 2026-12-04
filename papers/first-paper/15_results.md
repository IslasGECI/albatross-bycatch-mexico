
# Results

\FloatBarrier

<!-- R_tracks — Point: Tagged individuals loop counterclockwise from each colony, and only San Benedicto stays inside the EEZ. -->
The trajectories of Laysan albatross tagged at Guadalupe, Clarion, and San Benedicto follow a counterclockwise pattern, beginning and ending at the corresponding colony (Fig. \ref{fig-tracks}).
[[ Schimel §17.1 — "The trajectories of Laysan albatross tagged at Guadalupe, Clarion, and San Benedicto follow a counterclockwise pattern" — the Results open on track geometry, while the Introduction asks where the foraging area lies and how much of it MPAs cover; tie the opening to that question ]]
For Guadalupe and Clarion Islands, the initial heading is toward the northeast, passing along the coast of Baja California.
On their return journey, the trajectories move away from the coast toward international waters.
Before returning to the island, some trajectories reach 165° W, up to the latitude of Vancouver Island.

Individuals from San Benedicto Island approach the coast of Baja California Sur and return to the island without leaving Mexico's EEZ (Fig. \ref{fig-tracks}).
Since the breeding colonies use different areas of the Mexican Pacific, we determined whether the analyzed sample adequately represents the population.

![
GPS tracks of Laysan albatross (_Phoebastria immutabilis_) from the Guadalupe (green; 2014–2026), Clarion (purple; 2018–2022), and San Benedicto (coral; 2020) colonies.
The blue line delimits Mexico's Exclusive Economic Zone, and green lines outline its protected areas\label{fig-tracks}.
](reports/figures/mexico_eez_bounding_box_zoom_out.png)

<!-- R_representativeness — Point: The analyzed sample adequately represents the population, and the threshold defines the foraging area. -->
The sample of {{n_analyzed_individuals}} individuals from the three colonies that likely use different areas of the Mexican Pacific has a representativeness of {{representativeness_percent}}%.
The threshold that defines the foraging area is {{foraging_component_threshold_percent}}% of the population (Fig. \ref{fig-representativeness}).
After this sample size, the inclusion rate curve flattens at the right, reaching a saturation point.
This analysis suggests that our tracking sample adequately represents the foraging trip distribution of the Laysan albatross population from the three colonies during breeding season.

![
Representativeness of the analyzed sample of Laysan albatross (_Phoebastria immutabilis_) GPS tracks from the Guadalupe, Clarion, and San Benedicto colonies (2014–2026).
Gray points show bootstrap estimates of the inclusion rate for each sample size, and the black line shows the fitted saturating curve.
The gray ribbon represents the spread of the bootstrap inclusion rates.
The {{representativeness_percent}}% value is the representativeness achieved with the analyzed sample (n = {{n_analyzed_individuals}} individuals).
The inclusion rate measures how much of the population's distribution the analyzed sample covers\label{fig-representativeness}.
](reports/figures/gps_albatross_50_percent_representative_assessment_ars_all.png)

<!-- R_heavy_use — Point: Heavy use concentrates between Guadalupe and the Baja California coast. -->
Our results show that, based on the 50% utilization distribution of tracked individuals, Laysan albatross have a spread foraging area along Mexico's Exclusive Economic Zone.
That utilization distribution also extends into the USA's EEZ.
However, the area between Guadalupe Island and the coast of Baja California is the most used by the Laysan albatross.
A second area of high use is northwest of Guadalupe Island, well within Mexico's EEZ (Fig. \ref{fig-heavy-use}).
The foraging area is the cells inside Mexico's EEZ used by at least 10% of the population (Fig. \ref{fig-foraging-component}).
[[ Schimel §17.1 — "used by at least 10% of the population" — the threshold appears as {{foraging_component_threshold_percent}}% above, so a fixed 10 here conflicts when the artifact changes; use the placeholder or confirm the value ]]

![
Number of tracked Laysan albatross (_Phoebastria immutabilis_) individuals (n = {{n_analyzed_individuals}}) whose 50% utilization distribution covers each grid cell (range {{n_individuals_per_cell_min}}–{{n_individuals_per_cell_max}})\label{fig-heavy-use}.
](reports/figures/ud_in_grid_map.png)

<!-- R_foraging_area — Point: The most overlapped cells become the delineated foraging area. -->

![
The core area (purple) is the union of the foraging area, shown as filled patches, and the breeding areas, outlined around the three colonies.
The foraging area comes from pooled tracking data of {{n_analyzed_individuals}} tagged Laysan albatross (_Phoebastria immutabilis_) breeding at Guadalupe, Clarion, and San Benedicto (2014–2026).
Green surfaces show Mexican marine protected areas, and the blue line delimits Mexico's Exclusive Economic Zone\label{fig-foraging-component}.
](reports/figures/gps_albatross_50_percent_potential_kba_ars_all_with_mpa.png)

<!-- R_measure — Point: The table reports each area, its protected part, and the protected fraction. -->

Table: Areas of the foraging, breeding, and core areas, their protected parts, and the percentage of each area that is protected\label{table-core-area}.

| Area | Inside MPAs (km$^2$) | Total (km$^2$) | Percentage |
|:--|--:|--:|--:|
| Foraging area | {{foraging_component_inside_mpa_km2}} | {{foraging_component_km2}} | {{foraging_component_inside_mpa_percentage}} |
| Breeding area | {{breeding_area_inside_mpa_km2}} | {{colony_radius_km2}} | {{breeding_area_inside_mpa_percentage}} |
| Core area | {{core_area_inside_mpa_km2}} | {{core_area_km2}} | {{overlap_index_percentage}} |

<!-- R_measure — Point: A minority of the core area falls inside Mexican MPAs. -->
The foraging area spans {{foraging_component_km2}} km$^2$, and the breeding area spans {{colony_radius_km2}} km$^2$.
In total, the core area spans {{core_area_km2}} km$^2$, of which {{core_area_inside_mpa_km2}} km$^2$ is inside MPAs.
The overlap index is $\frac{A_{i,j}}{A_i}$ = {{overlap_index_proportion}}; that is, {{overlap_index_percentage}}% of the core area is inside MPAs.
{{breeding_area_inside_mpa_percentage}}% of the breeding area is inside MPAs, and {{foraging_component_inside_mpa_percentage}}% of the foraging area is inside MPAs.

\FloatBarrier
