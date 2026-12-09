# Orthodontic access across the UK by nation and county

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25003113.svg)](https://doi.org/10.5281/zenodo.25003113)

How far people in each part of the UK live from an orthodontic practice, summarised by nation and by county or unitary area.
Published by Virtual Consultant Online. Source page, with per-area reports: https://virtualconsultant.online/data/orthodontic-access-uk

## What is in the file

`orthodontic-access-uk.csv` has one row per nation (England, Scotland, Wales, Northern Ireland) and one row per county or unitary area.
Every row is an aggregate. There are no individual people, patients, practices, addresses, postcodes or contact details in this dataset.

| Column | Meaning |
|---|---|
| `level` | `nation` or `county` |
| `area` | Name of the nation or county |
| `nation` | Nation the area belongs to |
| `places` | Number of named places (cities, towns, villages and hamlets) compared in the area |
| `places_with_practice_within_5_miles` | Places with at least one practice on our register within 5 miles |
| `pct_places_with_practice_within_5_miles` | The same as a percentage of `places` |
| `median_miles_to_nearest_practice` | Median straight-line distance in miles from a place to its nearest practice |
| `median_practices_within_5_miles` | Median number of practices within 5 miles of a place |
| `avg_pct_residents_aged_10_to_15` | Average share of residents aged 10 to 15 (Census based), where available |

Empty cells mean the figure is not available for that area.

## Important caveat

The figures count practices on **Virtual Consultant Online's own practice register**. They are not NHS commissioning data, are not a count of NHS contracts or capacity, and a place with no practice within 5 miles may still be served by a practice that is not on our register. Distances are straight-line, not travel time. Use the figures to compare areas, not as an official measure of NHS provision.

## Licence and how to credit

Free to use, share and adapt, including in reporting and research, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The only condition is credit with a link:

> Source: Virtual Consultant Online, orthodontic access across the UK (https://virtualconsultant.online/data/orthodontic-access-uk), CC BY 4.0.

Per-area reports with distance bands and the furthest and best-served places are on the source page, and a full JSON version is available there too.

## Where else to find it

- Source page and per-area reports: https://virtualconsultant.online/data/orthodontic-access-uk
- Hugging Face: https://huggingface.co/datasets/VirtualConsultantOnline/orthodontic-access-uk
- Atom feed of refreshes: https://virtualconsultant.online/data/orthodontic-access-uk.atom

Data last generated: 2 December 2026. This repository is updated when the source dataset is refreshed.

## How to cite

Archived on Zenodo with the DOI [10.5281/zenodo.25003113](https://doi.org/10.5281/zenodo.25003113), which always points to the latest version. Each release also has its own version DOI on Zenodo.

See `CITATION.cff` (GitHub's "Cite this repository" button uses it), or credit as above.

