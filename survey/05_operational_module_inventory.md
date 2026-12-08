# 05 — Operational radar system modules: MRMS, WDSS-II, OPERA/BALTRAD, and where radar-wow stands

*Compiled 2026-11-28 from: the official MRMS operational GRIB2 product table (151 products,
https://www.nssl.noaa.gov/projects/mrms/operational/tables.php); Zhang et al. 2016 BAMS (MRMS QPE,
doi:10.1175/BAMS-D-14-00174.1); Smith et al. 2016 BAMS (MRMS severe/aviation, doi:10.1175/BAMS-D-14-00173.1);
Tang et al. 2020 JTECH (MRMS radar QC updates); Qi & Zhang 2017 JHM (seamless hybrid scan, doi:10.1175/JHM-D-16-0197.1);
Martinaitis et al. 2020 JHM (multi-sensor QPE); the WDSS-II algorithm suite (Lakshmanan et al. 2007); the BALTRAD
toolbox (github.com/baltrad: rave, bropo, beamb, baltrad-ppc, baltrad-wrwp; Michelson et al. 2018,
doi:10.5334/jors.193); EUMETNET OPERA Open Radar Data documentation. It extends the 23-item "Quasi-MRMS" list.*

Status: **built** (code, tests, verified notebook) · **partial** · **missing**. Module names are radar-wow's.

## A. Ingest and data handling

| Module | Source system | radar-wow |
|---|---|---|
| Raw radar to standard format (Level II, ODIM, IRIS, CfRadial, UF, Rainbow, GAMIC) | MRMS, BALTRAD (OdimH5 injector) | **built** read (`core.open_volume`, IRIS one-sweep files, ODIM); **partial** write (products as netCDF; no CfRadial/ODIM export of corrected volumes) |
| Split-file volume assembly (one file per moment / per elevation: OPERA BE, DE, FR) | OPERA | **built** `core.opera_files` + `open_volume(list)` (150 OPERA radars, 21 countries) |
| BUFR (older OPERA volumes) | OPERA (bbufr) | **missing** |
| Radar network metadata, VCP/scan-strategy handling | MRMS | **partial** (unique tilts, split cuts, damaged files) |
| CF / ODIM / GRIB2 / GeoTIFF product export | MRMS, BALTRAD (cf exporter) | **partial** (netCDF only) |

## B. Single-radar data quality

| Module | Source | radar-wow |
|---|---|---|
| Health check: noise floor, offsets, ZDR bias, geometry | (radar-wow) | **built** `core.diagnose` |
| Dual-pol QC (rhoHV + temperature rules) | MRMS dpQC (Tang 2014/2020) | **partial** signal mask + rhoHV rain masks; MRMS rule set not implemented |
| Bayesian QC using Doppler moments when dual-pol is degraded | MRMS (Tang 2020) | **missing** |
| Ground clutter (CMD, Hubbert 2009) | NCAR / NEXRAD | **built** `qc.Hubbert2009CMD` (not wired into pipeline) |
| Anomaly removal (clutter, speckle, emitters) | BALTRAD bropo | **partial** `qc.Despeckle`, `qc.InterferenceSpikes` |
| Hit-accumulation clutter map (static clutter climatology) | BALTRAD hac | **built** `qc.ClutterMap` (TERLS: 97 % of Ghats clutter removed, 4 % rain lost) |
| radvol spike / speck / non-met / beam-broadening / attenuation quality | BALTRAD radvol | **partial** (spikes, speckle, attenuation built; broadening and non-met QI missing) |
| Biological echo (birds, insects) | MRMS QC, MistNet | **missing** (MistNet stub) |
| Sun-spike detection and sun monitoring (calibration, pointing) | BALTRAD scansun, NEXRAD | **missing** |
| Total vs filtered reflectivity difference as quality | BALTRAD zdiff | **partial** (used for clutter-phase exclusion only) |
| Phase consistency check (PHIDP vs Z) | (radar-wow) | **built** `attenuation.common.phase_consistency` |
| Satellite cloud-type filter | BALTRAD ctfilter | **missing** |
| Quality index per gate (QI-total, RQI) | BALTRAD qi-total, MRMS RQI | **partial** (mosaic quality from height + blockage; no exported RQI / QI-total field) |
| Detection range | BALTRAD detection_range | **missing** |

## C. Polarimetric processing

