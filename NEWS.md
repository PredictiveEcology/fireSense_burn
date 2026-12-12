# fireSense_burn (development version)

* `ignitionSource = "observedPolygons"` burns the spread fit's pixels of each fire (`fireSenseUtils::polygonCells()`, fireSenseUtils >= 0.2.3.9206): the cells whose centre is in the polygon, one fire per cell. A fire covering no cell centre now burns nothing (it burned its one pixel), and a cell under two fires of a year belongs to the last one. The fit's target sizes and the hindcast's observed sizes count the same pixels.
* `init` stops with a message when `rasterToMatchLargeELF` is not on the grid of `rasterToMatch` (the burn grid), once, instead of each year coping with the difference. fireSense_ELFs puts them on one grid. The `inELFCore(grid = )` in `burn()` stays as a guard.

* Fix: fires started in the buffer and core starts were dropped when `rasterToMatchLargeELF` is not on the burn grid (it is trimmed separately, so in some ELFs it has a different extent). `burn()` read each ignition's `pixelID`, a cell of the burn grid, as a cell of `rasterToMatchLargeELF`, so the core test looked at the wrong place. It now places the cell on the burn grid (`inELFCore(grid = )`). In the ELF 5.2.1 1986 hindcast, 34 of 276 fires started in the buffer. Results change for every ELF whose two grids differ.
* New parameter `observedStartLocation` (default `"centroid"`, unchanged), with `ignitionSource = "observedEscapes"`: `"ignitionPoint"` starts each observed escape at the NFDB ignition point that matches its polygon (`fireSenseUtils::ignitionPolygonPairs()`), moved to the nearest burnable pixel of the fire if it is not on one, instead of the snapped polygon centroid, which lies inside the burned area by construction. An escape with no matched point starts at its centroid, and a message counts them. New input `ignitionFirePoints` (from fireSense_dataPrepFit, or made from the `studyArea` as `nonEscapedFireSizesHa` is).
* New `ignitionSource = "observedPolygons"`, for attribution runs that burn the observed fires instead of simulating them: each year the polygons of `firePolys` of that year, of `fireCauses` and not prescribed burns (`fireSenseUtils::modelledFires()`), burn every burnable pixel (`flammableRTM`) they cover, in the core and the buffer. Ignition, escape and spread are skipped, so the ignition and spread inputs are not needed, and `nonEscapedFireSizesHa` is not made. The burn outputs are set as in the other modes (new internal `recordBurn()`, the end of `burn()`). The pixels are `fireSenseUtils::polygonCells()`'s, as the fit's `burnableHa` counts them, so a fire smaller than a pixel burns its pixel; `igLoc` in `burnSummary` is the fire's lowest burnable cell, not an ignition point. `flammableRTM` must be on the grid of `rasterToMatch` (an error otherwise). Needs fireSenseUtils >= 0.2.3.9192 (`polygonCells()`).
* The burn maps (annual fire IDs, cumulative burn map, spread probability) are drawn in every plot year, also a year without fire: `burn` returned before `Plots()` when nothing burned, so such a year (often the last) had no figure and no cumulative map. New internal `plotBurnMaps()`.
* `.plots` defaults to `"screen"` (was `NULL`, no plots), as in the other fireSense modules: a new user sees the burn maps. `NA` or `NULL` for none; `"png"` saves them and lists them in `outputs(sim)`.
* Replay hindcasts. New parameter `replaySave` (default `FALSE`): each burn event adds its rep's ignitions (`rep`, `pixelID`, `escaped`) to `hindcast_ignitions.csv` in `outputPath(sim)`. New `ignitionSource = "replay"` with `replayFrom` (the folder of a reference hindcast job): each rep spreads exactly that rep's ignitions and escapes, and nothing is drawn, so hindcasts that differ in spread alone share their escapes rep by rep. A hindcast made before `replaySave` has no such file; its ignitions are rebuilt from `fireSense_burnSummary.csv` (a fire of at least the escape size escaped) and checked against the escapes of `hindcast_reps.csv`, with a warning naming the reps that differ (about 2% of reps of the Nov 14 2026 hindcasts, by one escape: an escape blocked below the escape size, or two on one pixel). The default is unchanged.
* New parameter `yearEffects` (default `"draw"`, unchanged). With `"fitted"`, for hindcasts of fit years, the expected ignitions and escapes are multiplied by the year's fitted multipliers, the layers `ignitionYearEffect` and `escapeYearEffect` of `fireSense_IgAndEscapeProbRas` (fireSense_ignitionPredict, from fireSense_ignitionFit's `yearEffects`), instead of `fireSenseUtils::yearEffectMultiplier(sd, z)`, each rep-year drawing its multiplier from the fit's gamma posterior (layers `ignitionYearEffectShape`, `escapeYearEffectShape`; one uniform per rep-year and process) so the reps keep the uncertainty of the year's effect; cells without one keep the draw (`yearMultipliers()`), and a message says so once per run when the year has none (fits stored before fireSense_ignitionFit had them). z is still drawn, and the default `"draw"` uses the same random numbers as before. Forecasts and NRV runs keep the draw. `drawEscapes()` uses `fireSenseUtils::escapeProbPerIgnition()` (same values). Needs fireSenseUtils with it.
* The year effect and the per-fire effect use the link of the ledger row (new input `fireSense_SpreadLink`, from `fireSense_spreadPredict`): `"powerLaw"` as before, or `"powerLawSmooth"` or `"richards"`, which have a lower asymptote, so a fire on a landscape of very low x still spreads. `spreadCpp()` gets the link and its per-cell parameters (`fireSense_SpreadPowerLaw`) on the per-fire path. Without `fireSense_SpreadLink` the link is `"powerLaw"`, as before. Needs fireSenseUtils and SpaDES.tools with the links.

