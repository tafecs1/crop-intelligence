# CropIntel – All-India tehsil crop intelligence

Monthly GitHub Actions run of CropIntel (v4.9) that writes 8 tabs to a Google Sheet:
`Crop_Intelligence_Current`, `NDVI_MoM`, `EVI_MoM`, `NDWI_MoM`, `NDRE_MoM`, `SAVI_MoM`, `BSI_MoM`, `Ideal_Crop_Window`.
An Excel copy (plus Area_Balance, Data_Sources, References, Validation, QC_Summary, Stage_Report) is attached to every run as an artifact.

`Crop_Intelligence_Current` has **one row per tehsil × crop**. Paddy is one `Rice (paddy)` row per tehsil: area = growing +
newly transplanted + harvested paddy this season; the row's stage is that of the largest growing part, and the other parts are listed
in `Crop Area Evidence` / `Alternative Stage Candidates`. Possible paddy (flooded, no canopy rise yet) is reported there but not counted.

## Schedule (runs by itself)
| Repo variable `CROPINTEL_SCHEDULE` | Automatic runs |
|---|---|
| not set / `monthly` (default) | **All India, 2nd of every month 02:00 IST** (just after the Earth Engine monthly quota reset) |
| `weekly` | Every Monday 02:00 IST, states from `CROPINTEL_STATES` (not set = all India); no monthly run |
| `both` | Monthly all-India + weekly `CROPINTEL_STATES` |

Other optional repo variables (Settings → Secrets and variables → Actions → **Variables**):
`CROPINTEL_MONTHLY_SHARDS` (default 10), `CROPINTEL_STATES` (e.g. `Tamil Nadu,Kerala`), `CROPINTEL_SHARDS` (weekly/manual, default 6),
`CROPINTEL_MAX_RESUMES` (default 6), `RICE_VH_FLOOD_DB` / `RICE_VV_FLOOD_DB` / `RICE_VH_DROP_DB` / `RICE_VH_RISE_DB` (paddy thresholds).

Manual run: Actions → **CropIntel** → Run workflow. States: `ALL` = all India, empty = `CROPINTEL_STATES`. Leave Run date and
Resume attempt empty / 0 (they are filled automatically when a run resumes itself).

## How a run works
1. **setup** – fixes one run date (IST) for all jobs and the number of shards.
2. **tests** – synthetic tests; extraction starts only if they pass.
3. **extract** – N parallel shards pull Earth Engine data. Each shard stops starting new work after 4 h, hands over every
   finished batch, and waits/retries when Earth Engine reports its concurrency limit (429).
4. **build** – merges the shards' results with the shared cache and runs the full pipeline. If any batch is missing (time limit or
   a crashed shard) nothing is published, the work done is saved, and the **resume** job restarts the workflow with the same run date
   (up to `CROPINTEL_MAX_RESUMES` times). When complete, it writes the Sheet and commits `data/last_run.json` (run record; this
   also counts as repository activity, so GitHub does not switch the schedule off after 60 days).
5. **keepalive** – every Monday, touches the shared cache so GitHub's 7-day cache eviction never removes it between monthly runs.

Finished half-year Sentinel-2 composites are cached and reused the next month; only the current half-year is recomputed.

## Secrets (Settings → Secrets and variables → Actions → Secrets)
| Secret | Value |
|---|---|
| `EE_KEY_JSON` | full JSON key of the service account registered for Earth Engine |
| `EE_PROJECT` | Google Cloud project ID used for Earth Engine |
| `CROP_SHEET_ID` | Google Sheet ID (or full link) |
| `SHEETS_KEY_JSON` | optional – a different service-account key for Sheets; default is `EE_KEY_JSON` |

Share the Google Sheet with the service-account e-mail as **Editor**. Settings → Actions → General → Workflow permissions may stay
"Read" – the jobs that need more (commit the run record, start a resume) request it themselves.

## Evidence rules
Every stage is satellite-observed, model-inferred from an OBSERVED planting date, field-verified, or an explicit
"Stage unresolved – …" status with its reason and next action. Crop statistics (CROPGRIDS 2020, optional SPAM / APY) are only listed
as candidates. Confidence scores are provisional rubric scores, not accuracy (no field validation data yet).
`Ideal_Crop_Window` is district-level and currently covers Tamil Nadu (sourced TNAU calendar, `data/tn_district_crop_calendar.csv`).
Tests: `pytest -q tests`. Change log and open issues: `docs/CORRECTION_REPORT.md`. Optional extras: `data/README.md`.

## Join key for dashboards
`Tehsil LGD Code` (text) from the LGD sub-district file on bharatlas.com – use it, not names, to join with the Agri, Weather and
Groundwater sheets. `Ideal_Crop_Window` joins on `District LGD Code`.
