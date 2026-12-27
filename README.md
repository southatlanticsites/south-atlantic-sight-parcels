# South Atlantic Sight parcel data

Parcel outlines and details for the Wilmington, Triangle, Triad and Fayetteville counties used by
https://southatlanticsites.github.io/south-atlantic-sight/ . Built by `scripts/build_parcels.py`. Wake, Durham, Guilford, Forsyth,
New Hanover and Johnston come straight from the counties (`scripts/county_sources.py`) and are rebuilt every Sunday by
`.github/workflows/weekly.yml`. The rest come from NC OneMap's statewide parcel service, refreshed quarterly.
Parcel lines are not a survey. Public records only.

This repo's history is reset on every refresh so its size does not build up. Do not build on it.