| Module | Source | radar-wow |
|---|---|---|
| PHIDP processing, KDP (Vulpiani, LP, regression) | BALTRAD ppc, NEXRAD | **built** `kdp.*` |
| Attenuation correction S/C/X (linear, ZPHI, self-consistent) | BALTRAD ppc, MRMS X-band | **built** `attenuation.*` (X tested on samples only) |
| Hydrometeor classification (NEXRAD HCA, w2hydromet with NSE; MeteoSwiss semi-supervised) | NEXRAD, WDSS-II, MeteoSwiss | **built** `classification.Park2009HCA` (S band; 69-88 % gate agreement with NEXRAD Level III N0H) and `Besic2016HydroClass` (C/X); beam-filling terms and convective/stratiform split missing |
| Melting layer / bright band top and bottom | MRMS BrightBandTop/BottomHeight | **built** `classification.melting_layer_from_volume` (no gridded product) |
| ZDR / Z calibration (natural targets, self-consistency, birdbath, sun) | NEXRAD, BALTRAD | **built** `calibration.*` (birdbath and sun missing) |

## D. Doppler velocity

| Module | Source | radar-wow |
|---|---|---|
| Velocity dealiasing | MRMS v12.2, BALTRAD dealias | **built** `doppler.RegionDealias` + Py-ART/UNRAVEL wrappers, synthetic-folding benchmark (dual-PRF correction missing) |
| Azimuthal shear (LLSD), 0-2 km and 3-6 km merged | MRMS MergedAzShear | **missing** |
| Rotation tracks (30 min to 24 h, two layers) | MRMS RotationTrack* | **missing** |
| Wind profiles (VAD/VVP) | BALTRAD wrwp, NEXRAD VWP | **missing** |
| Storm motion field (for advection) | MRMS (segmotion), pysteps | **built** (pysteps Lucas-Kanade, per radar) |

## E. Gridding and reflectivity mosaics

| Module | Source | radar-wow |
|---|---|---|
| Polar to Cartesian | all | **built** `estimation.polar_to_cartesian` |
| Cartesian to polar | MRMS | **missing** |
| 3-D reflectivity mosaic (33 CAPPIs, 0.5-19 km) | MRMS MergedReflectivityQC | **missing** |
| 3-D ZDR and rhoHV mosaics | MRMS MergedZdr, MergedRhoHV | **missing** |
| Composite reflectivity (max, "optimal", low-level 0-4 km, layer composites) and its height | MRMS, OPERA DBZH | **partial** (lowest-elevation and column max on the OPERA grid; no layer composites) |
| Base reflectivity mosaic / reflectivity at lowest altitude | MRMS | **missing** (rain mosaic only) |
| Isothermal reflectivity (0, -5, -10, -15, -20 C) | MRMS Reflectivity_xC | **missing** |
| Hourly max composite / base reflectivity | MRMS CREF/BREF_1HR_MAX | **missing** |
| Rain mosaic, quality-weighted / max-quality | MRMS, OPERA RATE/ACRR, BALTRAD | **built** `mosaic.mosaic_hourly` (hourly totals) |
| Seamless hybrid scan reflectivity (with VPR) and its height | MRMS SeamlessHSR(Height) | **partial** (per-radar hybrid scan of rates; no SHSR Z product) |
| OPERA grid (LAEA 1 km / 2 km) products: max reflectivity, rain rate (lowest beam), 1-h accumulation | OPERA | **built** `mosaic.opera` (compared with OPERA, mosaic notebooks 03-04); ODIM file export **missing** |

## F. Severe-storm products

| Module | Source | radar-wow |
|---|---|---|
| VIL, VIL density, VII | MRMS, WDSS-II | **partial** (VIL inside VPR conv/strat split; no product) |
| Echo tops 18/30/50/60 dBZ | MRMS EchoTop_*, OPERA national ETOP | **missing** |
| Height of 50/60 dBZ above 0 C and -20 C | MRMS H50/H60 thickness | **missing** |
| SHI, POSH, MESH, MESH swaths | MRMS, WDSS-II | **missing** |
| VIL swaths | MRMS VIL_Max_* | **missing** |
| Storm cell identification and tracking (SCIT, segmotion) | NEXRAD, WDSS-II | **missing** |
| ProbSevere | MRMS (CIMSS) | **missing** (needs satellite + lightning + NSE) |
| Lightning density, jump, probability | MRMS (NLDN) | **missing** (no open lightning network here) |

## G. Environment from NWP