* The core rule, the escape-definition check and the run's escape definition are fireSenseUtils' (PredictiveEcology/fireSenseUtils#222): `inELFCore()`, `checkEscapeDefinition()` on the fit's one-row-per-ELF table and `escapeDefinitionOf()`; `coreCells()`, `checkFitEscapeDefinition()` and `escapeParams` are gone. `yearSpreadProb()`'s power-law branch uses `linkedSpread()`, so the two share one path (same results). `observedEscapeStarts()` takes the definition. Needs fireSenseUtils with that PR.
* Fires start only in the core of `rasterToMatchLargeELF` (new optional input; the cells at `fireSenseUtils::fireSenseELFCoreValue` of a one-ELF raster, every labelled cell of a multi-ELF one). A start in the buffer, or outside the ELF, is dropped before spreading: the ignition maps and `ignitionsAndEscapes` stay complete, and fires still spread into the buffer. Without the input a fire may start anywhere, as before. Results change for a one-ELF run with a buffer.
* `ignitionSource = "observedEscapes"` starts the fires of the year's observed escapes from the snapped centroids of their polygons (`fireSenseUtils::escapeFireSet()` with `starts = NULL`, the spread fit's starts), replacing the NFDB points of at least 50 ha. It needs the new input `firePolys` (annual fire polygons, as in `fireSense_dataPrepFit`) instead of `ignitionFirePoints`, which is removed.
* The escape definition is `escapeSizeHa` (default `fireSenseUtils::fireSenseEscapeSizeHa`, no longer a literal 50) and `fireCauses`. `paramCheckOtherMods()` stops the run if another module sets a different value, and a new input `fireSense_EscapeDefinition` (from `fireSense_spreadPredict`: a data.frame, one row per ELF, `NA` rows not checked) is compared row by row with them by `fireSenseUtils::checkEscapeDefinition()`, which stops on a mismatch. Needs fireSenseUtils PR 221.
* A per-fire random effect: with the new input `fireSense_SpreadFireSD` (`fireSpreadSD` of the fit, from `fireSense_spreadPredict`) above 0 somewhere, `burn()` spreads in `SpaDES.tools::spreadCpp(link = "powerLaw")` on the linear predictor `fireSense_SpreadLinear`: the year effect is added to x of every cell as before, each fire gets its own offset `rnorm(1, 0, sd)` (the sd of its start pixel), and the link parameters are per cell (an ncell x 4 matrix from `fireSense_SpreadPowerLaw`, so each ELF has its own). It needs `fireSense_SpreadPowerLaw` and `fireSense_SpreadLinear` (an error otherwise). With 0 or no `fireSense_SpreadFireSD` the spread and its random numbers are unchanged. Needs SpaDES.tools PR 156 and `fireSense_spreadPredict`'s `per-fire-sd` branch.

