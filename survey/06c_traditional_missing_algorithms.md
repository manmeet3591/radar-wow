# 06c — Traditional (physics/statistics) algorithms missing from radar-wow

Survey date: 2026-12-04. Scope: physically or statistically based weather-radar algorithms (no ML) that radar-wow does **not** yet implement, given its current inventory (signal/noise masks, Hubbert 2009 clutter decision, Vulpiani 2012 quality map, interference spikes, despeckle, clutter hit map, KDP [Vulpiani / Giangrande / regression], attenuation [linear, ZPHI, Bringi 2001], QVP melting layer, HCA [Park 2009, Besic 2016], VPR [Zhang & Qi 2010], beam blockage [Bech 2003], adaptive alpha [Wang 2019], R(Z), R(KDP), R(A), R(Z,ZDR), synthetic blend, advection accumulation, gauge merging [MFB, Brandes, OK, CM, KED], Ryzhkov 2005 natural-target calibration, max/quality composites).

## How to read this document

- **DOI verification.** Every DOI marked **(verified)** was resolved against the Crossref REST API during this session (title, first author, year and journal matched). References with no DOI given either have none (conference preprints, technical notes), or no matching record was confirmed. None of those DOIs were guessed.
- **Open implementations.** Module and function names for Py-ART, wradlib, BALTRAD/RAVE, LROSE, UNRAVEL, PyHail, CSU_RadarTools, TINT, tobac and pysteps were checked by listing the GitHub repositories (Dec 2026). Names marked "(not checked)" come from memory.
- **Limitations and gaps** are paraphrased from the papers' own discussion and conclusion sections and from later evaluations, as far as known to the author of this survey. I did not re-read full texts in this session, so check wording before quoting any of it in a paper.

### Software references (all verified)
- Helmus & Collis 2016, Py-ART, JORS — 10.5334/jors.119 (verified). https://github.com/ARM-DOE/pyart
- Heistermann, Jacobi & Pfaff 2013, wradlib, HESS — 10.5194/hess-17-863-2013 (verified). https://github.com/wradlib/wradlib
- Michelson et al. 2018, BALTRAD, JORS — 10.5334/jors.193 (verified). https://github.com/baltrad (rave, beamb, bropo, baltrad-wrwp)
- Jackson et al. 2020, PyDDA, JORS — 10.5334/jors.264 (verified). https://github.com/openradar/PyDDA
- Dixon et al. 2026, LROSE, JORS — 10.5334/jors.630 (verified). https://github.com/NCAR/lrose-core
- Lakshmanan et al. 2007, WDSS-II, WAF — 10.1175/waf1009.1 (verified). Not open source, but it describes the MRMS algorithm lineage.

---

## 1. Doppler velocity: dealiasing, wind profiles, azimuthal shear

### 1.1 Velocity dealiasing

| Algorithm | Citation (DOI) | What it does | Inputs |
|---|---|---|---|
| Local-environment (WSR-88D legacy) | Eilts & Smith 1990, JTECH — 10.1175/1520-0426(1990)007<0118:edodvu>2.0.co;2 (verified) | Compares each gate with a local window of previously unfolded neighbours and an environmental wind (VAD/sounding), then unfolds by multiples of 2Va. | Vr, Va, optional sounding |
| 2-D/3-D dealiasing (early) | Bergen & Albers 1988, JTECH — 10.1175/1520-0426(1988)005<0305:tatdda>2.0.co;2 (verified) | Unfolds using continuity in 2-D/3-D plus a reference wind. | Vr |
| 2-D least-squares region (Jing–Wiener) | Jing & Wiener 1993, JTECH — 10.1175/1520-0426(1993)010<0798:tddodv>2.0.co;2 (verified) | Segments a sweep into regions of continuous velocity, then picks the Nyquist-interval offsets that minimise the squared velocity differences across region boundaries (global least squares). | Vr sweep |
| 4DD | James & Houze 2001, JTECH — 10.1175/1520-0426(2001)018<1674:artfdd>2.0.co;2 (verified) | Uses the previous dealiased volume (time) and the sweep above (vertical), plus a sounding/VAD to initialise. | Vr volume time series |
| 2DMPDA | Zhang & Wang 2006, JTECH — 10.1175/jtech1910.1 (verified); applied to CINRAD by He et al. 2012, WAF — 10.1175/waf-d-11-00054.1 (verified) | Multipass 2-D: finds reference radials with weak shear, then unfolds outward with progressively relaxed thresholds. No external reference needed. | Vr |
| Region-based (Py-ART) | No paper. It is a variant of Jing & Wiener: regions are built from Nyquist-interval splits and merged by minimising boundary gate differences. | Same as Jing–Wiener | Vr |
| UNRAVEL | Louf et al. 2020, JTECH — 10.1175/jtech-d-19-0020.1 (verified) | Modular, reference-free: eleven continuity modules (range, azimuth, box, 3-D with the sweep above/below), iterated with progressively relaxed thresholds. | Vr volume |
| Dual-PRF error correction | Holleman & Beekhuis 2003, JTECH — 10.1175/1520-0426(2003)20<443:aacodp>2.0.co;2 (verified); Joe & May 2003, JTECH — 10.1175/1520-0426(2003)20<429:codpve>2.0.co;2 (verified) | Detects and corrects the outliers produced when high- and low-PRF radials are unfolded wrongly in staggered/dual-PRF scans (common at C band, including Indian and European radars). | Vr, PRF per ray |
| MRMS / WSR-88D current | The WSR-88D ORPG uses the 2-D VDA (Jing–Wiener lineage) and MRMS ingests ORPG-dealiased velocity. I found no stand-alone peer-reviewed description of an "MRMS dealiasing" algorithm. | — | — |

**Operational use and open code.**
- Py-ART `pyart.correct.dealias_region_based` (region_dealias.py), `pyart.correct.dealias_fourdd` (4DD wrapper), `pyart.correct.dealias_unwrap_phase` (image phase unwrapping).
- UNRAVEL: https://github.com/vlouf/dealias (`pip install unravel`). It runs operationally in the Australian BoM network.
- LROSE `RadxDealias` app (4DD-based; directory confirmed in lrose-core apps/radar/src).
- BALTRAD `rave_dealias_quality_plugin.py` (rave/Lib).
- wradlib has no velocity dealiasing.

**Limitations and future work stated in the literature.**
- **Eilts & Smith; Bergen & Albers.** They depend on a good environmental wind. They fail with strong shear (mesocyclones, gust fronts), isolated echoes, and very low Va (< ~10 m/s).
- **Jing & Wiener.** Errors propagate whole regions when a region's boundary is noisy. Isolated regions with no neighbours stay ambiguous.
- **4DD.** It needs a correct first volume or sounding. Errors persist in time ("error memory"). It degrades with long volume-scan intervals, sparse data, and fast-evolving convection. James & Houze themselves flag the dependence on sounding quality.
- **Zhang & Wang / He et al.** Reference-radial selection fails when no radial is free of aliasing (strong typhoon or tropical-cyclone flow). He et al. report residual failures in typhoons over China, which is directly relevant to Indian cyclones.
- **UNRAVEL.** Louf et al. note it needs reasonable data coverage. Very low Nyquist velocities and dual-PRF artefacts remain hard. The authors recommend dual-PRF correction **before** dealiasing and suggest combining with a reference (e.g. NWP) for difficult cases.
- **Dual-PRF.** Holleman & Beekhuis and Joe & May both show that the correction must precede spatial dealiasing. Residual errors remain near strong shear.
- **Common gap.** There is no standard benchmark dataset or error metric across algorithms. Comparisons are case-based (Louf 2020 compares against Py-ART region and 4DD on a few cases).

### 1.2 VAD / VVP wind profiles