| Module | Source | radar-wow |
|---|---|---|
| Freezing level | MRMS Model_0degC_Height | **built** (HRRR; pressure levels elsewhere) |
| Surface temperature, wet-bulb temperature | MRMS Model_SurfaceTemp/WetBulbTemp | **missing** (needed for snow/rain typing) |
| 1000-500 hPa thickness ("layer thickness") | MRMS precip typing | **missing** |
| Warm-rain probability | MRMS WarmRainProbability | **missing** |
| Near-storm environment fields (isotherm heights for MESH, HCA) | WDSS-II NSE | **partial** (0 C only) |

## H. Precipitation estimation

| Module | Source | radar-wow |
|---|---|---|
| Surface precipitation type: convective / stratiform / tropical / hail / snow (PrecipFlag) | MRMS | **partial** (conv/strat inside VPR; no flag product, no tropical/snow/hail classes) |
| Tropical precipitation identifier | MRMS | **missing** (adaptive alpha is related) |
| VPR (brightband, ice region) | MRMS (Zhang & Qi 2010; Qi 2013) | **built** brightband; ice-region **missing** |
| Beam blockage (terrain) and hybrid scan | MRMS, BALTRAD beamb | **built** |
| Rain rate R(Z), R(KDP), R(A), synthetic blend, method ID | MRMS SyntheticPrecipRateID | **built** (RATE_SOURCE) |
| Drop-size-adaptive alpha | MRMS / NEXRAD Build 19 | **built** (S band) |
| Snow QPE (R(Z) for snow, S(KDP, Z)) | MRMS, research | **missing** |
| Evaporation correction | MRMS | **missing** |
| Radar-only QPE 15 min to 72 h, since 12Z | MRMS RadarOnly_QPE_* | **partial** (1 h; longer = sums, not produced) |
| Advection-corrected accumulation | MRMS | **built** |
| Accumulation quality index (RAQI) | MRMS RadarAccumulationQualityIndex | **missing** |
| Gauge QC | MRMS (Qi 2016) | **built** (basic + gross error) |
| Gauge-adjusted QPE (local bias, kriging, conditional merging) | MRMS, BALTRAD gra, RADOLAN | **built** `merging.*` |
| Gauge influence index | MRMS GaugeInflIndex | **missing** |
| Multi-sensor QPE (gauges + radar + PRISM orographic climatology + NWP QPF in gaps), Pass 1/Pass 2 | MRMS (Martinaitis 2020) | **partial** (radar + gauges only) |

## I. Hydrology and nowcasting

| Module | Source | radar-wow |
|---|---|---|
| QPE average recurrence interval, QPE-to-flash-flood-guidance ratio | MRMS FLASH | **missing** |
| Distributed hydrologic models (CREST, SAC, hydrophobic) streamflow, soil saturation | MRMS FLASH | **missing** (outside radar-wow's scope) |
| 0-1 h reflectivity / convection nowcast | MRMS ANC, pysteps | **missing** (pysteps available) |

## J. Verification and monitoring

| Module | Source | radar-wow |
|---|---|---|
| MRMS / gauge / leave-one-out verification | (radar-wow) | **built** `verify.*`, `merging.leave_one_out` |
| Radar-to-radar comparison in overlaps | OPERA/BALTRAD practice | **built** `mosaic.overlap_difference` |
| GPM spaceborne-radar matching | Warren et al. 2018 | **missing** (needs Earthdata account) |

## Summary

Counting the 74 rows above: 21 built, 13 partial and 40 missing on 28 Nov; with the OPERA and TERLS work of 29 Nov, 24 built, 14 partial and 36 missing; with hydrometeor classification (3 Dec), 25 built. radar-wow is strongest where it started, in
rain estimation (QC for rain, KDP, attenuation, melting layer, VPR, blockage, rain relations, accumulation,
gauge merging, verification) and in running the same chain on S and C band from three countries' formats. The
large missing families are the ones outside QPE: Doppler velocity (dealiasing, shear, rotation), 3-D reflectivity
mosaics and their derived storm products (composites, echo tops, VIL/MESH, isothermal reflectivity), NWP-based
precipitation typing (surface/wet-bulb temperature, thickness, snow), quality-index products, nowcasting and
hydrology.

For OPERA-like mosaics the critical path is: split-file ODIM reader -> per-radar pseudo-CAPPI / lowest-level
reflectivity -> max and quality-weighted composite on OPERA's LAEA 2 km grid -> RATE and ACRR composites -> comparison
with OPERA's own files.
