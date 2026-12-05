# 08 — Development plan: a deep generic radar library, then the India layer

*4 Dec 2026. Built from surveys 05 (operational module inventory), 06a (deep learning for quality control and
classification, ~38 papers), 06b (deep learning for QPE, merging, nowcasting, ~60 papers), 06c (traditional
algorithms radar-wow lacks, ~110 references) and 07 (open radar + official QPE datasets). Every item names the
survey section it comes from; DOIs are in those files (verified against Crossref/arXiv there).*

## Principles (from what the papers keep saying)

1. **Physics first, learning on top.** Data quality propagates straight into every ML model (06b gap 4: QPENet,
   Nowcast3D, RainForest, Osborne). radar-wow's corrected moments, beam height, blockage and quality are the inputs
   ML models are missing. Every ML module consumes the physical chain's output and is scored against it.
2. **No teacher copying.** Most deep QC/classification learns to imitate an existing algorithm and cannot beat it
   (06a gap 1). Labels come from independent sources: gauges, disdrometers, MRR, synthetic mixtures, official QPE
   with withheld gauges.
3. **Transfer is the test.** Single-radar, single-climate training is the main stated failure (06a gap 2, 06b gap 3).
   Every model is evaluated leave-radar-out and leave-season-out, across bands and networks.
4. **Uncertainty everywhere.** Deterministic QPE, merging and infill are the norm and a stated gap (06a gap 7, 06b
   gap 7, 06c gap 5). radar-wow outputs carry a quality index expressed as an error, then distributions.
5. **Official products are references, not truth.** RADOLAN, KNMI, CombiPrecip, MERGE, COMEPHORE ingest gauges:
   score radar-wow and the official product against withheld gauges as well as against each other (07 §4).

## A. Validation datasets (07 §3)

| Priority | Network | What it gives | Access | Reader work |
|---|---|---|---|---|
| 1 | **DWD Germany** | 17 dual-pol C-band radars; RADOLAN RW (gauge-adjusted, 2005-), RADKLIM (2001-) | open, no key; **volumes kept ~2 days** | per-moment per-sweep assembly (like OPERA DE); RADOLAN reader; event harvester |
| 2 | **AURA Australia** | ODIM volumes 1993-, dual-pol, **tropical cyclone / monsoon sites** (Darwin region, Townsville, Gove) | open CC BY 4.0, no key | fetcher only (ODIM already read); BoM gauges as truth (no open numeric QPE) |
| 3 | **KNMI Netherlands** | dual-pol volumes 2016-; gauge-adjusted 5 min / 1 h / 24 h (2008-) | open CC BY 4.0, **free API key** | KNMI HDF5 quirks; RAC/RTCOR grid reader; API client |
| 4 | **KMA Korea** | S-band dual-pol UF volumes, HSR composite, AWS pairs; **Changma monsoon, typhoons** | open, **free API key**; no gauge-adjusted QPE (use AWS) | UF wrapper; HSR binary reader; KST handling |
| 5 | **CHMI Czechia** | full dual-pol ODIM + gauge-merged MERGE 1 h | open, ~3 days kept | same assembly as DWD; harvester |
| 6 | **Météo-France** | dual-pol incl. Réunion/Antilles (cyclones); COMEPHORE 1997- | open, free key; real-time only | BUFR reader with local tables |
| 7 | **MeteoSwiss / European ORD API** | CombiPrecip (Alps); 150 radars via one API | open; 24 h; mostly Z/V | EDR + STAC clients |
| — | already in | NEXRAD + MRMS (US), FMI (Finland), IDEAM (Colombia), MOSDAC (India), OPERA | | |
| — | not open | JMA (paid via JMBSC), XRAIN (research application, no redistribution), Taiwan CWA | | XRAIN worth an application for typhoon cases |

Japan and Korea, as asked: **Korea (KMA) is usable** with a free key (S band, monsoon and typhoons, AWS gauges);
**Japan is not openly available** (JMA raw volumes are paid; XRAIN needs a research application).

## B. Traditional algorithms (06c §a; 05)

**Tier 1, foundations**
1. Dual-PRF error correction, then velocity dealiasing (region/continuity, UNRAVEL-style; optional VAD/NWP reference).
2. ZDR calibration toolbox: sun hits from operational scans, birdbath where available, light-rain and dry-snow
   statistics (extends existing), bias tracking over time.
3. Z self-consistency calibration at C/X band (after ZDR and attenuation).
4. Clutter-based calibration monitoring (relative calibration adjustment from the existing clutter hit map).
5. 3-D gridding and multi-radar 3-D mosaic (prerequisite for echo tops, VIL, MESH, CAPPI).

**Tier 2, QPE for monsoon conditions**
6. Convective/stratiform separation (Steiner; Yuter; Powell in polar coordinates).
7. Tropical / warm-rain flag with dual-pol (Grams 2014 extended).
8. Radar quality index (RQI) and QI-total, carried through accumulation and gauge merging.
9. Melting-layer-aware C-band attenuation and backscatter-phase removal.
10. GPM DPR ground-radar matching (absolute calibration where there is nothing else).
11. Orographic low-level enhancement correction (climatology / NWP moisture flux).
12. Wire hydrometeor classification into rate selection; finish Park 2009 (beam filling, convective/stratiform).

**Tier 3, products**
13. Severe suite on the 3-D grid: echo tops, VIL, VIL density, isothermal Z, SHI/POSH/MESH, dual-pol hail size.
14. Storm cell identification and tracking (TITAN-style, merge/split, objective scores).
15. VAD/VVP wind profiles; azimuthal shear and divergence (LLSD); rotation tracks.
16. Public QVP / RD-QVP / CVP products.
17. Evaporation-below-beam correction (experimental).
18. Snow: S(Z), S(KDP,Z), surface precipitation type with wet-bulb temperature, ice-region VPR
    (motivated by the empty Finnish and Icelandic OPERA runs on 28 Nov 2026).