* A run without `fireSense_dataPrepFit` (one that only predicts) gives the ignitions that do not escape their sizes: with a `studyArea`, `.inputObjects` makes `nonEscapedFireSizesHa` from the study area's NFDB fires (`fireSenseUtils::nfdbFirePointsOfCauses()`, `nonEscapedFireSizes()`), as `fireSense_dataPrepFit` does. Without them those ignitions burned nothing. New parameters `fireCauses` and `fireYears`, as in `fireSense_dataPrepFit`; new input `studyArea`.

- The power-law year effect uses the link's `shape` too: `fireSense_SpreadPowerLaw` (from `fireSense_spreadPredict`) may carry `shape` (a vector element or a raster layer), and `yearSpreadProb()` maps `x + eps` with `fireSenseUtils::powerLawLink(x + eps, pc, gamma, floor, shape)`. Without `shape` it is 1, the original link, so results are unchanged. Needs fireSenseUtils >= 0.2.3.9137.

- Escapes are drawn binomially over a coarse pixel's ignitions (`drawEscapes()`), each ignition escaping with probability `escapeProb * (1 - exp(-igProb)) / igProb` (capped at 1), instead of `pmin(rpois(escapeProb), ignitions)`. The escape model is fitted on ignited pixel-years only, so `escapeProb` is already the mean escapes of an ignited pixel, and truncating a Poisson draw at the ignitions lowered it (about 21-25% too few escapes at ELF 11.3, where the ignition mean is low). Simulations and hindcasts now draw more escapes where the ignition mean is low, matching the escape fit.
- With a power-law spread fit the year effect is now added to the linear predictor x of every flammable pixel, taken from the new input `fireSense_SpreadLinear` (fireSense_spreadPredict, PR 33), not recovered from p. `fireSenseUtils::powerLawLink()` clips a pixel with a low x to p = 0, so x could not be recovered there and those pixels never burned, even in dry years (19-29% of the flammable pixels at ELF 11.3, about half the hindcast area burned). `yearSpreadProb()` takes `linear` and stops, naming `fireSense_SpreadLinear`, if `fireSense_SpreadPowerLaw` is set and the year effect is above 0 without it. The logit path (other links) and runs without a year effect are unchanged. Needs fireSense_spreadPredict with `fireSense_SpreadLinear`.