- **VAD.** Browning & Wexler 1968, J. Appl. Meteor. — 10.1175/1520-0450(1968)007<0105:tdokpo>2.0.co;2 (verified). Fits a Fourier series in azimuth to Vr on a ring at constant range and elevation. The result gives horizontal wind, divergence and deformation, assuming linear wind over the circle.
- **VVP.** Waldteufel & Corbin 1979, J. Appl. Meteor. — 10.1175/1520-0450(1979)018<0532:otaosd>2.0.co;2 (verified). Least-squares fit of a linear wind model over a 3-D volume sector. It is more robust to gaps than a single ring.
- **QC and verification of radar wind profiles.** Holleman 2005, JTECH — 10.1175/jtech1781.1 (verified). This is the basis of the BALTRAD/OPERA wind profile product, including bird-migration contamination (Holleman et al. 2008).
- **Code.**
  - Py-ART `pyart.retrieve.vad_browning`, `pyart.retrieve.vad_michelson` (vad.py).
  - BALTRAD `baltrad-wrwp` (operational OPERA weather radar wind profiles).
  - LROSE `Mdv2Vad`.
  - Multi-Doppler: PyDDA (3D-Var, Jackson et al. 2020).
- **Limitations.**
  - The linearity assumption breaks down in convection and at long range (large circles).
  - Requires dealiased Vr and near-uniform azimuthal coverage. In practice it is only valid in widespread precipitation or clear-air echo.
  - Biased by birds and insects (Holleman 2005; 2008).
  - The vertical-velocity/divergence terms are ill-conditioned at low elevation.
  - Future work in that literature: blend with NWP and use dual-pol bird filtering.

### 1.3 Azimuthal shear and divergence (LLSD)

- **Smith & Elmore 2004.** 22nd SLS conference preprint, so no DOI. It introduced the linear-least-squares derivative (LLSD) of Vr in azimuth and range, giving azimuthal shear and radial divergence.
- **Mahalik et al. 2019, WAF** — 10.1175/waf-d-18-0095.1 (verified). The refined LLSD now in MRMS. It specifies kernel size scaling with range, dealiasing sensitivity, and multi-radar merging of AzShear.
- **Miller, Lakshmanan & Smith 2013, WAF** — 10.1175/waf-d-12-00065.1 (verified). MRMS "rotation tracks": time-accumulated maximum AzShear.
- **Operational and code.**
  - MRMS (Smith et al. 2016, below) runs AzShear and rotation tracks.
  - No Py-ART or wradlib implementation was found (Py-ART has `pyart.retrieve.srv`, storm-relative velocity, only).
  - LROSE `MdvRadarShear` (Cartesian shear).
- **Limitations (Mahalik 2019).**
  - Strong sensitivity to residual dealiasing errors, which give spurious shear couplets.
  - Values depend on range because the beam broadens. Fixed-kernel LLSD underestimates small vortices far from the radar.
  - Noisy where data are sparse.
  - Authors call for better dealiasing upstream and for range-normalised thresholds.
  - Little tested outside US S-band; no published C-band or tropical calibration.

---

## 2. 3-D mosaicking and derived severe-weather products

### 2.1 3-D reflectivity mosaic

- **Zhang, Howard & Gourley 2005, JTECH** — 10.1175/jtech-1689.1 (verified). Polar-to-Cartesian with vertical interpolation between tilts. Single-radar grids are merged using distance-weighted (exponential range and height) blending.
- **Lakshmanan et al. 2006, WAF** — 10.1175/waf942.1 (verified). A real-time, rapidly updating heterogeneous merger (WDSS-II) using time-aware virtual volumes.
- **Mohr & Vaughan 1979, J. Appl. Meteor.** — 10.1175/1520-0450(1979)018<0661:aepfci>2.0.co;2 (verified). The classic Cartesian interpolation method, behind the NCAR REORDER/CEDRIC lineage.
- **Qi et al. 2017, JHM** — 10.1175/jhm-d-16-0197.1 (verified). The physically based 2-D "seamless hybrid scan reflectivity" mosaic for MRMS QPE.
- **Code.**
  - Py-ART `pyart.map.grid_from_radars` (multi-radar Barnes/Cressman gridding), `pyart.retrieve.create_cappi` (cappi.py), `pyart.retrieve.composite_reflectivity`.
  - wradlib `comp.py` (`compose_weighted`, `compose_ko`) and `ipol.py`.
  - BALTRAD `compositing.py`, `tiled_compositing.py`, `polar_merger.py`.
  - radar-wow already has 2-D max/quality composites, but no 3-D gridding with vertical interpolation or time synchronisation.
- **Limitations.**
  - Zhang 2005 lists: vertical interpolation artefacts between widely spaced tilts (VCP gaps), and bright-band and blockage contamination propagating into the mosaic.
  - Asynchronous radar volumes are not advected to a common time (Lakshmanan 2006 tackles this partly).
  - Inter-radar calibration differences show up as seams.
  - Later MRMS work (Qi 2017) moved to physically based (VPR/QPE-aware) weighting because pure distance weighting is not optimal.

### 2.2 MRMS severe-weather products

- **Smith et al. 2016, BAMS** — 10.1175/bams-d-14-00173.1 (verified). Describes the MRMS severe suite: composite reflectivity, echo tops (18/30/50/60 dBZ), VIL and VIL density, isothermal reflectivity (−10 °C, −20 °C, 0 °C height), SHI/POSH/MESH and MESH tracks, low-level and mid-level AzShear, rotation tracks, and lightning-probability inputs.
- **Gaps stated by Smith et al.** Products are tuned for S-band WSR-88D and CONUS climatology. There is no dual-pol hail size in the IOC, products depend on RAP model temperature, and quality degrades in data-sparse areas and at long range.

### 2.3 Echo tops, VIL, VIL density