19. X-band network attenuation (when overlapping X-band radars exist).

## C. Deep learning and ML (06a §b, 06b §b)

**Quality control and classification**
- C1. Synthetic-mixture QC network: clean weather + dry-day clutter/interference (radar-wow's clutter maps already
  provide dry days for 143 OPERA radars), trained once, tested across S/C/X and networks. (06a O1; Bölz 2026, Husnoo 2021)
- C2. Polar-native architectures (azimuth-periodic convolutions on range-azimuth-elevation). (06a O2; Geiss & Hardin)
- C3. Dealiasing: fine-tune the open MIT U-Net (mit-ll/unet-vda) on self-consistent truth for C/X band, probabilistic
  fold output. (06a O7)
- C4. Infill with uncertainty for blockage and cone of silence; score on QPE, not image metrics. (06a O8)
- C5. Melting-layer detector on QVPs/PPIs with radiosonde/MRR truth. (06a O6)
- C6. Single-pol legacy QC distilled from dual-pol labels (older IMD radars). (06a O9)
- C7. Interference/sun-spike detector trained on injected synthetic spikes. (06a O10)

**QPE, merging, nowcasting**
- C8. Physics-first feature builder: corrected Z, KDP, R(A), beam height, blockage, class, quality. (06b O2)
- C9. ML selector/residual over the physical estimators, degrading to Z-only. (06b O3)
- C10. Physics-constrained QPE loss (Z-ZDR-KDP self-consistency, monotonicity). (06b O4)
- C11. Probabilistic QPE with calibrated intervals (quantile heads, conformal). (06b O5)
- C12. Learned per-pixel quality index for mosaics and merging (no prior work). (06b O6)
- C13. Merging benchmark for sparse gauges: KED / conditional merging vs RF-MEP and graph models,
  leave-gauge-cluster-out. (06b O7)
- C14. Nowcasting adapters: pysteps (S-PROG, STEPS, LINDA) and open deep models (DGMR, LDCast, Earthformer,
  NowcastNet) on radar-wow composites; link to the NowCast-RL project. (06b O12-O13)
- C15. DSD-trained estimators from disdrometers. (06b O11)

## D. Research gaps radar-wow can tackle itself

Ranked by value and by fit with the India goal. Each is stated as a gap in the papers cited in 06a/06b/06c.

| # | Gap | Stated by (see surveys) | radar-wow route |
|---|---|---|---|
| 1 | **No monsoon radar + gauge QPE benchmark** | 06b gap 10, O1 | Build it from the user's Indian radars + AWS (phase E); until then, the multi-network benchmark below |
| 2 | **No multi-network benchmark for radar QC or QPE** | 06a gap 3; 06b gap 3 | NEXRAD/MRMS + DWD/RADOLAN + KNMI + AURA + OPERA with withheld gauges: radar-wow's own validation set |
| 3 | **ZDR calibration without birdbath scans** | 06c gap 3 (Frech 2020) | Bayesian time-series estimator from sun hits, light rain, dry snow, self-consistency |
| 4 | **Quality index as a quantitative error** | 06c gap 5 (Einfalt 2010; Zhang 2016); 06b §3 | RQI calibrated in mm/h against gauges, propagated through merging |
| 5 | **Teacher-free QC that transfers across bands/networks** | 06a gaps 1, 2, 5 | C1 with radar-wow's dry-day clutter maps |
| 6 | **Dual-pol warm-rain identification** | 06c gap 6 (Grams 2014) | probability from Z-ZDR-KDP; test on monsoon/AURA tropical cases |
| 7 | **Physics-constrained, probabilistic QPE** | 06b gaps 6-7 | C10 + C11 on the benchmark |
| 8 | **Self-consistency calibration under tropical DSDs** | 06c gap 4 | regime-dependent curves, checked with GPM |
| 9 | **Melting-layer attenuation and backscatter phase at C band** | 06c gap 9 | unified PHIDP decomposition keeping ZPHI valid through the bright band |
| 10 | **Hail metrics for a ~5 km freezing level and C band** | 06c gap 8 | MESH/POSH recalibration (pre-monsoon hail) |
| 11 | **Orographic enhancement below the beam** | 06c gap 7 | terrain + NWP moisture-flux correction (Western Ghats, Himalaya) |
| 12 | **Dealiasing benchmark and C/X-band dealiasing** | 06c gaps 1-2; 06a O7 | synthetic aliasing of known winds + dual-PRF artefacts; one API for all methods |

## E. India layer (after A-D; user has radar data and AWS gauges)

Automatic ZDR/Z calibration (D3, D8), monsoon rain relations and warm-rain flag (D6, B7), clutter maps per radar,
blockage for Western Ghats/Himalaya, orographic correction (D11), learned QPE on the Indian benchmark (D1, C8-C11),
verification against AWS and GPM.

## Order of work

1. **Datasets first, because some disappear:** DWD volumes are kept ~2 days, so start an event harvester now
   (a few radars, all moments) alongside RADOLAN; AURA fetcher (open, tropical). KNMI and KMA need free API keys
   from the user.
2. **Tier 1 traditional** (dealiasing, ZDR toolbox, 3-D mosaic) and the multi-network benchmark (D2).
3. **Tier 2** with the first ML modules that depend on it (C8, C9, C12) and the QC network (C1).
4. **Tier 3 products and the remaining ML**, then the India layer.
