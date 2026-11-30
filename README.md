# Satellite Proximity Data

Downloadable research data on **satellite close approaches, encounters with
orbital debris, and inferred satellite maneuvers in low Earth orbit (LEO)**.
These are the derived summaries used by the Satellite Proximity website. You can
read them directly with standard JSON and gzip tools; no website, API key,
database, or specialized software is required.

## What is included?

| Dataset | Contents | Current dates |
| --- | --- | --- |
| Close approaches | Yearly, monthly, and weekly counts; satellite neighbor distributions; satellite and close-approach rankings; satellite encounters with debris and spent rocket bodies | January 1, 2020–November 1, 2026 |
| Inferred maneuvers | Satellite-level totals and coverage, yearly counts, and monthly counts for selecting custom date ranges | January 1, 2020–October 25, 2026 |

These dates describe the current files, not a promise of complete observations
for every satellite. Check the manifests and individual period summaries for the
latest coverage. The two datasets can be updated at different times.

The orbital source is USSPACECOM / Space-Track.org. Close approaches use positions
calculated with SGP4 every five minutes for LEO objects at altitudes of
160–2,000 km. **The close-approach data include all orbital-plane angles and
separations of 25 km or less.** Maneuver inference analyzes changes in public
orbital records separately from the close-approach calculations.

## Download

- For the full dataset, use GitHub's **Code → Download ZIP**, or clone this
  repository.
- For individual files, browse [`data/`](data/) and use GitHub's raw-file download.
- Files ending in `.json.gz` contain **gzip-compressed JSON**. Decompress them
  with `gzip`, or open them directly in Python as shown below.
- Manifests are ordinary, uncompressed JSON. Keep each manifest with its data.

The repository contains summaries and selected rankings, **not raw TLE/OMM
records, propagated positions, or the complete sequence of distance measurements**.

## File layout

```text
data/
├── conjunctions/
│   ├── manifest.json
│   ├── yearly.json.gz
│   ├── monthly/YYYY-MM.json.gz
│   ├── weekly/YYYY-Www.json.gz
│   └── rankings/
│       ├── satellites.json.gz
│       └── ... period-specific satellite, close-approach, and debris rankings
└── maneuvers/
    ├── manifest.json
    ├── summary.json.gz
    └── temporal/YYYY.json.gz
```

### Close-approach files

Start with [`data/conjunctions/manifest.json`](data/conjunctions/manifest.json).
It records the date range, filters, definitions, source fingerprints, and file
inventory. References inside the JSON use logical names ending in `.json`.
Resolve each reference through `manifest["files"][name]["gzip"]["path"]` to find
its compressed file. The inventory includes SHA-256 checksums for both the
compressed bytes and the decompressed JSON.

| File or field | Meaning |
| --- | --- |
| `yearly.json.gz` | An object containing a `periods` list, with one summary per calendar year |
| `monthly/YYYY-MM.json.gz` | One UTC calendar-month summary |
| `weekly/YYYY-Www.json.gz` | One ISO Monday–Sunday UTC week summary; a week can cross a month or year boundary |
| `rankings/satellites.json.gz` | Shared metadata mapping NORAD IDs to names, countries, catalog types, and launch information |
| `rankings.satellite_pages` | References to all exposed-object ranking pages for that period, with up to 1,000 rows per page |
| `rankings.pair_rankings` | References to the top 100 close approaches ranked by encounter starts, qualifying samples, or minimum sampled distance |
| `payload_payload` | Separate summaries and ranking references for encounters between two cataloged satellites |
| `debris_payload` | Summaries and ranking references for satellite encounters with debris or spent rocket bodies |

Tables use a compact `columns` / `rows` format. Each row is an array whose values
follow the order listed in `columns`. Join `sat_id`, `sat_a`, or `sat_b` to the
shared satellite metadata using the NORAD ID. Satellite names are not unique
identifiers.

### What the close-approach counts mean

- **`unique_pairs`:** Two specific objects that come within 25 km at least once
  during the selected period. Repeated approaches between the same objects count
  once. Object order does not matter.
- **`unique_exposed_objects`:** The number of different objects involved in at
  least one qualifying close approach.
- **`qualifying_samples`:** The number of qualifying object-combination/time
  observations. This is not the number of distinct close approaches or encounters.
- **`event_starts`:** Grouped encounters beginning during the period. We keep
  qualifying observations for the same two objects in one encounter when
  successive observations are no more than 24 hours apart. The objects can move
  farther apart between those observations; grouping does not establish continuous
  proximity.
- **Unique neighbors:** Different objects that come within 25 km of an object
  during the period. Repeated approaches to the same neighbor count once.

**Do not add weekly or monthly unique counts to calculate annual totals.** The
same objects can appear in several periods. Use the exported annual summary for
annual counts. An encounter can start in an earlier period while its observations
still contribute to exposure in a later period.

`object_type_pairs` separates encounters between two satellites, a satellite and
debris/rocket body, two debris/rocket-body objects, and objects of other or unknown
type. These four categories sum to `unique_pairs`.

`categories` contains five country/constellation categories: Starlink–Starlink,
Starlink–other US, Starlink–non-US (`starlink_other_foreign`), other same-country,
and other cross-country. Encounters involving unknown catalog countries remain
in the total and in `unknown_country_pairs`, outside those five categories.