- Ignitions and escapes draw independent year effects: `yearZ()` now returns two independent z ~ N(0, 1), `c(ignition = , escape = )`, each scaled by its own model's `ignitionYearSD` or `escapeYearSD`, where one z was shared. Escapes are drawn only where an ignition fell, so the shared z multiplied the two year effects and inflated the expected escapes by `exp(ignitionYearSD * escapeYearSD)` (1.43 for ELF 6.6.1), while in the fit data the two models' year residuals are uncorrelated (r = -0.001). Simulations with a year effect now have fewer escaped fires and burn less area. Without `ignitionYearSD` and `escapeYearSD`, or with 0, nothing changes and a seed reproduces earlier runs exactly.
- New parameter `ignitionSource` (default `"predicted"`, unchanged behaviour). With `"observedEscapes"` each burn event spreads the observed escapes of year `floor(time(sim))` from the new optional input `ignitionFirePoints` (fireSense_dataPrepFit's NFDB natural-cause points): fires of at least `escapeSizeHa` and larger than a pixel (`fireSenseUtils::escapedFires()`), each from the pixel its point falls in, and nothing is drawn from `fireSense_IgAndEscapeProbRas`. Observed fires that did not escape are left out. A hindcast with it tests spread alone (`observedEscapes()`).
- Spread draws its own year effect: `burn` no longer passes the z of the ignitions and escapes (`yearZ()`) to `yearSpreadProb()`, which draws an independent z ~ N(0, 1) per burn event. One shared z made years with many escapes also spread hard, and hindcasts burned 1.7-2 times the area the fit implies, where the fit draws the spread year effect independently of the escapes. Drought already enters every model as a covariate, so the random year effect is what is left after climate and need not be shared. The ignitions' and escapes' random stream is unchanged for a seed; spread's z is now the draw after theirs, so area burned changes in runs with `ignitionYearSD` or `escapeYearSD` above 0 and a spread year effect. Other runs are unchanged. Fits are unaffected.
- `placeIgnitions()` places every drawn ignition: a coarse pixel that drew more ignitions than it has fine pixels gets one on each fine pixel and the excess on fine pixels drawn with replacement (a `pixelID` can repeat, each row its own chance to escape), instead of stopping the run with "cannot take a sample larger than the population". Several escaped ignitions on one pixel are one fire. Runs without such pixels are unchanged.
- `placeIgnitions()` draws a coarse pixel's ignitions by row, not by `sample(pixelID, n)`. A coarse pixel with exactly one fine pixel drew from `1:pixelID`, placing its ignition on an unrelated pixel, which could leave `escapes` `NA` and stop the run with "vector size cannot be NA". Ignition placement, and so results, change in every run with such pixels.
- The year effect is now shared by spread, ignitions and escapes: `burn` draws one `z ~ N(0, 1)` per year (`yearZ()`) and uses it for all three, so a bad spread year is also a bad ignition and escape year. Spread is unchanged (`x + z * yearSpreadSD`, `yearSpreadProb()` now takes `z`). The expected ignitions and escapes of each coarse pixel are multiplied by `fireSenseUtils::yearEffectMultiplier(sd, z) = exp(sd * z - sd^2 / 2)`, which has mean 1, so the long-run means are kept; `sd` comes from the new optional layers `ignitionYearSD` and `escapeYearSD` of `fireSense_IgAndEscapeProbRas` (fireSense_ignitionPredict, from the fits' `yearSD` estimated by fireSense_ignitionFit). Without those layers, or with 0, nothing changes: `z` is then drawn in `yearSpreadProb()` as before, so a seed reproduces earlier runs exactly. Needs fireSenseUtils (>= 0.2.3.9112).
- A fit made with `fireSense_spreadFit`'s `spreadLink = "powerLaw"` adds its year effect to the linear predictor `x`, not to the logit of `p`; `burn` now does the same. New input `fireSense_SpreadPowerLaw` (from `fireSense_spreadPredict`: `pc`, `gamma`, `floor`) lets `yearSpreadProb()` recover `x` from `p`, add `z * sd`, and map back with `fireSenseUtils::powerLawLink()`. Without it (the ceiling and climateOutside links, every earlier run) the year effect is added on the logit exactly as before. Needs fireSenseUtils (>= 0.2.3.9107) and fireSense_spreadPredict's PR 31.
- `drawCounts()` takes the objective it can draw from, `"count:poisson"`, from `fireSenseUtils::ignitionObjectiveTxt` (the objective the ignition and escape models are fitted with) instead of its own copy; same behaviour. Needs fireSenseUtils (>= 0.2.3.9104).
- Breaking: `burn` now draws the ignitions and escapes (it makes `ignitionsAndEscapes`) from `fireSense_IgAndEscapeProbRas` and `fireSense_IgAndEscapeDistribution`, made by `fireSense_ignitionPredict` (>= its PR 33). `placeIgnitions()`, `coarseToFineMap()` and `fineCoarseTable()` moved here from that module. New inputs: those two and `ignitionFitRTM`; `reproducible` is in `reqdPkgs`.
- Ignitions are Poisson draws with mean `ignitionProb`, escapes Poisson with mean `escapeProb`, capped at the ignitions (was `rbinom(ignitions, min(mean, 1))`); other objectives stop. A seed no longer reproduces earlier runs.
- Without `fireSense_IgAndEscapeProbRas`, a supplied `ignitionsAndEscapes` is spread as it is.

- `SpaDES.core` is now in `reqdPkgs` (`scheduleEvent()`, `P()`, `Plots()` are used).
- `rstCurrentBurn` and `rstAnnualBurnID` are now all-`NA` rasters in a year without fire, not grids with no cell values, so `terra::writeRaster()` can save them (`emptyBurnRaster()`).

# fireSense_burn 2.2.0

This release makes the fire simulation behave the way the fitted models assume. Fires now spread with the same method used when fitting, each escaped ignition becomes exactly one fire, and ignitions that do not escape burn a small, realistic area instead of none. Year-to-year variation in fire spread, estimated during fitting, is applied each year. The burn maps start empty every year, so a year without fire no longer shows the previous year's fires.

The module was renamed from `fireSense` to `fireSense_burn`, since `fireSense` is now the parent module for the whole family; projects need to use the new name. Unused settings were removed, and the module is now licensed under GPL-3.

- License: GPL-3.

# fireSense_burn 2.1.0

- Renamed from `fireSense` to `fireSense_burn` (module naming convention `<model>_<camelCaseComponent>`); projects must rename the module and its `params` key. `loadOrder` and the `whichModulesToPrepare` default now name `fireSense_ignitionPredict` and `fireSense_spreadPredict` (renamed from `fireSense_IgnitionPredict` and `fireSense_SpreadPredict`); a project that sets `whichModulesToPrepare` must use the new names. The default no longer lists `fireSense_EscapePredict`, a module that no longer exists (fireSense_ignitionPredict predicts escapes).

- New parameter `.studyAreaName` (default `NA`), the name PredictiveEcology modules use for the study area. This module does not use it yet.
- `rstCurrentBurn` and `rstAnnualBurnID` now start empty in every burn event. In a year with no fire (no
  ignitions, or none escaped and no small fires) `burn()` returned before rebuilding them, so they kept the
  previous fire year's pixels; CBM_dataPrep, which reads `rstCurrentBurn` yearly as disturbance events, would have
  disturbed those pixels again. `burnMap` and `burnSummary` were not affected.
- `jumpTries` defaults to 20, as fireSense_SpreadFit's fit does (>= 1.0.6.9013), so a forecast spreads
  escaped fires the way they were fitted. 0 turns jumping off.
- One fire per escaped ignition. `ignitionsAndEscapes` must have `escaped` (fireSense_IgnitionPredict >=
  1.0.0.9003); `escapes` is a coarse pixel's count repeated on each of its ignitions, and spreading `escapes`
  fires from every row gave, e.g., 8 fires where there were 2 escapes.
- New parameter `escapeSizeHa` (default 50), as in the spread fit: each escaped fire burns its first 50 ha
  whatever its spread probability (`SpaDES.tools::spreadCpp(minSize =)`), then spreads normally. `jumpTries`
  (default 0, off) and `jumpMeanDist` (default 3 cells) pass through to `spreadCpp()` for fires stuck under
  that size.
- New input `nonEscapedFireSizesHa` (from fireSense_dataPrepFit): each ignition that did not escape burns a
  small patch with a size drawn from the study area's observed fires below `escapeSizeHa`. Without it, as
  before, those ignitions burn nothing.
- Needs SpaDES.tools >= 2.1.3.9009 and fireSenseUtils >= 0.2.3.9044. Version 2.0.2.9002.
- New `loadOrder = list(after = c("fireSense_IgnitionPredict", "fireSense_SpreadPredict"))`. Without it, ties in
  event time and priority fall back to a dependency-graph sort that does not always put `burn` after that
  year's ignition and spread predictions. Version 2.0.2.9005.

- Fires spread with `SpaDES.tools::spreadCpp()`, the spread the fit uses (fireSenseUtils' objective), instead
  of `spread2()`, so a forecast spreads fires as the fitted parameters assume. Several escapes on one pixel are one
  fire; `spread2()` stopped with "start has duplicates" at three or more. `burnDT` now holds `initialPixels`,
  `pixels` and `fire_id`.
- New input `fireSense_SpreadSD`, the per-year random effect fitted by fireSense_SpreadFit (`yearSpreadSD`): each
  year draws one z ~ N(0, 1) and every fire that year spreads with plogis(qlogis(p) + z * sd). A seasonal
  departure: a bad year makes every fire bigger. A raster sd (one per ELF) scales the shared z per ELF. `NULL`
  or 0: no effect.


## Breaking changes

- Removed parameters that nothing read: `plotIgnitions`, `.saveInitialTime`, `.saveInterval`. Stop setting them.
- Input `flammableRTM` is now declared `SpatRaster` (was `list`), which is how it was always used.

# fireSense 2.0.2

First release from `development` since `master` was last updated (2022-02-17). Full history: https://github.com/PredictiveEcology/fireSense_burn/compare/504f990...v2.0.2

## Breaking changes

- Removed input `fireSense_EscapePredicted` (RasterLayer).
- Removed input `fireSense_IgnitionPredicted` (data.frame).
- Input `fireSense_SpreadPredicted` is now `SpatRaster` (was `RasterLayer`).
- Output `burnMap` is now `SpatRaster` (was `RasterLayer`).
- Output `rstAnnualBurnID` is now `SpatRaster` (was `RasterLayer`).
- Output `rstCurrentBurn` is now `SpatRaster` (was `RasterLayer`).
- Removed parameter: `.plotInitialTime`.

## New features

- New inputs: `flammableRTM`, `ignitionsAndEscapes`, `rasterToMatch`.
- New parameters: `.plots`, `plotIgnitions`.

## Dependencies

- No longer depends on `raster`.
- Now depends on `terra`.

## Testing

- testthat suite and CI (`testthat-module`), including a snapshot of the module's inputs, outputs and parameters in `tests/testthat/test-metadata.R`.
