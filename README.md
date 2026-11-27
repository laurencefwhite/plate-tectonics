# Plate Tectonics

Live: https://laurencefwhite.github.io/plate-tectonics/

This repository holds the published site only.

## Data and credits

- Plate model, 1,000 million years ago to today: Merdith, A. S., et al. (2021), "Extending full-plate tectonic models into deep time: Linking the
  Neoproterozoic and the Phanerozoic", *Earth-Science Reviews* 214, 103477. Data CC BY 4.0,
  https://doi.org/10.5281/zenodo.10346399. The model's reference frame is palaeomagnetic, so latitudes are
  constrained but longitudes are not.
- Plate model, 1,800 to 1,000 million years ago: Cao, X., Collins, A. S., Pisarevsky, S., Flament, N., Li, S.,
  Hasterok, D. and Müller, R. D. (2024), "Earth's tectonic and plate boundary evolution over 1.8 billion years",
  *Geoscience Frontiers* 15(6), 101922. Data CC BY 4.0, https://doi.org/10.5281/zenodo.13628813 (version 2.4). The
  two models are not identical where they meet: Cao and others revise the older model's last billion years, so the
  continents shift by about 10 degrees on average (up to about 25) across 1,000 million years ago, where this
  globe joins them. Before 1,000 million years ago far less of the record survives: longitudes are not constrained,
  latitudes rest on few measurements and the whole is one reconstruction among several.
- Ocean floor age: Müller, R. D., et al. (2022), "A tectonic-rules-based mantle reference frame since 1 billion years ago –
  implications for supercontinent cycles and plate–mantle system evolution", *Solid Earth* 13, 1127. The age grids
  made for the Merdith et al. (2021) model in its palaeomagnetic frame (v1.2.1), CC BY 4.0,
  https://doi.org/10.5281/zenodo.10910449, reduced here to 720 x 360 images every 5 million years.
- Seas and shores: Kocsis, A. T. and Scotese, C. R. (2021), "Mapping paleocoastlines and continental flooding during the
  Phanerozoic", *Earth-Science Reviews* 213, 103463. Data CC BY 4.0, https://doi.org/10.5281/zenodo.7994000 (version 7.3): the
  coastline files (adjusted to the maximum transgression of each stage) for land and the continental margin files (the
  -1,400 m depth line) for the shelf, 81 maps from 535 to 0 million years ago. They are in PALEOMAP's own reconstruction, so
  each map is cut by PALEOMAP's plates, carried back to today's places with PALEOMAP's rotations and cut again by this
  model's plates; the page turns the pieces with those plates. They therefore do not match the original maps exactly. The
  layer stops at 540 million years ago. Simplified to about 0.2 degrees.
- Events: dates from the ICS chart and the Wikipedia article linked on each.
- Time scale: International Commission on Stratigraphy chart, via the Macrostrat API (CC BY 4.0).
- Reconstructions made with pyGPlates and GPlately (EarthByte).
- d3 (ISC) and topojson-client (BSD).

## Copyright

Code, page and design © 2026 Laurence F. White. All rights reserved. The data and artwork credited above keep their own licences.
