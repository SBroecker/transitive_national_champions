# Transitive NCAA Basketball National Champions

If your team beat a team that beat a team... that beat the national champion, they're national champions by the transitive property. This is code to find all of the transitive national champions of the 2025-26 NCAA basketball season.

## Gathering Data

Data is pulled from Basketball Reference with the notebook `extract_data.ipynb`. Already-extracted data is also in `ncaa_mens_games_2025_2026.json` and `ncaa_womens_games_2025_2026.json`.

## Processing Data

`build_graph.ipynb` uses the data extracted above to build all of the transitive chains of champions.