`neighbor_distributions` provides two separately labeled satellite populations:
`observed_state` uses satellites present in the calculated positions;
`satcat_padded` uses catalog altitude and launch/reentry eligibility. Both include
zero-neighbor satellites when the required population data are available.
Distribution exports include population size, zero count, histogram, median,
quartiles, 90th percentile, and boxplot whiskers. An unavailable distribution is
not a measured zero.

Debris source families share a catalog launch identifier, such as `1994-074`.
These are launch groups, not necessarily compact debris fields or independently
verified fragmentation events. Catalog country identifies attribution, not
intent or current operational control.

### Inferred-maneuver files

Start with [`data/maneuvers/manifest.json`](data/maneuvers/manifest.json). It points
to `summary.json.gz` and gives the SHA-256 checksum of its decompressed contents.
The summary contains a `columns` / `rows` table, yearly data, and `temporal_files`
references with paths and decompressed-content checksums for the monthly files.

| Summary column | Meaning |
| --- | --- |
| `norad_id`, `name`, `country` | Satellite identifier and catalog labels |
| `coverage_years` | Time between the first and last retained orbital records, in years |
| `inferred_updates` | Total high-confidence flagged orbital-record updates |
| `annual_rate` | Total divided by coverage years; `null` for histories shorter than one year |
| `tle_count` | Number of retained orbital records |
| `first_epoch_utc`, `last_epoch_utc` | First and last record timestamps |

The embedded `yearly` table uses `year`, `norad_id`, `inferred_updates`, and
`history_overlap_days`. Each `temporal/YYYY.json.gz` file describes its calendar
months and uses `period`, `norad_id`, `inferred_updates`, and
`history_overlap_days`. Monthly files retain short histories and zero counts;
`includes_short_histories` identifies this behavior. A detection exactly at a
satellite's last-record/month boundary can have a positive count but a zero
record span in that month: keep it in raw totals, but do not divide by zero to
calculate a rate.

To calculate a rate for a selected range, divide its maneuver count by the
satellite's covered days within that range, divided by **365.25**. Use the
intersection of the selected dates with the satellite's first-to-last record
span. Do not average monthly rates. Monthly counts are disjoint time bins and
can be summed for a month-aligned range; satellite or neighbor unique counts in
the close-approach dataset cannot.

We infer maneuver-like changes using predictions from the preceding 15 orbital
records, robust thresholds, supporting orbital-element changes, persistence
checks, and filtering around long record gaps. **A flagged update is not an
independently confirmed physical maneuver.** Several flagged updates may describe
one maneuver, and orbit-determination errors or natural orbital evolution can
also affect the results. Record spans do not guarantee continuous tracking.

The website applies additional comparison rules, including 90% record-span
coverage for yearly/monthly boxplots. These display filters are not an exclusion
of short histories from the downloadable monthly data.

## Read the data in Python

Run this from the repository root. Only Python's standard library is needed.

```python
from pathlib import Path
import gzip
import hashlib
import json

root = Path("data/conjunctions")
manifest = json.loads((root / "manifest.json").read_text())


def load_conjunction_file(logical_name):
    info = manifest["files"][logical_name]
    compressed = (root / info["gzip"]["path"]).read_bytes()
    assert hashlib.sha256(compressed).hexdigest() == info["gzip"]["sha256"]
    raw = gzip.decompress(compressed)
    assert hashlib.sha256(raw).hexdigest() == info["sha256"]
    return json.loads(raw)


years = load_conjunction_file("yearly.json")["periods"]
for year in years:
    print(year["period"], year["unique_pairs"], year["unique_exposed_objects"])

metadata_table = load_conjunction_file("rankings/satellites.json")
metadata = {
    row[0]: dict(zip(metadata_table["columns"], row))
    for row in metadata_table["rows"]
}
latest = years[-1]
page = load_conjunction_file(latest["rankings"]["satellite_pages"][0])
for values in page["rows"][:5]:
    row = dict(zip(page["columns"], values))
    satellite = metadata.get(row["sat_id"], {})
    print(row["sat_id"], satellite.get("sat_name"), row["unique_neighbors"])

with gzip.open("data/maneuvers/summary.json.gz", "rt") as handle:
    maneuvers = json.load(handle)
first = dict(zip(maneuvers["columns"], maneuvers["rows"][0]))
print(first)
```

For a quick command-line inspection:

```bash
gzip -dc data/conjunctions/monthly/2020-01.json.gz | python3 -m json.tool
```

## Interpretation and reproducibility

These are research screening results, not operational collision warnings or
proof of hostile behavior. Five-minute sampling can miss brief approaches and
the closest separation. Public orbital-record errors affect calculated
positions. Catalog type `PAYLOAD` means a satellite, not proof that it is still
operating. Names and countries reflect the metadata used for the release, not a
complete history of operators or ownership.

The files include all orbital-plane angles. They should not be treated as
numerically identical to paper figures that apply an additional plane-angle
filter. Top-100 lists are selected rankings, not complete encounter histories.
Missing coverage or an unavailable metric does not establish zero exposure.

For reproducible use, record the **Git commit**, dataset directory, date range,
and relevant manifest checksums. Credit USSPACECOM / Space-Track.org for the
underlying orbital data and Satellite Proximity for these derived analyses.
This repository distributes derived summaries, not the upstream orbital records.

Repository setup, validation commands, and automated publication instructions
are in [MAINTAINERS.md](MAINTAINERS.md).