- **VIL.** Greene & Clark 1972, MWR — 10.1175/1520-0493(1972)100<0548:vilwna>2.3.co;2 (verified). Vertical integration of liquid water content from M = 3.44e-3 Z^(4/7).
- **VIL density.** Amburn & Wolf 1997, WAF — 10.1175/1520-0434(1997)012<0473:vdaahi>2.0.co;2 (verified). VIL divided by echo-top height, used as a hail indicator.
- **Echo tops.** Usually defined as the highest height above an X-dBZ threshold. The MRMS version interpolates between tilts to remove the stair-step artefact of top-tilt sampling (Smith et al. 2016). No separate definitive paper was confirmed.
- **Code.** pyhail `pyhail` (https://github.com/joshua-wx/PyHail) includes MESH and HSDA; its VIL function was not checked. Py-ART has no VIL or echo-top function in `retrieve` (listing checked).
- **Limitations.**
  - VIL saturates with hail contamination (Z capped at 55–56 dBZ by convention).
  - Echo tops are biased high by beam broadening and low by the top-tilt gap ("cone of silence").
  - VIL density thresholds depend on season and climate (Amburn & Wolf).
  - Tropical warm-rain storms with low tops but high VIL give a different signal from mid-latitude hail storms.

### 2.4 SHI / POSH / MESH

- **Witt et al. 1998, WAF** — 10.1175/1520-0434(1998)013<0286:aehdaf>2.0.co;2 (verified). The Hail Detection Algorithm. SHI is the temperature-weighted vertical integral of hail kinetic energy flux between the 40 and 50 dBZ reflectivity bounds above the freezing level. POSH comes from SHI and a warning threshold that depends on freezing level. MESH = 2.54 SHI^0.5.
- **Murillo & Homeyer 2019, JAMC** — 10.1175/jamc-d-18-0247.1 (verified). Recalibrated MESH (new 75th/95th percentile fits) and evaluated dual-pol and MESH thresholds against a large set of reports from GridRad.
- **Cintineo et al. 2012, WAF** — 10.1175/waf-d-11-00151.1 (verified) and **Wendt & Jirak 2021, WAF** — 10.1175/waf-d-20-0158.1 (verified). MESH climatology evaluations.
- **Dual-pol hail size (HSDA).** Ryzhkov et al. 2013 Part II, JAMC — 10.1175/jamc-d-13-074.1 (verified). Ortega et al. 2016 Part III, JAMC — 10.1175/jamc-d-15-0203.1 (verified).
- **Code.** PyHail (MESH, HSDA, by Soderholm, BoM). LROSE TITAN computes hail metrics (not checked).
- **Limitations.**
  - Witt et al. note that MESH was fitted to 147 hail reports in a limited area.
  - Murillo & Homeyer show the original MESH under-predicts severe hail. Thresholds depend on region.
  - SHI depends strongly on the model 0 °C and −20 °C heights. With a ~5 km freezing level, as in India, the integration depth shrinks and the calibration is untested.
  - At C band, attenuation and resonance effects alter Z in hail cores (Kaltenboeck & Ryzhkov 2013, Atmos. Res. — 10.1016/j.atmosres.2012.05.013, verified).
  - Ortega 2016 states HSDA was validated only at S band.

### 2.5 Isothermal reflectivity
Reflectivity at the height of model isotherms (−10 °C, −20 °C), given in Smith et al. 2016. It is trivial once a 3-D grid and model temperature are available. Its limitation is the dependence on NWP temperature and vertical interpolation.

### 2.6 Storm cell identification and tracking

- **SCIT.** Johnson et al. 1998, WAF — 10.1175/1520-0434(1998)013<0263:tsciat>2.0.co;2 (verified).
  - Method: 1-D segments with multiple Z thresholds, then 2-D components per tilt, then 3-D cells. Tracking is by first-guess extrapolation and nearest-centroid matching.
  - Limitations: cell merges and splits are handled poorly, and cluster storms or MCSs over-segment. The authors note thresholds were tuned for US storms.
- **TITAN.** Dixon & Wiener 1993, JTECH — 10.1175/1520-0426(1993)010<0785:ttitaa>2.0.co;2 (verified).
  - Method: 3-D threshold objects tracked by combinatorial optimisation (minimising centroid displacement and volume change), with explicit merge/split handling.
  - Open code: LROSE TITAN, and Python TINT (https://github.com/openradar/TINT).
  - Limitations: a single reflectivity threshold, and sensitivity to scan-time changes and threshold choice.
- **Segmotion / w2segmotion.** Lakshmanan, Hondl & Rabin 2009, JTECH — 10.1175/2008jtecha1153.1 (verified).
  - Method: multiscale enhanced watershed clustering plus cross-correlation motion of the clusters.
  - Evaluation: Lakshmanan & Smith 2010, WAF — 10.1175/2009waf2222330.1 (verified), an objective metric framework for tracking (duration, linearity, mismatch).
- **Field-motion precursors.** Rinehart & Garvey 1978 TREC, Nature — 10.1038/273287a0 (verified). Tuttle & Foote 1990, JTECH — 10.1175/1520-0426(1990)007<0218:dotbla>2.0.co;2 (verified).
- **Other open code.** tobac (https://github.com/tobac-project/tobac), pysteps (optical flow and advection).
- **Gaps across the literature.**
  - No consensus on how to handle merges and splits.
  - Thresholds do not transfer between climates; Lakshmanan & Smith 2010 call for objective tuning.
  - Tracking MCS-scale and embedded convection together remains open (Haberlie & Ashley 2018, JAMC — 10.1175/jamc-d-17-0294.1, verified).

---

## 3. Precipitation type and snow

### 3.1 MRMS surface precipitation flag

- **Zhang et al. 2016, BAMS** — 10.1175/bams-d-14-00174.1 (verified); predecessor Zhang et al. 2011 BAMS (NMQ) — 10.1175/2011bams-d-11-00047.1 (verified).
- **Method.** A decision tree on the hybrid-scan reflectivity, bright-band presence, and RAP surface temperature, wet-bulb temperature and freezing level. It assigns warm stratiform, cool stratiform, convective, tropical stratiform/convective (Grams et al. 2014), hail and snow, and each class gets its own Z–R.
- **Limitations stated.**
  - Misclassification at transitions such as the rain/snow line and freezing rain.
  - Over-reliance on model thermodynamics.
  - Single-pol logic; the authors list dual-pol integration as future work.
  - Gauge undercatch in snow contaminates evaluation (Martinaitis et al. 2015, JHM — 10.1175/jhm-d-15-0020.1, verified).

### 3.2 Surface precipitation type with model temperature or wet-bulb

- **Schuur et al. 2012, JAMC** — 10.1175/jamc-d-11-091.1 (verified). Combines the RUC thermodynamic background classification with polarimetric HCA output (refreezing and melting layers) to classify surface type (rain, freezing rain, ice pellets, snow, wet snow).
- **Reeves et al. 2014, WAF** — 10.1175/waf-d-14-00007.1 (verified). Uncertainty of p-type from model profiles. Elmore et al. 2014 (mPING, BAMS — 10.1175/bams-d-13-00014.1, verified) provides crowd-sourced ground truth.
- **Limitations.**
  - Small temperature errors (~1 °C) flip the class.
  - Radar-only signatures aloft do not map uniquely to the surface type.
  - Verification data are sparse.
- **Relevance to India.** Low for the plains. It matters in the Himalaya (snow and rain transition) and in the western disturbance season.

### 3.3 Snow QPE: S(Z), S(KDP, Z)

- **Bukovčić et al. 2018, JAMC** — 10.1175/jamc-d-17-0090.1 (verified). Disdrometer-derived relations S(KDP, Z) and IWC(KDP, Z) that are much less sensitive to snow density and particle size distribution than S(Z).
- **Bukovčić et al. 2020, JAMC** — 10.1175/jamc-d-19-0140.1 (verified). Radar verification of these relations, with S(KDP, Z) outperforming S(Z).
- **Code.** None found in Py-ART or wradlib. CSU_RadarTools has `csu_fhc_winter.py` (winter HCA) and `csu_liquid_ice_mass.py`.
- **Limitations (authors).**
  - Needs reliable KDP in snow, where KDP is small (< 0.1–0.2 °/km at S band). The method is noisy at S band and better at C and X band.
  - Aggregate shape and orientation assumptions.
  - Riming and wet snow break the relations.
  - Validation was limited to a handful of storms in Oklahoma and Colorado.

### 3.4 VPR in the ice region and below the bright band

- **Zhang & Qi 2010** (already implemented): JHM — 10.1175/2010jhm1201.1 (verified).
- **Qi et al. 2013, JHM** — 10.1175/jhm-d-13-040.1 (verified). Correction for low and partially observed bright bands, extending the VPR model to where the beam overshoots the bright band and samples only ice.
- **Zhang et al. 2012, JHM** — 10.1175/jhm-d-11-0145.1 (verified). Cool-season QPE in complex terrain (California), using ice-region VPR slopes. It also introduced the RQI (see §4).
- **Kitchen, Brown & Davies 1994, QJRMS** — 10.1002/qj.49712051906 (verified). The Met Office idealised-profile VPR, covering bright band, range and orographic growth.
- **Limitations.**
  - The ice-region slope varies by event. A single profile per radar cannot represent mixed convective and stratiform scenes (Qi 2013).
  - Fails where the beam is entirely above the melting layer, because no low-level information is left (Kitchen 1994).
  - With a 5 km freezing level, ice-region VPR matters only at long range (> ~150–200 km). The bright band near 4.5–5 km at C band is the dominant effect.

---

## 4. Quality indices

| Index | Citation (DOI) | Construction | Code |
|---|---|---|---|
| MRMS RQI | Zhang et al. 2012 JHM — 10.1175/jhm-d-11-0145.1 (verified); Zhang 2011 BAMS (above) | RQI = RQI_beam-height (beam axis relative to freezing level / bright band) × RQI_blockage. A 0–1 map used to weight mosaic and gauge merging and to mask QPE. | Not open |
| BALTRAD QI-total | Michelson et al. 2018 JORS (above); based on Szturc, Ośródka & Jurczyk, Met. Apps — 10.1002/met.230 (verified; online 2010) | Combines component QIs (distance, height, beam blockage, attenuation/PIA, spikes, dealiasing, Z-difference) as weighted sum, minimum or multiplicative. | `rave_qitotal_quality_plugin.py`, `qitotal_options.py`, plus component plugins (`rave_distance_quality_plugin`, `rave_height_quality_plugin`, `rave_pia_quality_plugin`, `rave_zdiff_quality_plugin`, `rave_radvol_quality_plugin`, `beamb`) |
| OPERA quality index | Einfalt et al. 2010, ASL — 10.1002/asl.271 (verified); Saltikoff et al. 2019 OPERA, Atmosphere — 10.3390/atmos10060320 (verified) | Review showing European QIs are inconsistent ("tower of Babel"). OPERA ODYSSEY composites carry a QI field built from BALTRAD-style components. | ODYSSEY not open; BALTRAD components open |
| Quality-based compositing | Jurczyk et al. 2020, Met. Apps — 10.1002/met.1812 (verified) | Compositing driven by the QI and accumulation with QI propagation (Polish POLRAD/RADVOL-QC). | RADVOL-QC (BALTRAD `bropo`, `radvol`) |
| Accumulation quality | Szturc et al. (as above), Jurczyk et al. | QI of an accumulation combines the instantaneous QIs and temporal sampling (advection gaps). | — |

**Gaps stated.**
- Einfalt et al. 2010 point out that QIs are not comparable between institutes and mostly heuristic. They call for QIs expressed as **quantitative uncertainty** (e.g. an error variance in mm/h) rather than unitless 0–1 scores.
- Zhang 2016 notes RQI ignores DSD and Z–R uncertainty and calibration.
- No QI is validated end-to-end against gauges in the tropics.

radar-wow already has a Vulpiani 2012 quality map and quality composites. What is missing is (i) the RQI beam-height × blockage formulation tied to the melting layer, (ii) a component-QI registry with QI-total combination rules, and (iii) QI propagation through accumulation and merging.

---

## 5. Calibration: ZDR, Z, pointing, cross-platform

### 5.1 ZDR calibration with vertical-pointing (birdbath) scans
- **Gorgucci, Scarchilli & Chandrasekar 1999, IEEE TGRS** — 10.1109/36.739161 (verified). Introduced calibrating ZDR in light rain observed at vertical incidence, where ZDR should be 0 dB.
- **Frech, Hagen & Mammen 2017, JTECH** — 10.1175/jtech-d-16-0076.1 (verified). Operational DWD absolute calibration monitoring, combining birdbath scans, the sun and an internal reference.
- **Frech et al. 2020, AMT** — 10.5194/amt-13-1051-2020 (verified). Network-wide ZDR monitoring from birdbath scans plus sun. Reaches about 0.1 dB.
- **Limitations.**
  - Requires a vertical-pointing scan in the VCP. Many networks, including most IMD DWRs, do not run one.
  - Contaminated by the near-field and by melting-layer and hydrometeor fall-speed effects.
  - Frech 2020 reports azimuth-dependent ZDR offsets and a ZDR dependence on temperature (radome and receiver) that birdbath scans alone cannot resolve.

### 5.2 Sun-based monitoring
- **Huuskonen & Holleman 2007, JTECH** — 10.1175/jtech1978.1 (verified). Antenna pointing from sun hits in operational scans.
- **Holleman, Huuskonen, Kurri & Beekhuis 2010, JTECH.** Receiver chain monitoring — 10.1175/2009jtecha1213.1 (verified). ZDR from the sun — 10.1175/2010jtecha1381.1 (verified).
- **Altube et al. 2015, JTECH** — 10.1175/jtech-d-14-00116.1 (verified). Adapted the method for mid-range radars.
- **Code.**
  - BALTRAD `rave_pgf_scansun_plugin.py` and `rave_scansun_quality_plugin.py` (SCANSUN, used operationally in OPERA).
  - LROSE `SunCal`.
- **Limitations.**
  - The sun gives receiver ZDR only. Transmitter differential gain is not covered.
  - Needs many sun hits, so it is seasonal and latitude-dependent.
  - Refraction model at low elevation (Holleman & Huuskonen 2013, Radio Sci. — 10.1002/rds.20030, verified).

### 5.3 Other ZDR references
- **Bragg scatter.** Richardson et al. 2017 Parts I & II, JTECH — 10.1175/jtech-d-16-0030.1 and 10.1175/jtech-d-16-0031.1 (both verified). Operational on the WSR-88D. Limitations: Bragg scatter is detectable mainly at S band in a humid boundary layer, and is rare at C band.
- **Rain/dry-snow statistics.** Ryzhkov 2005 is already implemented.
- **Crosspolar power method.** Hubbert, Bringi & Brunkow 2003, JTECH — 10.1175/1520-0426(2003)20<696:sotpcm>2.0.co;2 (verified).

### 5.4 Self-consistency (Z calibration) at C/X band
- **Scarchilli et al. 1996, IEEE TGRS** — 10.1109/36.481887 (verified).
- **Gorgucci et al. 1999** (above).
- **Gourley, Illingworth & Tabary 2009, JTECH** — 10.1175/2008jtecha1152.1 (verified). Z calibration from the Z–ZDR–KDP redundancy at C band (Météo-France Trappes), restricted to light-to-moderate rain with ZDR < 1.5 dB and attenuation corrected.
- **Gorgucci et al. 2006, JTECH** — 10.1175/jtech1950.1 (verified). The X-band version.
- **Limitations.**
  - Sensitive to the assumed DSD and raindrop shape model.
  - Requires accurate ZDR calibration first, so the order of steps matters.
  - At C band, differential attenuation and resonance must be handled. Tabary et al. 2009 report unusually high differential attenuation at C band: JAMC — 10.1175/2009jamc2039.1 (verified).
  - About 1 dB accuracy.
  - Tropical DSDs with high concentrations of small drops shift the consistency curve.

### 5.5 Radar-to-radar, spaceborne and clutter-based
- **SR-GR volume matching.** Bolen & Chandrasekar 2003, JTECH — 10.1175/1520-0426(2003)20<647:mfaacs>2.0.co;2 (verified). Schwaller & Morris 2011, JTECH — 10.1175/2010jtecha1403.1 (verified); this is the NASA GPM GV VN methodology.
- **Warren et al. 2018, JTECH** — 10.1175/jtech-d-17-0128.1 (verified). Calibration of Australian ground radars against TRMM/GPM, with frequency conversion between Ku and S/C band and quality filters.
- **Louf et al. 2019, JTECH** — 10.1175/jtech-d-18-0007.1 (verified). Combines SR-GR matching with the clutter-based **RCA** for continuous monitoring.
  - RCA origin: Silberstein et al. 2008, JTECH — 10.1175/2008jtecha1063.1 (verified).
  - Generalised RCA: Wolff et al. 2015, JTECH — 10.1175/jtech-d-13-00185.1 (verified).
- **Protat et al. 2022, AMT** — 10.5194/amt-15-915-2022 (verified). Three-way checks between ground, ship and spaceborne radars.
- **Louf et al. 2023, JTECH** — 10.1175/jtech-d-22-0118.1 (verified). Real-time network calibration and pointing monitoring.
- **Crisologo et al. 2018** — AMT discussion paper 10.5194/amt-2018-101 (verified). Quality filters for SR-GR comparison; implemented in wradlib (wradlib GPM matching notebooks, not checked).
- **Code.** wradlib (GPM/TRMM matching examples), the NASA GPM GV VN (not open in Python), and BoM `pyodim`/calibration tools (not checked).
- **Limitations.**
  - Sampling mismatch: sparse overpasses, time offset, and beam geometry.
  - DPR attenuation correction errors in heavy convection, which matters for Indian monsoon convection.
  - Ku-to-S/C conversion uncertainty above the melting layer.
  - Warren 2018 recommend restricting to stratiform ice above the bright band.
  - RCA needs stable clutter and changes with anomalous propagation and wet radomes.

---

## 6. QPE-specific topics

### 6.1 Evaporation below cloud
- **Li & Srivastava 2001, J. Appl. Meteor.** — 10.1175/1520-0450(2001)040<1607:aasfre>2.0.co;2 (verified). Analytical solution for raindrop evaporation with application to radar rainfall below the beam.
- **Kumjian & Ryzhkov 2010, JAMC** — 10.1175/2010jamc2243.1 (verified). Polarimetric signature of evaporation: ZDR increases and Z decreases toward the ground.
- **Dai et al. 2019, WRR** — 10.1029/2019wr025517 (verified). WRF-based correction of drift and evaporation in radar–gauge mismatch.
- **Operational and code.** No operational network applies an explicit evaporation correction in QPE, as far as found. None in Py-ART or wradlib.
- **Gaps.**
  - Needs the humidity profile below the beam (NWP) and a DSD assumption.
  - Kumjian & Ryzhkov note that size sorting and collisions confound the signature.
  - Highly relevant to pre-monsoon India and NW India, where the boundary layer is dry and deep and virga is common.

### 6.2 Tropical / warm-rain detection
- **Grams, Zhang & Elmore 2014, JHM** — 10.1175/jhm-d-13-042.1 (verified). The MRMS "tropical" flag. It uses near-storm environment variables (freezing level, precipitable water, low-level lapse rate) and the reflectivity profile (a compact vertical profile with steep decrease above the freezing level) to switch to the Rosenfeld tropical Z–R.
- **Yuter & Houze 1997, J. Appl. Meteor.** — 10.1175/1520-0450(1997)036<0847:morsdo>2.0.co;2 (verified). Warm-pool DSDs and the variability of Z–R.
- **Limitations (Grams 2014).**
  - Thresholds were derived from US cases.
  - False alarms in continental deep convection with high precipitable water.
  - Binary switching causes discontinuities.
  - The authors suggest probabilistic or blended approaches and dual-pol (ZDR–Z) signatures of warm rain as future work.
- **Relevance.** Direct for Indian monsoon radars, especially the Western Ghats warm-rain orographic regime, where the Z–R differs strongly from Marshall–Palmer.

### 6.3 Orographic enhancement below the beam
- **Kitchen et al. 1994** (above). Includes seeder–feeder orographic growth in the VPR.
- **Qi et al. 2014, JHM** — 10.1175/jhm-d-13-0131.1 (verified). Profiler-based correction of low-level growth below the beam in California.
- **Zhang et al. 2014, JHM** — 10.1175/jhm-d-13-0163.1 (verified). Merges radar QPE with gauges and the PRISM orographic climatology (Mountain Mapper).
- **Purdy et al. 2005, Met. Apps** — 10.1017/s1350482705001672 (verified). Radar evidence of seeder–feeder enhancement.
- **Wilson & Barros 2014, JAS** — 10.1175/jas-d-13-0228.1 (verified). Low-level warm-rain enhancement in the Appalachians that radar misses.
- **Gaps.**
  - Low-level enhancement occurs under the lowest unblocked beam and is invisible to the radar.
  - Corrections need a climatology or NWP and are terrain-specific.
  - Wilson & Barros explicitly show the radar under-estimates warm orographic rain. This is the Western Ghats problem.

### 6.4 Convective/stratiform separation
- **Steiner, Houze & Yuter 1995, J. Appl. Meteor.** — 10.1175/1520-0450(1995)034<1978:ccotds>2.0.co;2 (verified). Peakedness relative to the background reflectivity, plus an intensity threshold, on a Cartesian CAPPI.
- **Yuter et al. 2005, J. Appl. Meteor. (KWAJEX)** — 10.1175/jam2206.1 (verified). Modified Steiner with a tunable cosine background function. Basis of Py-ART `conv_strat_yuter`.
- **Powell, Houze & Brodzik 2016, JTECH** — 10.1175/jtech-d-15-0135.1 (verified). Polar-coordinate version with an added "isolated/transition/weak echo" class, to reduce over-classification of stratiform as convective.
- **Qi, Zhang & Zhang 2013, QJRMS** — 10.1002/qj.2095 (verified). MRMS real-time segregation in native coordinates using VIL and vertical structure.
- **Code.** Py-ART `pyart.retrieve.steiner_conv_strat`, `conv_strat_yuter`, `conv_strat_raut` (wavelet), `feature_detection` (echo_class.py). CSU_RadarTools has none.
- **Limitations.**
  - Steiner 1995 thresholds were tuned for Darwin; results depend on grid resolution and range (beam broadening smooths peakedness).
  - Powell 2016 note that bright-band peaks are misclassified as convective.
  - Transitions are ambiguous.
  - No polarimetric information is used (later work adds it).

### 6.5 KDP in hail and backscatter phase (δ) removal
- **Hubbert & Bringi 1995, JTECH** — 10.1175/1520-0426(1995)012<0643:aiftft>2.0.co;2 (verified). Iterative FIR filtering of ΦDP that removes δ bumps.
- **Otto & Russchenberg 2011, IEEE GRSL** — 10.1109/lgrs.2011.2145354 (verified). Joint estimation of KDP and δ.
- **Trömel et al. 2013, JAMC** — 10.1175/jamc-d-13-0124.1 (verified). δ estimation and variability at X/C band.
- **Schneebeli et al. 2014, IEEE TGRS** — 10.1109/tgrs.2013.2287017 (verified). Ensemble Kalman-filter KDP, robust to δ.
- **Ryzhkov et al. 2013** (hail). KDP is near zero in large dry hail, while melting hail at C band produces strong δ and A/ADP.
- **C-band hail attenuation.**
  - Gu et al. 2011, JAMC — 10.1175/2010jamc2258.1 (verified). Polarimetric attenuation correction in heavy rain and hail at C band, with a hot-spot-adaptive α.
  - Borowska et al. 2011, JAMC — 10.1175/2010jamc2465.1 (verified). Attenuation in melting hail at C band.
- **Code.** Py-ART `pyart.correct.phase_proc_lp` (LP ΦDP), `pyart.retrieve.kdp_schneebeli`, `kdp_vulpiani`, `kdp_maesaka` (kdp_proc.py). CSU_RadarTools `csu_kdp.py` (FIR, Hubbert-style).
- **Gaps.**
  - δ grows strongly at C band in the 5.5–7 mm resonance band; Trömel 2013 show δ up to several degrees.
  - Most KDP methods assume δ is negligible outside the melting layer, which fails in monsoon convection with large drops.
  - Gu 2011 show that standard ZPHI and α break down in hail cores and require hot-spot detection.

### 6.6 Bright band at C/X band
- **Melting layer detection.** Giangrande, Krause & Ryzhkov 2008, JAMC — 10.1175/2007jamc1634.1 (verified). Ryzhkov & Krause 2022, JTECH — 10.1175/jtech-d-21-0130.1 (verified).
- **Kalogiros et al. 2013, JAMC** — 10.1175/jamc-d-12-0140.1 (verified). Apparent-VPR correction of polarimetric Z and rainfall at X band, including the bright band.
- **Trömel et al. 2014, JAMC** — 10.1175/jamc-d-14-0050.1 (verified). δ in the melting layer.
- **Gaps.**
  - At C and X band, attenuation and differential attenuation *within* the melting layer are not corrected by rain-only ZPHI.
  - Large δ in the melting layer contaminates ΦDP and therefore KDP and attenuation correction downstream.
  - The bright-band peak is weaker or stronger than at S band depending on particle size.
  - radar-wow already has QVP-based melting-layer detection. What is missing is ML attenuation and δ handling, and a per-ray ML (Giangrande 2008 style) rather than per-volume.

### 6.7 X-band networks and attenuation (CASA)
- **Chandrasekar & Lim 2008, JTECH** — 10.1175/2008jtecha1008.1 (verified). Network-based reflectivity retrieval that solves the attenuation integral equation jointly over overlapping X-band radars.
- **Lim & Chandrasekar et al. 2011, JTECH** — 10.1175/2010jtecha1441.1 (verified). Real-time implementation in the CASA IP1 testbed.
- **Junyent et al. 2010, JTECH** — 10.1175/2009jtecha1296.1 (verified). The CASA IP1 system.
- **Park et al. 2005 Part II, JTECH** — 10.1175/jtech1804.1 (verified). X-band Z and ZDR attenuation correction evaluation.
- **Gorgucci et al. 2006** (above). Self-consistency correction at X band.
- **Kalogiros et al. 2014, IEEE TGRS** — 10.1109/tgrs.2013.2250979 (verified). Rain-path attenuation correction at X band.
- **Anagnostou et al. 2004, JHM** — 10.1175/1525-7541(2004)005<0110:hrefxp>2.0.co;2 (verified).
- **Matrosov et al. 2002, J. Appl. Meteor.** — 10.1175/1520-0450(2002)041<0941:xbprmo>2.0.co;2 (verified).
- **Gaps.**
  - Total signal extinction behind intense cores; network redundancy is the only remedy (Chandrasekar & Lim 2008).
  - Inter-radar calibration and time synchronisation are required.
  - Wet-radome attenuation is unaccounted for.
  - Relevance to India: ISRO/IMD X-band radars in the Himalaya (e.g. J&K, Uttarakhand, HP), where a network approach and radome correction would matter.

### 6.8 Quasi-vertical and columnar vertical profiles
- **QVP.** Ryzhkov et al. 2016, JTECH — 10.1175/jtech-d-15-0020.1 (verified). Azimuthal averaging of a high-elevation PPI gives a time–height display. Used for ML, DGZ and microphysical process studies.
- **CVP.** Murphy et al. 2020, JTECH — 10.1175/jtech-d-20-0011.1 (verified). Averaging within a fixed column (azimuth and range sector) across all elevations, for comparison with aircraft and other point measurements. Extended to a path-following pCVP by Bukovčić et al. 2026 AMT — 10.5194/amt-19-775-2026 (verified).
- **Code.** Py-ART `pyart.retrieve.quasi_vertical_profile`, `compute_qvp`, `compute_rqvp` (range-defined QVP), `compute_evp`, `compute_svp`, `compute_vp`, `compute_ts_along_coord` (qvp.py).
- **Limitations.**
  - QVP assumes horizontal homogeneity, which fails in convection, so it is mainly a stratiform tool.
  - The height of a QVP bin mixes ranges.
  - CVP depends on the column size and suffers from beam broadening at long range.
  - Murphy et al. call for automation of column placement and better combination of elevations.
  - radar-wow uses QVP internally for ML detection but does not expose QVP, RD-QVP or CVP as products.

---

## (a) Prioritised build list for radar-wow

The list is ordered by value for a generic library first, then by Indian-monsoon fit (tropical convection, ~5 km freezing level, Western Ghats and Himalaya terrain, C-band attenuation, miscalibrated ZDR, sparse gauges). Each tier depends only on earlier tiers or on existing modules.

**Tier 1 — foundations other modules depend on (build first)**
1. **Dual-PRF error correction, then velocity dealiasing.**
   - What: Holleman & Beekhuis 2003 / Joe & May 2003, followed by a reference-free multipass or UNRAVEL-style continuity dealiaser, with an optional reference (VAD/NWP) mode in the spirit of 4DD.
   - Why: IMD C-band DWRs use dual-PRF, and cyclones defeat single-reference schemes. Everything Doppler (VAD, AzShear, advection QC) needs it.
2. **ZDR calibration toolbox.**
   - What: (i) a SCANSUN-style sun-hit extraction from operational PPIs (Huuskonen & Holleman 2007; Holleman 2010), (ii) birdbath processing where vertical scans exist (Gorgucci 1999; Frech 2017/2020), (iii) a statistical bias estimate from light rain and dry aggregates, extending the existing Ryzhkov 2005 module, and (iv) a time-series bias tracker. Bragg scatter is low priority at C band.
   - Why: miscalibrated ZDR is the stated Indian problem, and R(Z,ZDR), HCA and self-consistency all need it.
3. **Z self-consistency calibration at C band** (Gourley et al. 2009; Gorgucci 2006 for X band), run strictly *after* ZDR calibration and attenuation correction.
4. **Clutter-based RCA monitoring** (Silberstein 2008; Wolff 2015; Louf 2019). It is cheap, continuous, and needs no external data. Uses the existing clutter hit map.
5. **3-D gridding and mosaic** (Zhang et al. 2005; Lakshmanan 2006 time alignment). This is the prerequisite for echo tops, VIL, MESH, Steiner classification and CAPPI.

**Tier 2 — QPE quality for monsoon conditions**
6. **Convective/stratiform separation.** Steiner 1995 and Yuter 2005 on the grid, Powell 2016 in polar coordinates. Feeds per-class R(Z) and VPR, which currently has no regime switch.
7. **Tropical / warm-rain flag** (Grams et al. 2014), extended with dual-pol warm-rain signatures (high ZDR–Z consistency with small-drop DSDs). Selects a tropical Z–R or R(KDP) blend. Critical for the Western Ghats.
8. **RQI (beam height × blockage, relative to the melting layer) and a QI-total registry** (Zhang 2012/2016; BALTRAD QI-total; Szturc et al.), propagated through accumulation and gauge merging. Sparse gauges make a radar-side uncertainty indispensable.
9. **Melting-layer-aware C-band attenuation.**
   - What: hot-spot / hail-adaptive α (Gu et al. 2011); δ removal by a Hubbert–Bringi iterative filter or Kalman filter (Hubbert & Bringi 1995; Schneebeli 2014; Trömel 2013); per-ray ML (Giangrande 2008).
   - Why: extends the existing ZPHI and Bringi modules, which assume rain-only paths.
10. **SR-GR (GPM DPR) volume-matching calibration** (Bolen & Chandrasekar 2003; Schwaller & Morris 2011; Warren 2018). This is the only absolute reference available for the whole Indian network.
11. **Orographic low-level enhancement correction** (Kitchen 1994 VPR growth term; Zhang 2014 climatology-assisted merging). Use a precipitation climatology such as IMD gridded data or IMERG in place of PRISM.

**Tier 3 — products and diagnostics**
12. **Severe suite on the 3-D grid.** Echo tops with interpolation, VIL, VIL density, isothermal Z, SHI/POSH/MESH (Witt 1998 plus the Murillo & Homeyer 2019 recalibration as a selectable fit), and a C-band HSDA-like dual-pol hail size (Ortega 2016) behind an "experimental" flag.
13. **Storm cell identification and tracking.** TITAN-style threshold objects with a merge/split graph (Dixon & Wiener 1993), multiscale watershed (Lakshmanan 2009), and the Lakshmanan & Smith 2010 objective scores built in.
14. **VAD/VVP wind profiles with QC** (Browning & Wexler 1968; Waldteufel & Corbin 1979; Holleman 2005). These also give the reference wind for dealiasing.
15. **AzShear and divergence via LLSD** (Mahalik 2019), with range-dependent kernels and rotation tracks (Miller 2013).
16. **Public QVP, RD-QVP and CVP products** (Ryzhkov 2016; Murphy 2020). These are mostly a re-exposure of existing internals.
17. **Evaporation-below-beam correction** (Li & Srivastava 2001, using NWP humidity), flagged experimental. Relevant to pre-monsoon NW India.
18. **Snow:** S(Z) and S(KDP,Z) (Bukovčić 2018/2020), a surface p-type decision tree with wet-bulb temperature (Schuur 2012), and ice-region VPR (Qi 2013). Himalaya-only, so last.
19. **X-band network attenuation** (Chandrasekar & Lim 2008), only when multi-radar X-band overlap exists (Himalayan X-band clusters).

---

## (b) Research gaps radar-wow could address

1. **A dealiasing benchmark with an error metric.** UNRAVEL (Louf 2020), 4DD (James & Houze 2001) and 2DMPDA (Zhang & Wang 2006; He 2012) are compared only on a few cases, and cyclone and low-Nyquist failures are reported but not quantified. radar-wow could release a labelled benchmark (synthetic aliasing of dealiased or NWP-simulated Vr plus dual-PRF artefacts) with a single unified API across algorithms.
2. **Dual-PRF plus dealiasing order and coupling in tropical cyclones.** Holleman & Beekhuis 2003 and Joe & May 2003 show that dual-PRF errors must be removed before spatial dealiasing. He et al. 2012 report typhoon failures. A joint dual-PRF and continuity solver evaluated on Bay of Bengal and Arabian Sea cyclones is open.
3. **ZDR calibration without birdbath scans.** Frech et al. 2020 show that birdbath scans are needed for 0.1 dB accuracy and that offsets vary with azimuth and temperature. Most Indian radars have no vertical scan. Combining sun hits (Holleman 2010), light-rain/dry-aggregate statistics (Ryzhkov 2005) and C-band self-consistency (Gourley 2009) in a Bayesian time-series estimator, and quantifying the achievable accuracy, is a stated open need.
4. **Self-consistency calibration under tropical DSDs.** Gourley et al. 2009 and Scarchilli 1996 depend on an assumed DSD and drop shape. Yuter & Houze 1997 show that warm-pool DSDs differ. Regime-dependent (warm-rain vs continental) consistency curves at C band, validated with GPM (Warren 2018), are a gap.
5. **Quantitative, transferable quality indices.** Einfalt et al. 2010 call for QIs that are not mutually comparable to be replaced by quantitative error measures. Zhang 2016 note RQI ignores DSD and calibration errors. radar-wow could define a QI expressed as an error variance (mm/h), calibrated against gauges or GPM and propagated through accumulation and merging (Szturc et al.; Jurczyk 2020).
6. **Tropical/warm-rain identification with dual-pol.** Grams et al. 2014 use environmental thresholds tuned to the US and suggest probabilistic and dual-pol extensions. A continuous warm-rain probability from Z–ZDR–KDP plus a VPR shape blend for Z–R, tested on Western Ghats orographic rain, addresses this directly.
7. **Orographic warm-rain enhancement below the beam.** Wilson & Barros 2014 and Purdy et al. 2005 show that the radar misses low-level enhancement. Kitchen 1994 and Qi 2014 correct it with profilers or climatology. A terrain-and-flow-aware correction (upslope moisture flux from NWP) for the Western Ghats and Himalaya foothills, evaluated with sparse gauges, is unaddressed.
8. **Hail metrics with high freezing levels and at C band.** SHI/MESH (Witt 1998; Murillo & Homeyer 2019) were calibrated in the US with freezing levels of about 3–4 km. HSDA was validated only at S band (Ortega 2016). C-band hail signatures differ (Kaltenboeck & Ryzhkov 2013; Borowska 2011). Recalibrating MESH and POSH for a ~5 km freezing level and C band (pre-monsoon NE and E India hail) is open.
9. **Melting-layer attenuation and δ at C band.** Trömel 2013/2014 document large δ in the melting layer and in resonance-size rain, and Gu 2011 and Tabary 2009 show unusual differential attenuation at C band. A unified ΦDP decomposition (propagation, δ, melting-layer attenuation) that keeps ZPHI valid through the bright band is missing from open libraries.
10. **Objective, climate-portable cell tracking.** Johnson 1998 note SCIT thresholds are US-tuned, Lakshmanan & Smith 2010 call for objective tuning, and Haberlie & Ashley 2018 highlight the problem of tracking across scales. Auto-tuning the tracker against the Lakshmanan & Smith metrics for monsoon MCSs and embedded convection is a gap.
11. **Convective/stratiform separation robust to range and bright band.** Steiner 1995 depends on grid resolution and range, and Powell 2016 report bright-band false convective classes. Adding polarimetric and ML-aware terms and range normalisation, then evaluating with the Qi 2013 MRMS approach as a baseline, is open.
12. **Evaporation correction in deep dry boundary layers.** Li & Srivastava 2001 give the physics and Kumjian & Ryzhkov 2010 the dual-pol signature, but no operational network applies it. A radar-plus-NWP evaporation correction tested on pre-monsoon NW India would be new.

---

## Reference index (DOIs verified via Crossref, Dec 2026)

**Velocity and wind**
- Eilts & Smith 1990 — 10.1175/1520-0426(1990)007<0118:edodvu>2.0.co;2
- Bergen & Albers 1988 — 10.1175/1520-0426(1988)005<0305:tatdda>2.0.co;2
- Jing & Wiener 1993 — 10.1175/1520-0426(1993)010<0798:tddodv>2.0.co;2
- James & Houze 2001 — 10.1175/1520-0426(2001)018<1674:artfdd>2.0.co;2
- Zhang & Wang 2006 — 10.1175/jtech1910.1
- He et al. 2012 — 10.1175/waf-d-11-00054.1
- Louf et al. 2020 — 10.1175/jtech-d-19-0020.1
- Holleman & Beekhuis 2003 — 10.1175/1520-0426(2003)20<443:aacodp>2.0.co;2
- Joe & May 2003 — 10.1175/1520-0426(2003)20<429:codpve>2.0.co;2
- Browning & Wexler 1968 — 10.1175/1520-0450(1968)007<0105:tdokpo>2.0.co;2
- Waldteufel & Corbin 1979 — 10.1175/1520-0450(1979)018<0532:otaosd>2.0.co;2
- Holleman 2005 — 10.1175/jtech1781.1
- Mahalik et al. 2019 — 10.1175/waf-d-18-0095.1
- Miller et al. 2013 — 10.1175/waf-d-12-00065.1

**Mosaic, severe weather and tracking**
- Zhang et al. 2005 — 10.1175/jtech-1689.1
- Lakshmanan et al. 2006 — 10.1175/waf942.1
- Mohr & Vaughan 1979 — 10.1175/1520-0450(1979)018<0661:aepfci>2.0.co;2
- Qi et al. 2017 — 10.1175/jhm-d-16-0197.1
- Smith et al. 2016 — 10.1175/bams-d-14-00173.1
- Greene & Clark 1972 — 10.1175/1520-0493(1972)100<0548:vilwna>2.3.co;2
- Amburn & Wolf 1997 — 10.1175/1520-0434(1997)012<0473:vdaahi>2.0.co;2
- Witt et al. 1998 — 10.1175/1520-0434(1998)013<0286:aehdaf>2.0.co;2
- Murillo & Homeyer 2019 — 10.1175/jamc-d-18-0247.1
- Cintineo et al. 2012 — 10.1175/waf-d-11-00151.1
- Wendt & Jirak 2021 — 10.1175/waf-d-20-0158.1
- Ryzhkov et al. 2013 — 10.1175/jamc-d-13-074.1
- Ortega et al. 2016 — 10.1175/jamc-d-15-0203.1
- Kaltenboeck & Ryzhkov 2013 — 10.1016/j.atmosres.2012.05.013
- Johnson et al. 1998 — 10.1175/1520-0434(1998)013<0263:tsciat>2.0.co;2
- Dixon & Wiener 1993 — 10.1175/1520-0426(1993)010<0785:ttitaa>2.0.co;2
- Lakshmanan et al. 2009 — 10.1175/2008jtecha1153.1
- Lakshmanan & Smith 2010 — 10.1175/2009waf2222330.1
- Rinehart & Garvey 1978 — 10.1038/273287a0
- Tuttle & Foote 1990 — 10.1175/1520-0426(1990)007<0218:dotbla>2.0.co;2
- Haberlie & Ashley 2018 — 10.1175/jamc-d-17-0294.1

**Precipitation type, snow, VPR and QI**
- Zhang et al. 2016 — 10.1175/bams-d-14-00174.1
- Zhang et al. 2011 — 10.1175/2011bams-d-11-00047.1
- Zhang et al. 2012 — 10.1175/jhm-d-11-0145.1
- Martinaitis et al. 2015 — 10.1175/jhm-d-15-0020.1
- Schuur et al. 2012 — 10.1175/jamc-d-11-091.1
- Reeves et al. 2014 — 10.1175/waf-d-14-00007.1
- Elmore et al. 2014 — 10.1175/bams-d-13-00014.1
- Bukovčić et al. 2018 — 10.1175/jamc-d-17-0090.1
- Bukovčić et al. 2020 — 10.1175/jamc-d-19-0140.1
- Zhang & Qi 2010 — 10.1175/2010jhm1201.1
- Qi et al. 2013 (JHM) — 10.1175/jhm-d-13-040.1
- Kitchen et al. 1994 — 10.1002/qj.49712051906
- Szturc et al. — 10.1002/met.230
- Einfalt et al. 2010 — 10.1002/asl.271
- Saltikoff et al. 2019 — 10.3390/atmos10060320
- Jurczyk et al. — 10.1002/met.1812

**Calibration**
- Gorgucci et al. 1999 — 10.1109/36.739161
- Frech et al. 2017 — 10.1175/jtech-d-16-0076.1
- Frech et al. 2020 — 10.5194/amt-13-1051-2020
- Huuskonen & Holleman 2007 — 10.1175/jtech1978.1
- Holleman et al. 2010 (receiver chain) — 10.1175/2009jtecha1213.1
- Holleman et al. 2010 (sun ZDR) — 10.1175/2010jtecha1381.1
- Holleman & Huuskonen 2013 — 10.1002/rds.20030
- Altube et al. 2015 — 10.1175/jtech-d-14-00116.1
- Richardson et al. 2017 Part I — 10.1175/jtech-d-16-0030.1
- Richardson et al. 2017 Part II — 10.1175/jtech-d-16-0031.1
- Hubbert et al. 2003 — 10.1175/1520-0426(2003)20<696:sotpcm>2.0.co;2
- Scarchilli et al. 1996 — 10.1109/36.481887
- Gourley et al. 2009 — 10.1175/2008jtecha1152.1
- Gorgucci et al. 2006 — 10.1175/jtech1950.1
- Tabary et al. 2009 — 10.1175/2009jamc2039.1
- Bolen & Chandrasekar 2003 — 10.1175/1520-0426(2003)20<647:mfaacs>2.0.co;2
- Schwaller & Morris 2011 — 10.1175/2010jtecha1403.1
- Warren et al. 2018 — 10.1175/jtech-d-17-0128.1
- Louf et al. 2019 — 10.1175/jtech-d-18-0007.1
- Silberstein et al. 2008 — 10.1175/2008jtecha1063.1
- Wolff et al. 2015 — 10.1175/jtech-d-13-00185.1
- Protat et al. 2022 — 10.5194/amt-15-915-2022
- Louf et al. 2023 — 10.1175/jtech-d-22-0118.1
- Crisologo et al. (AMT discussion) — 10.5194/amt-2018-101

**QPE-specific topics**
- Li & Srivastava 2001 — 10.1175/1520-0450(2001)040<1607:aasfre>2.0.co;2
- Kumjian & Ryzhkov 2010 — 10.1175/2010jamc2243.1
- Dai et al. 2019 — 10.1029/2019wr025517
- Grams et al. 2014 — 10.1175/jhm-d-13-042.1
- Yuter & Houze 1997 — 10.1175/1520-0450(1997)036<0847:morsdo>2.0.co;2
- Qi et al. 2014 — 10.1175/jhm-d-13-0131.1
- Zhang et al. 2014 — 10.1175/jhm-d-13-0163.1
- Purdy et al. 2005 — 10.1017/s1350482705001672
- Wilson & Barros 2014 — 10.1175/jas-d-13-0228.1
- Steiner et al. 1995 — 10.1175/1520-0450(1995)034<1978:ccotds>2.0.co;2
- Yuter et al. 2005 — 10.1175/jam2206.1
- Powell et al. 2016 — 10.1175/jtech-d-15-0135.1
- Qi et al. 2013 (QJRMS) — 10.1002/qj.2095
- Hubbert & Bringi 1995 — 10.1175/1520-0426(1995)012<0643:aiftft>2.0.co;2
- Otto & Russchenberg 2011 — 10.1109/lgrs.2011.2145354
- Trömel et al. 2013 — 10.1175/jamc-d-13-0124.1
- Trömel et al. 2014 — 10.1175/jamc-d-14-0050.1
- Schneebeli et al. 2014 — 10.1109/tgrs.2013.2287017
- Gu et al. 2011 — 10.1175/2010jamc2258.1
- Borowska et al. 2011 — 10.1175/2010jamc2465.1
- Giangrande et al. 2008 — 10.1175/2007jamc1634.1
- Ryzhkov & Krause 2022 — 10.1175/jtech-d-21-0130.1
- Kalogiros et al. 2013 — 10.1175/jamc-d-12-0140.1
- Kalogiros et al. 2014 — 10.1109/tgrs.2013.2250979
- Chandrasekar & Lim 2008 — 10.1175/2008jtecha1008.1
- Lim et al. 2011 — 10.1175/2010jtecha1441.1
- Junyent et al. 2010 — 10.1175/2009jtecha1296.1
- Park et al. 2005 — 10.1175/jtech1804.1
- Anagnostou et al. 2004 — 10.1175/1525-7541(2004)005<0110:hrefxp>2.0.co;2
- Matrosov et al. 2002 — 10.1175/1520-0450(2002)041<0941:xbprmo>2.0.co;2
- Ryzhkov et al. 2016 — 10.1175/jtech-d-15-0020.1
- Murphy et al. 2020 — 10.1175/jtech-d-20-0011.1
- Bukovčić et al. 2026 — 10.5194/amt-19-775-2026

**Monsoon context**
- Houze et al. 2007 — 10.1002/qj.106
- Romatschke & Houze 2011 — 10.1175/2010jhm1289.1

**Already-implemented anchors**
- Ryzhkov et al. 2005 — 10.1175/jtech1772.1
- Hubbert et al. 2009 — 10.1175/2009jtecha1160.1
- Testud et al. 2000 — 10.1175/1520-0426(2000)017<0332:trpaat>2.0.co;2
- Bringi et al. 2001 — 10.1109/36.951081
- Vulpiani et al. 2012 — 10.1175/jamc-d-10-05024.1
- Park et al. 2009 — 10.1175/2008waf2222205.1
- Bech et al. 2003 — 10.1175/1520-0426(2003)020<0845:tsospw>2.0.co;2

**Not verified (no DOI given):** Smith & Elmore 2004 (SLS preprint); the Py-ART region-based dealiasing (no paper); an "MRMS dealiasing" paper (none found); the final AMT version of Crisologo et al. 2018.
