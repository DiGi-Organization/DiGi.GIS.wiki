# Orthophoto Inventory

A per-sheet inventory of the archival orthophotos of Poland published by GUGiK: what was photographed, when, at what ground resolution and of what type, and how well each image suits building recognition. It answers the question a time-enabled WMS cannot: *was this location actually photographed in year X, and on which day?* A year being in the archive does not mean every part of the country was flown in it.

Code: `DiGi.GIS` (index, probes, duplicates, usability, availability matrix; DiGi.GIS#15, #16) and `DiGi.GIS.Emgu.CV` (blank detection and obstacle fractions; DiGi.GIS.Emgu.CV#1). Production run: DiGi.GIS#17.

---

## 1. Services

| Purpose | Endpoint | Notes |
|---|---|---|
| Sheet index (one typename per year, `gugik:SkorowidzOrtofomapy<year>`) | `https://mapy.geoportal.gov.pl/wss/service/PZGIK/ORTO/WFS/Skorowidze` | WFS 1.1.0. `SERVICE`, `VERSION` are mandatory. Paged with `COUNT`/`STARTINDEX` (page 5 000); `RESULTTYPE=hits` gives the count. |
| Time-enabled imagery | `.../PZGIK/ORTO/WMS/StandardResolutionTime`, layer `Raster` | Monthly `TIME` from 1995; a year (`TIME=2023`) is accepted. |
| True orthophoto sheets | `.../PZGIK/ORTO/WMS/TrueOrtho`, layer `Skorowidze` | The WFS answers `Unauthorized`; sheets are read per point with `GetFeatureInfo` (HTML for attributes, GML for boxes). |

API: `Query.OrtoSheetCountAsync`, `Query.OrtoSheetsAsync`, `Convert.ToDiGi_OrtoSheets`, `Query.OrtoImageProbesAsync`, `Query.TrueOrthoSheetsAsync`, `Query.OrtoSheetDuplicateGroups`, `Query.OrtoSheetUsability`, `Create.OrtoAvailabilityMatrix`, `Convert.ToSystem_Strings` (TSV), and in DiGi.GIS.Emgu.CV `Query.IsOrtoBlank`, `Create.OrtoObstacleFractions`, `Query.OrtoObstacles`.

## 2. Traps

- **Axis order differs by format.** The WFS `posList` is **northing first**; the converter swaps it. The true orthophoto `gml:coordinates` boxes are **easting first** and are not swapped. A swap cannot be caught by an extent check alone, because Poland's PL-1992 easting and northing ranges overlap.
- **Scale limit answers white, not an error.** Above `MaxScaleDenominator` 47 247.02 the WMS answers HTTP 200 with a uniform white tile. `OrtoImageProbesAsync` refuses any tile coarser than half the limit before sending.
- **Blanks are flaky.** The same tile has returned content on a second request, so a blank is asked for twice before it is recorded.
- **Classify before hashing.** Every blank tile has the same SHA-256, so the order is exception → blank → hash; hashing first would turn all blanks into one duplicated epoch.
- **Analog dates are placeholders.** An analog sheet dated 1 January has year precision only (`OrtoDatePrecision.Year`); a digital 1 January is a real day.
- **True orthophotos are a separate product.** They are not rows of the standard index: separate downloads (`DaneFotogrametryczne/TrueOrtho/`), 1:2 500 and 1:5 000 sheets, about a dozen cities. Sheet identifiers and flight days are shared with the standard product (Warsaw `N-34-138-D-d-2-4`).
- **Sheet identifiers are opaque.** Both map-sheet (`N-34-138-D-d-2-4`) and TERYT-like (`7.169.20.05`) forms occur; they are never parsed.

## 3. Duplicate rule

Two rows are one image when **either** holds (the groups are the union):

- **A:** the same `DownloadUrl`.
- **B:** the same `SheetId`, `Date`, `PixelSize`, `ColorMode` and `OrtoType`. Re-registrations get fresh files, so A alone misses them (`N-34-139-C-c-1-1` twice in 1976, black and white at 0.1 m; 324 such groups nationally).

The colour mode is in the key because one flight is published as a CIR and an RGB composite, two different files (`N-34-138-B-d-1-4`, 2024-07-18 at 0.25 m, once CIR and once RGB). The type is in the key because true and standard orthophotos share sheet identifiers and flights.

Neither rule merges by sheet identifier alone: the same sheet with a different date and resolution is a genuine re-acquisition. The canonical row of a group is the one with the earliest year, then the earliest register date.

## 4. Usability rubric (version 1)

Score on [0, 1], a weighted sum of five factors (`Constants.OrtoUsability`); tables scored under different versions are not comparable.

| Factor | Weight | Values |
|---|---|---|
| Resolution | 0.35 | Linear between knots 0.10 / 0.25 / 0.50 / 1.00 / 2.00 m → 1.00 / 0.90 / 0.60 / 0.35 / 0.15 |
| Orthophoto type | 0.15 | True 1.00, standard 0.70, unknown 0.50 |
| Colour mode | 0.15 | CIR 1.00, RGB 0.90, black and white 0.50, unknown 0.60 |
| Source | 0.10 | Digital 1.00, analog 0.60, unknown 0.80 |
| Clarity | 0.25 | 1 − measured obstacle fraction (priors when not probed) |

A sheet the index marks as not completely filled is capped at 0.5. The scores are for relative sample selection, not radiometric claims.

## 5. Obstacle heuristics (DiGi.GIS.Emgu.CV)

The tile is cut into 16 px blocks. A bright, smooth, neutral block is cloud; a mid-bright, smooth, neutral block is haze; in other blocks each pixel is snow (bright and neutral) or shadow (dark). Each pixel counts towards at most one obstacle. Open water passes the shadow rule and large flat roofs can pass the haze rule.

## 6. Availability matrix

`Create.OrtoAvailabilityMatrix(sheets, cellSize, coverageFraction)` keeps one canonical row per duplicate group and, per square cell, records each date whose sheets together cover at least `coverageFraction` of the cell, with the gaps in days between dates. Sheets flown on different days never combine, so a large cell or a high fraction under-counts at sheet seams.

## 7. Production run

Run on 2026-11-03 (DiGi.GIS#17) with two gated `[LongFact]` runners in DiGi.Test (`DIGI_ORTO_INVENTORY_RUN=1`, `DIGI_TEST_MAX_DURATION=Long`): `DiGi.GIS.xUnit/Facts/OrtoInventory_Index.cs` and `DiGi.GIS.Emgu.CV.xUnit/Facts/OrtoInventory_Probes.cs`. Outputs are in `user files/reports/` and are not committed.

### National index

| Measure | Value |
|---|---|
| Typenames | 49 (1957–2026) |
| Rows | 1 337 341, equal to the `RESULTTYPE=hits` count in every year |
| Footprints outside the PL-1992 extent | 0 |
| Distinct images after deduplication | 1 218 385 |
| Groups of two or more rows | 114 729 (almost all one file listed twice) |
| Pull time | 23 min, about 2.6 GB cached |

The run corrected rule B: without the colour mode in the key, 277 043 groups joined the CIR and RGB files of one flight.

| Cell | Coverage | Cells | Dated observations |
|---|---|---|---|
| 2.5 km | 0.5 | 51 338 | 483 306 |
| 2.5 km | 0.9 | 50 806 | 399 540 |
| 5 km | 0.5 | 12 809 | 119 930 |
| 5 km | 0.9 | 12 580 | 84 118 |

At 0.9, sheet seams cost 30 % of the observations at 5 km and 17 % at 2.5 km. The delivered setting is **2.5 km / 0.5**, together with the deduplicated sheet table, under usability version 1.

### Probe campaign: county 1465 (m. st. Warszawa)

21 cell centres (5 km grid) × 32 years (1995–2026) = 672 tiles of 256 m at 512 px, taking 3 h 18 min.

| Status | Tiles |
|---|---|
| Image | 527 |
| Blank | 138 |
| Undefined (no answer after retries) | 7, all in the easternmost column; a later retry gave 4 images and 3 blanks |

- **A WMS year is not an acquisition.** 257 tiles answered `Image` in a year when the index has no sheet at the point. The service serves the nearest earlier imagery, and the same image (by SHA-256) is served for up to 6 consecutive years at one point. Only the index dates an observation.
- **Before 2001 the archive is nearly empty here:** 1995–2000 are blank at 20 of the 21 points.
- **Blanks are flaky:** 8 of the 280 tiles that the index covers were blank on both requests.
- **Obstacles:** 499 images show no measured obstacle. 12 are flagged for shadow, 6 haze, 5 snow and 5 cloud.
- **Usability** (version 1, with the measured clarity): from 0.50 to 0.955, mean 0.879, over 270 probes covered by the index.
- **True orthophotos:** only 1 of the 21 centres is covered (`N-34-139-C-a-4-3`, 2025-10-21, 0.05 m). In this grid, coverage is limited to southern Warszawa.
- **Verification passed:** no image hash recurs at three or more points (no blank recorded as an image), and every usability score recomputes identically.

## 8. Limits

- The probe campaign covers one county (1465, m. st. Warszawa); elsewhere only the index is measured.
- Obstacle fractions are heuristics measured on one 256 m tile per cell and year.
- The WMS `TIME` year returns the most recent imagery up to that year, which is not necessarily a sheet the index lists for that year at the location.
- A blank answer can be service flakiness rather than missing imagery, even after the second request.
