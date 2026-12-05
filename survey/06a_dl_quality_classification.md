# Survey 06a: Deep learning and ML for radar data quality and classification (2016–2026)

Scope: non-meteorological echo removal, hydrometeor classification, velocity dealiasing, melting layer, infilling and super-resolution, calibration and attenuation. Written for radar-wow (S/C/X band, single- and dual-pol, NEXRAD / ODIM / IRIS / IMD-ISRO).

**How this was verified (compiled 2026-12-04).** Every DOI below was resolved through the Crossref API (`api.crossref.org/works`). Titles, authors, venue, volume and pages come from Crossref metadata, and "verified" means exactly that. Method, data and skill details come from the publisher abstract (Crossref or the publisher page) or from the full text where I could read it. The source is marked **[FT]** for full text, **[Abs]** for abstract only and **[Rev]** for open peer-review pages. If a field could not be confirmed it says "not confirmed". Author-stated limitations are quoted or paraphrased only where I read them. Where only the abstract was available, the limitation line says so rather than guessing.

Four parallel full-text extraction passes covered biology, clutter, hydrometeor classification, and dealiasing/infill/SR/attenuation. Full text could not be read for:
- **Abstract only:** Chilson 2019, Wen 2016, Gong 2023, Wang 2024, the two WTC papers and Tyagi & Das 2026.
- **Limited:** Husnoo 2021 (abstract, plus volume and pages).

Corrections found during extraction, and already applied below:
- Wen et al. 2016 uses the **S-band CP-2 radar (Brisbane)**, not Darwin C band.
- Geng & Liu 2023 is **not** a neural network: "network" means a radar network, and the method is linear programming.
- Tan & Chen 2023 uses Z, V and W, not polarimetric inputs.
- MRMS QC (Tang 2020) contains **no** ML.

---

## 1. Non-meteorological echo removal

### 1.1 Lin et al. 2019, MistNet (verified)
- **Citation:** Lin, T.-Y., Winner, K., Bernstein, G., Mittal, A., Dokter, A. M., Horton, K. G., et al. (2019). MistNet: Measuring historical bird migration in the US using archived weather radar data and convolutional neural networks. *Methods in Ecology and Evolution*, 10, 1908–1922. doi:10.1111/2041-210X.13280. About 77 Crossref citations.
- **Source:** **[FT]**
- **Method:** FCN8 with an ImageNet VGG-16 backbone. A learned linear adapter compresses 15 channels to 3. Each pixel at 5 elevations is labelled background, rain or biology.
- **Inputs / band:** S band (WSR-88D), **legacy moments only**: Z, vr and σw at 5 sweeps. Dual-pol is used only to make labels.
- **Training:** 239,128 scans from all stations, spring and fall, from sunset to 3 h after. Weak labels: ρHV > 0.95 means rain, otherwise biology. Evaluation used 971 contemporary scans and 1,000 manually segmented historical images.
- **Skill:**
  - Recall of biomass 95.9% at 98.7% precision.
  - A whole-scan oracle classifier reaches only 81.2% recall.
  - Historical weather subset: F1 82.7% vs 58.9% for the best per-sweep FCN.
  - Contemporary set: F1 97.9%, above the dual-pol thresholds it was trained on.
- **Code:** github.com/darkecology/wsrlib (as stated in the paper); PyTorch port at github.com/adokter/MistNet; used inside vol2bird/bioRad.
- **Stated limitations / future work (Methods, Discussion):**
  - Swap ρHV labels for depolarization-ratio labels, which performed better ("a possible avenue for future improvement").
  - Try ResNet, radar-specific, or volumetric/point-based architectures, since radar data are 3-D.
  - Use "temporal information… patterns of motion".
  - A combined legacy + dual-pol model and a comparison with the HCA are untested.
  - Bird/bat/insect separation is "unclear", pending ground-truth datasets.
- **Further gap:** US S band only. Use in Europe and on C band goes through vol2bird without published retraining.
- **Follow-on (verified):** Sheldon, D., Winner, K., Deznabi, I., Bernstein, G., Bhambhani, …, Lin, T.-Y. (2026). The Dark Ecology Dataset: Measurements of biological activity in US weather radar from 1995 to 2025. *Scientific Data*. doi:10.1038/s41597-026-08488-2. This is a 30-year MistNet-processed NEXRAD product and a potential source of training and validation labels.

### 1.2 Chilson et al. 2019, roost CNN (verified)
- **Citation:** Chilson, C., Avery, K., McGovern, A., Bridge, E., Sheldon, D., Kelly, J. (2019). Automated detection of bird roosts using NEXRAD radar data and convolutional neural networks. *Remote Sensing in Ecology and Conservation*, 5, 20–32. doi:10.1002/rse2.92.
- **Source:** **[Abs]**
- **Method:** Image-level roost / no-roost classification. Compares an ANN, a pretrained Inception-v3 and a shallow CNN, using legacy and dual-pol renderings.
- **Inputs / band:** S band (NEXRAD).
- **Training:** Known Purple Martin and Tree Swallow roost locations.
- **Skill:** About 90% correct, AUC > 0.9.
- **Code:** github.com/carmenchilson/BirdRoostDetection (MIT licence).
- **Stated limitations:** Not available (abstract only).

### 1.3 Cheng et al. 2020 (verified) and Perez et al. 2024 (verified), roost detection and tracking
- **Citations:**
  - Cheng, Z., Gabriel, S., Bhambhani, P., Sheldon, D., Maji, S., Laughlin, A., et al. (2020). Detecting and tracking communal bird roosts in weather radar data. *Proc. AAAI*, 34(01), 378–385. doi:10.1609/aaai.v34i01.5373.
  - Perez, G., Zhao, W., Cheng, Z., Belotti, M. C. T. D., Deng, Y., Simons, V. F., et al. (2024). Using spatiotemporal information in weather radar data to detect and track communal roosts. *Remote Sensing in Ecology and Conservation*, 10, 567–583. doi:10.1002/rse2.388.
- **Source:** **[FT]** (arXiv:2004.12819; NSF PAR)
- **Method:**
  - 2020: Faster R-CNN (VGG-M backbone) with EM-learned annotator-style latent variables, plus Kalman tracking.
  - 2024: ResNet101-FPN backbone, with 3 consecutive frames mapped to 3 channels by a 1×1 adapter.
- **Inputs / band:** S band. Z at 0.5° and 1.5° and vr at 0.5°. ρHV and wind-turbine locations are used as post-filters.
- **Training:**
  - 2020: 88,972 scans with 63,691 roost labels from 7 stations.
  - 2024: roost-dataset v0.1.0, 88,452 scans.
- **Skill:**
  - 2020: mAP 41.0 → 45.5 with EM.
  - 2024: AP@0.5 48.7 → 56.3 with temporal input. Deployed on 612,786 scans (12 stations, 21 years). About 7× less annotation time.
- **Code / data:** github.com/darkecology/roost-system, github.com/darkecology/roost-dataset, github.com/darkecology/wsrdata.
- **Stated limitations:**
  - 2024 Discussion: about 44% of false positives are localisation errors; the rest are **weather, AP and static clutter**. Missed roosts are noisy, non-ring or too close together.
  - 2024 future work: a multi-head model that also **segments rain**, and extension to bats and mayflies.
  - 2020: modelling annotator style risks "explaining away" real patterns. Most labels predate dual-pol.
- **Relevance:** Object-level detection of biological "blobs". Pixel-level QC needs segmentation, which the 2024 paper names as future work.

### 1.4 Jatau, Melnikov & Yu 2021, bird vs insect (verified)
- **Citation:** Jatau, P., Melnikov, V., Yu, T.-Y. (2021). A machine learning approach for classifying bird and insect radar echoes with S-band polarimetric weather radar. *Journal of Atmospheric and Oceanic Technology*, 38(10), 1797–1812. doi:10.1175/JTECH-D-20-0180.1. **[FT]** (NOAA repository)
- **Training:** KTLX only, 0.5° elevation. 90 clear-air scans (45 dominated by birds, 45 by insects), averaged 15 scans per class, giving 1.71 M gates. The test set is 9.4 M gates.
- **Skill:**
  - Ridge classifier: ACC > 0.81, AUC > 0.86. With the full feature set, AUC up to 0.944.
  - Case studies: 94–95% of gates correct on a bird scan and 92–93% on an insect scan.
- **Stated limitations (§§7, 9, 10):**
  - The 4% gain from extra features is "probably due to overfitting to cases of large-scale migration".
  - Texture features hurt roost detection.
  - One training radar, and no roosts in the training set.
  - "Ground truth validation remains the biggest challenge".
- **Code:** Not found.
- **Method:** Coherently averages dual-pol fields over several scans, then trains ridge and decision-tree classifiers. The input sets are: dual-pol only; dual-pol plus aspect and range features; dual-pol plus local texture.
- **Inputs / band:** S band (WSR-88D): Z, ZDR, ΦDP, ρHV, averaged over scans.
- **Skill:** "The ridge classifier using only dual polarization variables was found to perform consistently well" across roosting, bird-migration and insect-migration cases.
- **Stated scope:** Recommended to run operationally after the HCA has separated biological from non-biological echoes. It is therefore a second-stage classifier and does not itself separate rain from biology.
- **Gaps:** S band only. The method depends on multi-scan averaging, which assumes stationary migration.

### 1.5 Lukach et al. 2022, unsupervised insect clustering (verified)
- **Citation:** Lukach, M., Dally, T., Evans, W., Hassall, C., Duncan, E. J., Bennett, L., et al. (2022). The development of an unsupervised hierarchical clustering analysis of dual-polarization weather surveillance radar observations to assess nocturnal insect abundance and diversity. *Remote Sensing in Ecology and Conservation*, 8, 698–716. doi:10.1002/rse2.270.
- **Source:** **[FT]** (PMC9790603)
- **Method:** Unsupervised top-down hierarchical clustering with PCA at each split, giving 5 clusters (4 biological, 1 light rain).
- **Inputs / band:** **X band** (NXPol-1, Chilbolton UK). QVPs at 3° elevation of ZH, ZV, ZDR, ρHV and KDP.
- **Validation:** Rothamsted moth light traps, 33 nights. Shannon diversity Rs = 0.60. Abundance Rs = 0.50–0.73.
- **Data:** CEDA, doi:10.5285/ffc9ed384aea471dab35901cf62f70be.
- **Stated limitations:**
  - Linking clusters to taxa "will require a series of cross-validation studies".
  - Results are band-dependent.
  - Scatterers mix Rayleigh and Mie regimes.
  - Scale mismatch between the radar profile and a light trap.
  - "strong support only exists for only a subset of the clusters".
- **Relevance:** One of very few X-band ML biology studies.

### 1.6 Husnoo et al. 2021, Met Office NN QC (verified, operational)
- **Citation:** Husnoo, N., Darlington, T., Torres, S., Warde, D. (2021). A neural network quality-control scheme for improved quantitative precipitation estimation accuracy on the U.K. weather radar network. *Journal of Atmospheric and Oceanic Technology*, 38(6), 1157–1172. doi:10.1175/JTECH-D-20-0120.1. Volume and pages are from the NOAA repository record. **[Abs]**
- **Method:** An NN chooses the lowest usable elevation per location, which balances clutter mitigation (CLEAN-AP) against VPR error.
- **Training data:** **Synthetic**. Clean 3-D weather tiles are combined with dry-weather clutter, so the truth is known.
- **Band:** C band (UK network).
- **Skill:** "superior performance as compared to … the QC algorithm currently used in operations". No numbers appear in the abstract.
- **Code:** Not public.
- **Gaps:** Met Office slides (4th Calibration and Monitoring Workshop) describe follow-on CNN work on wind-turbine detection that is "ongoing", about 2 min per scan, with optimisation still planned.

### 1.7 Bölz et al. 2026, DWD U-Net trained on synthetic data (verified)
- **Citation:** Bölz, R., Kirstein, T., Fuchs, L., Josipović, L., Böhm, A., Blahak, U., Schmidt, V. (2026). Enhancing weather radar data by removing non-meteorological echoes, using neural networks trained on synthetic weather data. *Atmospheric Measurement Techniques*, 19, 6781–6803. doi:10.5194/amt-19-6781-2026. Preprint: doi:10.5194/egusphere-2026-992. **[Rev]**
- **Method:** U-Net that segments non-meteorological echoes pixel by pixel.
- **Training data:** Synthetic samples made by superimposing preprocessed winter (precipitation-only) sweeps onto cluttered summer sweeps.
- **Inputs / band:** C band (DWD, 17 radars). DBZH, ZDR, UDR and other polarimetric moments.
- **Source:** **[FT]**
- **Training:** 180 winter images (9 Jan 2025) and 180 cluttered summer images (18 Jun 2022), with one held-out station (Essen). Channels are DBZH, ZDR and UDR.
- **Skill (5 expert-labelled test images):**

| Method | Accuracy | IoU |
|---|---|---|
| U-Net | 0.964 | 0.930 |
| DWD operational (fuzzy logic plus insect filter) | 0.894 | 0.811 |

  - Ablation: IoU 0.925 with DBZH only, 0.933 with DBZH + UDR.
  - The operational method recalls non-meteorological echoes better within 25 km.
- **Stated limitations (§§5–6):**
  - Weaker recall within 25 km, because cluttered winter pixels end up labelled as weather.
  - Only 5 test images, so robustness across seasons cannot be established.
  - Summer-only artefacts such as differential attenuation are missing from training.
- **Stated future work:** Add spring and autumn data, a despeckle post-filter, several elevations or time steps, and Doppler moments.
- **Reviewer notes:** Split by radar rather than date; scaling factors are arbitrary.
- **Code:** "Available … on reasonable request". No public repository.

### 1.8 Yang et al. 2026, Swin U-Net vs MLP (preprint; DOI verified)
- **Citation:** Yang, R., Wei, C., Pan, X., Zhao, K., Ming, J., Lu, C., Tan, H., Zhao, W., Huang, H. (2026). Deep learning for non-precipitation radar echo identification: Comparative evaluation of polarimetric, spatial, and temporal information. *EGUsphere* preprint. doi:10.5194/egusphere-2026-590. **[Rev]**
- **Method:** Pixel-wise MLP compared with a Swin U-Net, using one or two volume scans.
- **Inputs / band:** S band (one Guangzhou dual-pol radar, a subtropical and monsoon-influenced site).
- **Skill (CSI on the high-confidence test set):**

| Configuration | CSI |
|---|---|
| Dual-pol MLP | 0.887 |
| Dual-pol Swin U-Net | 0.950 |
| Swin U-Net, dual-pol, two volumes (best) | 0.953 |
| Swin U-Net, Z only | 0.927 |

- **Authors' framing:** Z-only skill gives a "practical pathway" for QC of single-pol legacy archives.
- **Gaps (referee RC1):**
  - Single radar, with no cross-region or cross-season test.
  - No breakdown by echo type (clutter, AP, biology).
  - Label noise is assessed only qualitatively.
  - No plain U-Net baseline and no cost figures.

### 1.9 Keem et al. 2026, NEXRAD random-forest NPE removal (verified)
- **Citation:** Keem, M., Seo, B.-C., Krajewski, W. F., Kim, S. (2026). Data-driven non-precipitation echo removal of NEXRAD radars based on a random forest classifier using polarimetric observations and GOES-16 data. *Remote Sensing*, 18, 827. doi:10.3390/rs18050827. **[FT]**
- **Method:** Pixel-wise random forest (100 trees). A second random forest using GOES-16 IR removes residual clutter, mainly wind turbines. CAPPI fills the near-radar region.
- **Inputs / band:** S band. Zh, ZDR, ρHV and ΦDP plus their local standard deviations over 12 window sizes. **V and W are deliberately excluded.**
- **Training:** 474 KDMX volumes (Apr–Oct 2017), 56.3 M pixels, labelled with hand-drawn polygons.
- **Skill:**
  - Test accuracy 0.9998, HSS 0.9995.
  - In hourly gauge checks (2018), it has the lowest RMSE and MAE compared with IFC, MRMS radar-only, MRMS gauge-corrected and Stage IV.
- **Stated limitations (§4):**
  - Precipitation-like wind-turbine echoes evade the radar-only model.
  - Near-radar precipitation is under-detected because of sidelobes and clutter suppression.
  - Level II has no signal-level data.
  - Large windows suppress weak storm edges.
  - Performance on other radars and regions "warrants further investigation".
- **Code:** Not public; processed data on request.

### 1.10 Tang et al. 2020, MRMS QC updates (verified, operational baseline)
- **Citation:** Tang, L., Zhang, J., Simpson, M., Arthur, A., Grams, H., Wang, Y., Langston, C. (2020). Updates on the radar data quality control in the MRMS quantitative precipitation estimation system. *Journal of Atmospheric and Oceanic Technology*, 37, 1521–1537. doi:10.1175/JTECH-D-19-0165.1.
- **Source:** **[FT]** (NOAA IR noaa/31698)
- **Method:** **No ML.** The components are:
  - ρHV filter plus heuristics (dpQC2)
  - HRRR/RAP-based melting-layer detection
  - wind-farm lookup table
  - Bayesian QC (bqc) on Z, Vr and W when the V channel degrades
  - sun-spike and AP/sidelobe fixes
  - statistical clutter maps for Canadian C-band single-pol radars
- **Skill:** Small gains in a gauge case (MAE 0.428 → 0.412 cm).
- **Stated limitations (§4):**
  - AP clutter **beyond 300 km** is hard, because ρHV reaches only 300 km while Z reaches 460 km.
  - Offshore residual clutter remains: "additional data sources (e.g., satellite) may be needed".
- **Relevance:** The operational baseline any DL QC for NEXRAD must beat.

### 1.11 Wang et al. 2024, GRU clutter on single-pol radar (verified)
- **Citation:** Wang, J., Zou, H., Zhong, L., Hu, Z. (2024). Recognition of ground clutter in single-polarization radar based on gated recurrent unit. *Remote Sensing*, 16, 4609. doi:10.3390/rs16234609. **[Abs]**
- **Method:** GRU on 5 reflectivity-structure inputs: Z at the current tilt, Z at the tilt above, Z at 3.5 km, echo-top height, and Z texture.
- **Radars:** Single-pol Nanchang and Jingdezhen (China).
- **Evaluation:** About 1,400 scans. Better than the traditional WSR-88D method, especially when clutter appears at two adjacent elevations. The abstract gives no numbers.
- **Relevance:** One of the few DL methods for **single-pol** radars, which matters for legacy IMD DWRs.

### 1.12 Wind-turbine clutter CNNs (verified)
- **Citations:**
  - Gao, … et al. (2025). WTC-MobResNet: A deep learning approach for detecting wind turbine clutter in weather radar data. *Remote Sensing*, 17, 2763. doi:10.3390/rs17162763.
  - Ye, … et al. (2026). WTC-CNXGRN: An operational wind turbine clutter detection model for dual-polarization radar under complex weather. *Remote Sensing*, 18, 3452. doi:10.3390/rs18203452.
- **Method:** Hybrid MobileNet/ResNet (2025) and ConvNeXt-GRN (2026) classifiers on dual-pol patches. Chinese radars.
- **Inputs / band:** Dual-pol moments, with ZDR emphasised (low or negative for turbines). The radar is reportedly the Nantong S-band dual-pol CINRAD (search snippet; not confirmed from the full text).
- **Skill:**
  - 2025: ACC 98.21%, PRE 97.52%, POD 98.99%, F1 98.25%.
  - 2026: ACC 98.74%, POD 98.34%, FAR 1.59%.
- **Stated limitations:** The 2026 abstract offers only "preliminary" evidence at another site. Full limitation sections could not be read (MDPI 403).
- **Code:** Not found.

### 1.12b Li, Zhang & Wu 2023, ML clutter detection and mitigation on polarimetric phased array (verified)
- **Citation:** Li, Z., Zhang, G., Wu, Y. (2023). Detection and mitigation of ground clutter in polarimetric phased array radar measurements using machine learning and physics-based discriminants. *IEEE Transactions on Geoscience and Remote Sensing*, 61, 1–10. doi:10.1109/TGRS.2023.3323836. **[FT]** (NSF PAR accepted manuscript)
- **Method:** Naive Bayes, MLP and CNN for detection. A skip-connection CNN for mitigation, compared with a speckle filter.
- **Inputs:** OU CPPAR. Z, v, σv, ZDR, ρHV and ΦDP, plus **two time-series power-ratio discriminants**.
- **Training:** Composites of clear-air clutter and pure weather, Aug 2019 – May 2020.
- **Skill (CSI):**

| Configuration | NBC | MLP | CNN |
|---|---|---|---|
| Test case 1, 8 inputs | 0.78 | 0.89 | 0.90 |
| Test case 1, 6 moments only | 0.62 | 0.77 | 0.85 |
| Test case 2, 8 inputs | – | – | 0.93 |

  - Mitigation: Z RMSE about 1.4 dB for the CNN vs about 4.5 dB for the speckle filter.
- **Stated limitations (§V):** The CNN is "site specific and radar specific". Results depend on how representative the training set is. Training is expensive. Future work: apply to WSR-88D.
- **Takeaway:** Signal-level (I/Q) discriminants add a lot. Level-II-only methods (Keem 2026) say they lack this information.

### 1.13 Overeem et al. 2020 (verified) and Overeem et al. 2025 (verified), KNMI: why not ML yet
- **Citations:**
  - Overeem, A., Uijlenhoet, R., Leijnse, H. (2020). Full-year evaluation of nonmeteorological echo removal with dual-polarization fuzzy logic for two C-band radars in a temperate climate. *Journal of Atmospheric and Oceanic Technology*, 37(9), 1643–1660. doi:10.1175/JTECH-D-19-0149.1.
  - Overeem, A., Leijnse, H., Veldhuizen, …, Anker, … (2025). The Dutch real-time gauge-adjusted radar precipitation product. *Earth System Science Data*, 17, 4715–4736. doi:10.5194/essd-17-4715-2025.
- **Relevance:** The KNMI baseline is wradlib fuzzy logic (operational since 31 Jan 2023), not ML.
- **Stated gaps:**
  - 2020 abstract: "remaining nonmeteorological echoes (especially sea clutter) mainly due to anomalous propagation still pose a problem".
  - 2025: the authors do not rule out ML in operational products but chose a more physically based approach, because ML "is optimized using a training dataset". In other words, they worry about generalisation.

---

## 2. Hydrometeor classification with ML/DL

### 2.1 Grazioli, Tuia & Berne 2015 (verified; pre-2016 anchor for Besic)
- **Citation:** Grazioli, J., Tuia, D., Berne, A. (2015). Hydrometeor classification from polarimetric radar measurements: a clustering approach. *Atmospheric Measurement Techniques*, 8, 149–170. doi:10.5194/amt-8-149-2015.
- **Source:** **[FT]**
- **Method:** Unsupervised agglomerative hierarchical clustering with a spatial-smoothness constraint, giving 7 clusters that were then labelled by hand.
- **Inputs:** ZH, ZDR, KDP, ρHV and Δz (height above 0 °C). EPFL MXPol X band (Davos, Ardèche/HyMeX).
- **Skill:** Ice classes vs 2DVD on about 30 snowfall events: overall accuracy 49%, κ = 0.23.
- **Stated limitations (Conclusions):**
  - "The main limitations … are related to the manual interpretation of the content of the clusters."
  - Clusters are valid a priori only for the instrument used.
- **Relevance:** The root of the MeteoSwiss semi-supervised line (Besic et al. 2016, doi:10.5194/amt-9-4425-2016, already in radar-wow).

### 2.2 Besic et al. 2018, demixing (verified, MeteoSwiss/EPFL)
- **Citation:** Besic, N., Gehring, J., Praz, C., Figueras i Ventura, J., Grazioli, J., Gabella, M., Germann, U., Berne, A. (2018). Unraveling hydrometeor mixtures in polarimetric radar measurements. *Atmospheric Measurement Techniques*, 11, 4847–4866. doi:10.5194/amt-11-4847-2018.
- **Source:** **[FT]**
- **Method:** Class proportions per gate, from an exponential transform of distances to the Besic-2016 centroids.
- **Radars:** X band (MXPol) and the MeteoSwiss C-band radar at Plaine Morte.
- **Reference data:** MASC snowflake-camera classification on 6 Valais events.
- **Skill:** Synthetic de-mixing error at most 12.2%. Distribution match with the MASC improves in all 6 events.
- **Code:** On request.
- **Stated limitations:**
  - Implausible mixtures can be misidentified.
  - The MASC is not an ideal reference.
  - The study is "exploratory".
  - Future work: continuous classification and use of the mixtures in QPE (§5).
- **Relevance:** A natural next step for radar-wow's Besic implementation.

### 2.3 Wen et al. 2016, cluster-based HCA, subtropical Brisbane S band (verified)
- **Citation:** Wen, G., Protat, A., May, P. T., Moran, W., Dixon, M. (2016). A cluster-based method for hydrometeor classification using polarimetric variables. Part II: Classification. *Journal of Atmospheric and Oceanic Technology*, 33, 45–60. doi:10.1175/JTECH-D-14-00084.1. Part I: *JTECH* 32, 1320–1340 (2015), doi:10.1175/JTECH-D-13-00178.1.
- **Source:** **[Abs]**
- **Method:** Prototypes from K-means plus Gaussian-mixture EM clustering (Part I), used by a maximum-prototype-likelihood classifier and a Bayesian classifier.
- **Data:** **CP-2 S band, Brisbane**. Two hailstorms in November 2008.
- **Skill:** "Good agreement" with the NCAR fuzzy-logic classifier, but large differences for melting ice and ice crystals, which "will need to be studied further".
- **Relevance:** A subtropical data-driven HCA. It is not monsoon-tropical, contrary to my initial assumption.

### 2.4 Ribaud, Machado & Biscaro 2019, Brazilian tropical X band (verified)
- **Citation:** Ribaud, J.-F., Machado, L. A. T., Biscaro, T. (2019). X-band dual-polarization radar-based hydrometeor classification for Brazilian tropical precipitation systems. *Atmospheric Measurement Techniques*, 12, 811–837. doi:10.5194/amt-12-811-2019.
- **Source:** **[FT]**
- **Method:** Hierarchical clustering adapted from Grazioli, run separately for stratiform/convective and for wet/dry season.
- **Radar:** X band at Manacapuru, Amazon (GoAmazon / CHUVA).
- **Data:** 59 wet-season and 60 dry-season days in 2014.
- **Skill:** No in-situ validation. Agreement with fuzzy logic per cluster is 33–69%.
- **Data URLs:** chuvaproject.cptec.inpe.br; ARM archive.
- **Stated limitations:**
  - Needs "an extended dataset" and "in situ observations for validation".
  - Empirical solid/liquid threshold.
  - Liquid above the melting layer "needs further validation".
  - ZPHI correction may overcorrect ZDR.
  - Future work: add Doppler velocity.
- **Relevance:** The only data-driven **tropical** HCA found, and the closest analogue to IMD/ISRO X band.

### 2.5 Wang et al. 2017 (verified) and Wang, Shao & Ran 2019 (verified), CINRAD DL + fuzzy
- **Citations:**
  - Wang, …, Ran, …, Deng, …, Wang, … (2017). Study on deep-learning-based identification of hydrometeors observed by dual polarization Doppler weather radars. *EURASIP J. Wireless Commun. Netw.*, 2017, 173. doi:10.1186/s13638-017-0965-5.
  - Wang, …, Shao, …, Ran, … (2019). Identification of precipitation-clouds based on the dual-polarization Doppler weather radar echoes using deep-learning method. *IEEE Access*, 7, 12822–12831. doi:10.1109/ACCESS.2018.2867546.
- **Method:** A deep network produces an initial clustering, then fuzzy logic refines it. Uses Chinese S/C-band dual-pol data.
- **Gaps:** Labels are fuzzy-logic outputs, so the network cannot exceed its teacher. This limitation is shared by most supervised DL HCAs.

### 2.6 Lu & Kumar 2019, CNN HCA on NEXRAD (verified)
- **Citation:** Lu, Y., Kumar, J. (2019). Convolutional neural networks for hydrometeor classification using dual polarization Doppler radars. *2019 International Conference on Data Mining Workshops (ICDMW)*, 288–295. doi:10.1109/ICDMW.2019.00050.
- **Source:** **[FT]** (OSTI)
- **Method:** Patch-level CNNs (AlexNet, VGG, ResNet, DenseNet), one label per 4×30×30 patch.
- **Inputs / band:** ZH, ZDR, ρHV and KDP. S band, KVNX (Vance AFB), 2015–2019.
- **Labels:** NEXRAD HCA, reduced to 4 classes (ice crystals, dry snow, light/moderate rain, big drops).
- **Skill:**
  - ResNet-101 accuracy 93.7% on 9 future months, but monthly accuracy ranges from **58.8% (Nov) to 98.8% (Jul)**.
  - Ice crystals score only 25–54% and dry snow 19–56%.
- **Code:** github.com/YupingLu/Radar
- **Stated limitations (§V):**
  - "Availability of labeled data is a key bottleneck".
  - Seasonal variability and class imbalance.
  - Transfer learning to C/K/X-band ARM radars is proposed.

### 2.7 Guo et al. 2026, SPFANet (verified)
- **Citation:** Guo, …, Zhang, …, Lu, …, Wang, … (2026). SPFANet: A spatial polarization feature aggregation network for radar-based hydrometeor classification. *Atmosphere*, 17, 1018. doi:10.3390/atmos17101018.
- **Source:** **[FT]**
- **Method:** Segmentation network with a frozen CLIP encoder plus spatial and polarimetric aggregation modules. Uses a class-weighted loss.
- **Inputs / band:** ZH, ZDR and ρHV as a 3-channel image. KTLX Level-III, 0.5°.
- **Labels:** NOAA HCA, merged into 5 classes.
- **Skill vs HCA labels:**

| Model | Macro-F1 | Overall accuracy |
|---|---|---|
| SPFANet | 74.4% | 85.8% |
| DINOv2 | 64.2% | – |
| U-Net | 50.4% | – |

  - On KVNX 2025 (37,624 samples): Macro-F1 76.2%.
- **Code:** On request.
- **Stated limitations (§6):**
  - The metrics show "agreement with the NOAA reference labels rather than independent pixel-level validation".
  - Confusion persists in transition areas.
  - Future work: "stronger physical constraints".

### 2.8 Polls et al. 2026, X-band precipitation phase with RF (verified)
- **Citation:** Polls, …, Boudevillain, …, Udina, …, Ruiz, …, Garcia-Benadí, …, Busquets, …, Vernay, …, Bech, J. (2026). Precipitation phase classification with X-band polarimetric radar and machine learning using Micro Rain Radar and disdrometer data in Grenoble (French Alps). *Remote Sensing*, 18, 433. doi:10.3390/rs18030433. **[Abs]**
- **Method:** Random forest on X-band polarimetric variables plus temperature profiles (AROME is best), with labels from MRR and disdrometer. Four years of data.
- **Skill:** Beats two fuzzy-logic schemes. Temperature is the most important feature, followed by Z. The search snippet gave about 78% accuracy.
- **Stated gap:** "limitations persist in identifying mixed-phase precipitation due to its transitional nature and vertical variability". The authors also note that most schemes "have not been evaluated over long periods using real observational data". Météo-France-adjacent (AROME).

### 2.9 Tan, Chen & Chandrasekar 2026 (verified, IGARSS)
- **Citation:** Tan, H., Chen, H., Chandrasekar, V. (2026). Machine learning based hydrometeor classification for dual-polarization radar. *IGARSS 2026*, 4096–4099. doi:10.1109/IGARSS60577.2026.11730443.
- **Details:** Abstract not available. Listed as the most recent CSU/NOAA work. Not extracted.

### 2.10 Bogerd et al. (KNMI, EGU abstract; verified)
- **Citation:** Bogerd, L., Leijnse, H., Overeem, A., Uijlenhoet, R., van der Veen, … (2025). Hydrometeor classification using dual-polarized C-band Doppler weather radars: comparison to a dual-polarization Doppler … *EGU General Assembly abstract*. doi:10.5194/egusphere-egu24-1983.
- **Status:** Conference abstract only. A KNMI C-band HCA evaluation, flagged for follow-up.

### 2.11 Nizar et al. 2024, CloudSense (verified, India)
- **Citation:** Nizar, …, Ambuj, …, Singh, M., Vaisakh, …, Pandithurai, G. (2024). CloudSense: A model for cloud type identification using machine learning from radar data. *Applied Computing and Geosciences*, 24, 100209. doi:10.1016/j.acags.2024.100209. arXiv:2405.05988.
- **What it classifies:** **Cloud type, not hydrometeors.**
- **Method:** LightGBM with SMOTE on 41 VPR features from mobile X band at Mandhardev/Mahabaleshwar (HACPL), Jul–Aug 2018.
- **Labels:** 1,492 hand-labelled VPRs.
- **Skill:**
  - Balanced accuracy 0.80, F1 0.82.
  - Against a Williams-1995-type algorithm: 0.77 vs 0.69.
- **Stated limitations (§3.2, §4):** "limited sample size, data imbalance, relevance of features". Future work: train with more samples.
- **Relevance:** The only Indian radar ML classification paper found.

---

## 3. Velocity dealiasing with DL

### 3.1 Veillette et al. 2023 (verified)
- **Citation:** Veillette, M. S., Kurdzo, J. M., Stepanian, P. M., McDonald, J., Samsi, S., Cho, J. Y. N. (2023). A deep learning–based velocity dealiasing algorithm derived from the WSR-88D Open Radar Product Generator. *Artificial Intelligence for the Earth Systems*, 2(3). doi:10.1175/AIES-D-22-0084.1. arXiv:2211.13181.
- **Source:** **[FT]** (ar5iv)
- **Method:** U-Net that segments each pixel into fold number −2 to +2 or background, emulating the ORPG 2-D VDA.
- **Inputs / band:** S band. One tilt of aliased velocity plus its Nyquist velocity.
- **Training:**
  - ORPG-dealiased N0U, artificially re-folded, with the training Nyquist lowered by 10 m/s.
  - 427,491 images from 6,350 events (2017–2022), split by time. The Conclusion says ">100,000 PPIs", which is inconsistent with this.
- **Skill (ORPG as truth, Table 4):**

| Method | RMSE (m/s) | CSI | FAR | Run time |
|---|---|---|---|---|
| U-Net | 1.48 | 0.978 | 0.011 | 16–24 ms GPU |
| Py-ART region-based | 5.64 | 0.747 | 0.189 | 1.7 s CPU |

- **Other radars:** TDWR (C band), PX-1000 (X band) and Level-II were tested **qualitatively only**. Errors appeared in the tornadic core.
- **Code / weights:** github.com/mit-ll/unet-vda
- **Stated limitations (§§5–6):**
  - It emulates the ORPG and may learn its errors.
  - Fold numbers with |n| > 2 are excluded.
  - Only 1° azimuth spacing; no sector scans.
  - Non-WSR-88D validation is qualitative.
- **Stated future work:** Transfer learning to other radars, 4DD-style higher-dimensional dealiasing, probabilistic softmax output, and surrogates for other ORPG algorithms.

### 3.2 Kim & Cheong 2023 (verified)
- **Citation:** Kim, H., Cheong, B. L. (2023). Robust velocity dealiasing for weather radar based on convolutional neural networks. *Remote Sensing*, 15, 802. doi:10.3390/rs15030802. **[Abs]**
- **Method:** Dealiasing framed as per-pixel classification of the alias count with a CNN. Compared with a region-based method.
- **Motivation:** The "Doppler dilemma" is "more challenging at shorter wavelengths", which directly concerns C and X band.
- **Skill:** Similar to the region-based method on filled precipitation, and better on **sparse** echoes because the CNN sees the whole scan. In one sparse example the CNN scored 99.5/99.4/100% per alias class vs 77.9/67.8/84.4% for the baseline. **[FT]**
- **Training:** Simulated X-band fields (60 km range) made by aliasing NEXRAD velocity. 1,872 training scans from 5 radars (2018).
- **Code:** None; data on request.
- **Stated limitations:**
  - Small dataset, and the X-band data are synthetic rather than real.
  - Only 3 elevations; real all-elevation tests are future work.
  - About 80% of errors had the correct class as second choice. Recovering these would raise accuracy from 88.1% to 99.7% and is future work.

### 3.3 Li et al. 2026 (verified; non-DL comparator)
- **Citation:** Li, …, Dong, …, Zhao, …, Wang, … (2026). Weather radar velocity dealiasing with zero-isodop constraint and region segmentation. *IET Conference Proceedings*, 2025, 4763–4768. doi:10.1049/icp.2026.1536.
- **Relevance:** Abstract not available. Listed only as a recent classical baseline.

---

## 4. Melting layer / bright band with ML

### 4.1 Brast & Markmann 2020 (verified)
- **Citation:** Brast, M., Markmann, P. (2020). Detecting the melting layer with a micro rain radar using a neural network approach. *Atmospheric Measurement Techniques*, 13, 6645–6656. doi:10.5194/amt-13-6645-2020. **[FT]**
- **Method:** Feed-forward network (2 × 64 neurons, scikit-learn) on MRR-PRO K-band profiles of attenuated Z and Doppler velocity. Each input includes four earlier time steps.
- **Training:** 474 h of hand-labelled melting layers at two German sites (Hamburg, Hohenpeißenberg).
- **Skill:** Qualitative only. Agreement with 18 radiosondes is within about 320 m. No POD/FAR and no numeric comparison with earlier algorithms.
- **Code:** None ("data available upon request").
- **Stated limitations:**
  - Convective showers are hardest.
  - Snow produces near-surface clutter.
  - Wind, weak signal and failed dealiasing cause errors.
  - "no physical basis".
- **Stated future work:** Test in other climate regions, and improve dealiasing and post-processing.

### 4.2 Sanchez-Rivas & Rico-Ramirez 2021 (verified; baseline)
- **Citation:** Sanchez-Rivas, D., Rico-Ramirez, M. A. (2021). Detection of the melting level with polarimetric weather radar. *Atmospheric Measurement Techniques*, 14, 2873–2890. doi:10.5194/amt-14-2873-2021.
- **Method:** **Not ML.** Combines normalised profiles (ZH, ρHV and a gradient of V) and finds the layer by peak detection.
- **Radar:** Chenies C band, UK.
- **Skill:** RMSE about 200 m vs radiosondes over 25 events.
- **Stated limitations:**
  - Parameters k and w need tuning for each radar.
  - QVPs below 9° are unsuitable.
  - ZDR uncalibrated.
- **Data:** CEDA.
- **Relevance:** Classical baseline (Towerpy).

### 4.3 Ryzhkov & Krause 2022 (verified; physical baseline)
- **Citation:** Ryzhkov, A., Krause, J. (2022). New polarimetric radar algorithm for melting-layer detection and determination of its height. *Journal of Atmospheric and Oceanic Technology*, 39, 529–543. doi:10.1175/JTECH-D-21-0130.1.
- **Relevance:** The NSSL operational candidate that any ML melting-layer method should be compared with.

**Gap (search result):** I found no peer-reviewed DL (CNN/U-Net) melting-layer detector for scanning PPI/RHI weather radar data. ML melting-layer work is limited to vertically pointing radar (Brast 2020) and a TU Delft MSc thesis.

---

## 5. Infilling (blockage, blind zones) and super-resolution

### 5.1 Geiss & Hardin 2021, inpainting (verified)
- **Citation:** Geiss, A., Hardin, J. C. (2021). Inpainting radar missing data regions with deep learning. *Atmospheric Measurement Techniques*, 14, 7729–7747. doi:10.5194/amt-14-7729-2021. **[FT]**
- **Method:** U-Net++ trained with ℓ1 loss, compared with a conditional GAN (ℓ1 plus adversarial loss).
- **Scenarios:**
  - KaZR outages (16–168 s)
  - KaZR low-level blind zone
  - C-SAPR2 C-band PPI beam blockage (8–42°)
- **Data:** ARM CACTI, Argentina (subtropical deep convection). 1,500 C-SAPR2 PPIs with an 80/20 time split.
- **Skill:**
  - Both DL models beat linear interpolation, Laplace, Telea and Efros–Leung.
  - The ℓ1 CNN has the lowest pixel error: one-half to one-fifth of the baselines in the blind zone.
  - The CGAN gives the most realistic spectra.
- **Code:** doi:10.5281/zenodo.5643624. Sample outputs: doi:10.5281/zenodo.5744857.
- **Stated limitations:**
  - §4.5: "Developing CNN architectures better suited to working in polar" coordinates is future work.
  - §5: CGAN hallucination "could pose a danger" operationally.
  - §5: The pixel-accuracy vs realism trade-off is "a fundamental limitation of the inpainting problem".
  - §4.3: Checkerboard and linear artefacts.
  - §4.6: The CGAN ignored its noise input, so **uncertainty quantification** is future work.

### 5.2 Geiss & Hardin 2020, radar super-resolution (verified)
- **Citation:** Geiss, A., Hardin, J. C. (2020). Radar super resolution using a deep convolutional neural network. *Journal of Atmospheric and Oceanic Technology*, 37, 2197–2207. doi:10.1175/JTECH-D-20-0074.1.
- **Source:** **[FT]**
- **Method:** Dense-block U-Net (37 conv layers, MSE loss) for 4× and 8× super-resolution.
- **Data:** KLGX (S band) reflectivity regridded to 512×512 Cartesian. 25,478 training PPIs (2016–2017) and 11,381 test PPIs (2018).
- **Skill (MAE, dBZ):**

| Scale | Bicubic | CNN |
|---|---|---|
| 4× | 6.21 | 4.99 |
| 8× | 8.34 | 7.14 |

  - At 4×, SSIM 0.93 → 0.95.
- **Code:** github.com/avgeiss/nexrad_sr
- **Stated limitations:**
  - The Cartesian grid is coarser than native range resolution. Super-resolution in native polar coordinates is "a valuable area for future research" (§2).
  - Future work: other platforms (§5).

### 5.3 Tan & Chen 2023 (verified) and Tan, Chen & Lee 2025 (verified), cGAN beam-blockage correction
- **Citations:**
  - Tan, H., Chen, H. (2023). A conditional generative adversarial network for weather radar beam blockage correction. *IEEE Transactions on Geoscience and Remote Sensing*, 61, 1–14. doi:10.1109/TGRS.2023.3286181.
  - Tan, H., Chen, H., Lee, … (2025). Deep learning for weather radar beam blockage correction: Potential impacts on QPE over complex terrain in Northern California. *Artificial Intelligence for the Earth Systems*, 4(4). doi:10.1175/AIES-D-24-0111.1. **[Abs]**
- **Source:** 2023 **[FT]** (NSF PAR 10515757); 2025 **[Abs]**
- **Method (2023):** cGAN with a UNet++ generator and L1 + adversarial loss.
- **Inputs:** **Z, V and W plus a blockage mask, not polarimetric.**
- **Training (2023):**
  - Radars: KFWS (convective) and KDAX (stratiform). Top 10,000 cases per radar, May–Sep 2019–2021.
  - Synthetic blockage of 4°, 10°, 16° or random size; rotation and flip augmentation.
- **Skill (2023, POD/CSI/HSS at 15/25/35 dBZ):**
  - Same-regime cGAN > cross-regime cGAN > interpolation.
  - Skill falls nonlinearly with blockage width.
  - Interpolation is comparable for small stratiform gaps.
- **Skill (2025):** Northern California winter stratiform events vs disdrometers. Normalised standard error of QPE reduced by 39.7%.
- **Code:** None; parameters on request.
- **Stated limitations (2023 §V–VI):**
  - Rotated pseudo-observations lose range dependence.
  - More data are needed, including small events.
  - Real blocked areas have no truth, so gauge-based QPE validation is proposed. The 2025 paper does this.
  - **Regime-specific models do not transfer well.** Dual-model fusion is proposed.

### 5.4 Gong, Chen & Ni 2023 (verified)
- **Citation:** Gong, A., Chen, H., Ni, G. (2023). Improving the completion of weather radar missing data with deep learning. *Remote Sensing*, 15, 4568. doi:10.3390/rs15184568.
- **Source:** **[Abs]** plus snippets
- **Method:** DSA-UNet (dilated convolutions plus self-attention) on Yizhuang (Beijing) S-band reflectivity, warm seasons 2017–2019, with random sector masks.
- **Comparators:** Regression, bilinear interpolation and a UNet++ GAN. DSA-UNet is better on extremes and local detail.
- **Limitations (per snippet):** Slight underestimation of low values.
- **Follow-up:** EGU 2024 abstract, doi:10.5194/egusphere-egu24-3548.

### 5.5 Diffusion and GAN super-resolution (verified)
- **Citations:**
  - Shi, …, Geng, …, Wu, … et al. (2023). Radar-SR3: A weather radar image super-resolution generation model based on SR3. *Atmosphere*, 15, 40. doi:10.3390/atmos15010040.
  - Chen, H., Zhang, X., Liu, Y., Zeng, Q. (2019). Generative adversarial networks capabilities for super-resolution reconstruction of weather radar echo images. *Atmosphere*, 10, 555. doi:10.3390/atmos10090555.
  - He, …, Zhou, … et al. (2025). DiffSR: Learning radar reflectivity synthesis via diffusion model from satellite observations. *ICASSP 2025*. doi:10.1109/ICASSP49660.2025.10888161.
- **Radar-SR3 [FT]:**
  - Data: 16 → 128 px, 3 km CAPPI from the Jiangsu S-band mosaic. 31,122 samples; high-resolution targets made by **downsampling**.
  - Skill (PSNR / SSIM): Radar-SR3 21.77 / 0.885, bicubic 14.28 / 0.582, SRGAN 8.82.
  - Data are confidential and no code is released.
  - Stated limitation (§5): slow training and inference; DDIM suggested.
- **DiffSR:** Argues that MSE-trained models over-smooth.
- **Gap:** Image-space metrics (PSNR/SSIM) are not tied to rainfall or QPE skill. Diffusion models hallucinate. No calibrated uncertainty is reported.

---

## 6. Calibration and attenuation correction with ML

### 6.1 Yang et al. 2023, LightGBM X-band attenuation (verified)
- **Citation:** Yang, …, Feng, …, Guan, …, Wu, …, Wang, …, Li, … (2023). X-band radar attenuation correction method based on LightGBM algorithm. *Remote Sensing*, 15, 864. doi:10.3390/rs15030864.
- **Source:** **[FT]**
- **Method:** LightGBM maps 9 X-band dual-pol features to collocated S-band Z, which is treated as truth ("attenuation of the S-band radar is ignored").
- **Radars:** Shouxian X band and Hefei S band, July 2021, 331,250 matched samples.
- **Skill:**
  - Correlation with S-band Z: r 0.61 before correction → 0.65 after. ZH-only method 0.63; ZH–KDP 0.64.
  - QPE error reduced by 39.88% over 1,204 gauges, more than either baseline.
  - Avoids over-correction near the antenna.
- **Code / data:** Not public.
- **Stated limitations (§4):** "further testing will be needed". One month and one radar pair.
- **Further gap:** Needs a collocated S-band radar, whose own calibration and beam-mismatch errors pass into the truth.

### 6.2 Geng & Liu 2023, S-band-constrained attenuation for X-band PAR (verified; NOT ML)
- **Citation:** Geng, …, Liu, … (2023). Study on attenuation correction for the reflectivity of X-band dual-polarization phased-array weather radar based on a network with S-band weather radar. *Remote Sensing*, 15, 1333. doi:10.3390/rs15051333. **[FT]**
- **Method:** Linear programming fits rain-type-dependent γ = A_H/K_DP for ZPHI/DP correction, constrained by S band. Two X-band PARs in South China.
- **Skill:** In heavy-attenuation regions, mean deviation goes from −17.3 dB to −0.13 dB. Over all gates there is no gain over constant γ.
- **Stated limitations (§4):**
  - The wide X-PAR beam over-smooths in azimuth.
  - Mismatch between the two radars.
  - Only suited to large-scale systems.
- **Status:** Listed for completeness only; it does not count toward the ML papers.

### 6.3 Tyagi & Das 2026, ML calibration-bias tracking (verified; India-relevant)
- **Citation:** Tyagi, …, Das, … (2026). A machine learning-based framework for bias correction of Doppler weather radar observations. *IEEE Geoscience and Remote Sensing Letters*, 23, 1–5. doi:10.1109/LGRS.2026.3667319. **[Abs]**
- **Affiliation:** IIT Indore.
- **Method:** XGBoost models the **Z calibration bias** from ground-radar minus spaceborne-radar (GPM-type) reflectivity plus range, azimuth and elevation. An offline pretrained model is combined with incremental online learning so it can follow bias that drifts over time.
- **Skill:** Reduced bias and scatter in radar–gauge comparisons over a ~10,000 km² overlap. "Consistently outperforms" the traditional iterative method. No numbers were found.
- **Radar:** Not confirmed. The group's earlier URSI-2024 work used the Agartala C-band DWR together with GPM-DPR.
- **Relevance:** **The only ML calibration-monitoring paper found.**
- **Code:** Not found.

### 6.4 XCORnet (Zhang et al. 2026, Plateau Meteorology)
- **Status:** Transformer X-band attenuation correction using Beijing S-band as reference. The DOI given in the search result (10.7522/j.issn.1000-0534.2025.00089) was **not** verified through Crossref, so it is excluded from the counts.

### 6.5 ZDR / Z calibration monitoring with ML
- **Finding:** Apart from Tyagi & Das 2026 (Z bias against spaceborne radar), I found **no** peer-reviewed ML method for **ZDR** calibration or monitoring.
- **State of the art:** Physical methods such as birdbath, sun, light rain and self-consistency. See Frech & Hubbert 2020, *Atmospheric Measurement Techniques*, 13, 1051–1069, doi:10.5194/amt-13-1051-2020 (verified), already covered in survey 01.

---

## (a) Synthesis: recurring gaps

1. **Labels are the bottleneck, and most supervised DL copies a teacher.**
   - DL HCAs train on fuzzy-logic HCA output: Lu & Kumar 2019, Wang 2017/2019, SPFANet 2026.
   - DL dealiasing trains on ORPG output: Veillette 2023.
   - MistNet trains on dual-pol thresholds.
   - None of these can exceed the teacher where the teacher fails.
   - The few independent-truth studies use MRR or disdrometer labels (Polls 2026, Brast 2020) or synthetic mixtures (Husnoo 2021, Bölz 2026).
2. **Single radar, single network, single band.**
   - Yang 2026: one Guangzhou radar.
   - Jatau 2021: one training radar (KTLX).
   - Li 2023: CNN is "site specific and radar specific".
   - Brast 2020: two sites. CloudSense: one site and one season. Keem 2026: one development radar ("warrants further investigation").
   - Tan & Chen 2023: regime-specific cGANs transfer poorly.
   - Lu & Kumar 2019: monthly accuracy from 59% to 99%, so seasons do not transfer either.
   - Cross-band claims, such as Veillette's TDWR/PX-1000 tests, are qualitative only.
   - KNMI explicitly declines ML because of training-set dependence (Overeem 2025).
3. **Evaluation is thin.**
   - Bölz 2026: 5 labelled sweeps.
   - Brast 2020: qualitative only.
   - Yang 2026: no per-echo-type scores.
   - No shared benchmark exists for radar QC.
4. **Tropical and monsoon regimes are under-represented.**
   - The only data-driven tropical HCA is Ribaud 2019 (Amazon, X band, with no in-situ validation). Wen 2016 is subtropical Brisbane S band.
   - The only Indian ML papers found are CloudSense (cloud type) and Tyagi & Das 2026 (Z bias).
   - There is no Indian ML clutter, biology or dust classifier (also noted in survey 04).
5. **C and X band lag S band.** Most DL QC is S band (NEXRAD, CINRAD). Kim & Cheong 2023 note that dealiasing is harder at short wavelengths, and attenuation interacts with QC.
6. **Polar geometry is ignored.** Most CNNs work on Cartesian images. Geiss & Hardin call for polar-native architectures in both 2020 (§2) and 2021 (§4.5). MistNet suggests volumetric models.
6b. **Signal-level information is unused.** Li 2023 shows that I/Q-derived discriminants raise clutter CSI from 0.85 to 0.90 for the CNN, and Keem 2026 notes that Level II lacks this information. Almost all DL QC uses moments only.
7. **No uncertainty and hallucination risk.** GAN and diffusion infill and SR give a single sample with no calibrated uncertainty (Geiss & Hardin 2021 §4.6 and §5; Radar-SR3; DiffSR).
8. **Mixtures and transitions.**
   - Mixed phase stays poorly classified (Polls 2026).
   - Melting-layer DL for scanning radar is essentially absent.
   - Demixing (Besic 2018) has not been brought into DL.
9. **Single-pol legacy archives.** Only Wang 2024 (GRU) and the Z-only result in Yang 2026 address them. These matter for older IMD DWRs.
10. **Sea clutter, AP, RLAN and sun spikes.**
    - No DL study targets RLAN or sun spikes. Searches found only rule-based approaches (e.g. IMGW RADVOL-QC).
    - Sea clutter under AP remains a stated operational problem (Overeem 2020).

## (b) Research opportunities for radar-wow

1. **Synthetic-mixture QC training generalised across bands.** Extend the Bölz 2026 and Husnoo 2021 recipe (clean weather plus dry-day clutter) into a band- and network-agnostic generator inside radar-wow, using ODIM, NEXRAD, IRIS and IMD readers. Train one U-Net and test it across S, C and X band and across networks. *Addresses gaps 1, 2 and 5 (Bölz reviewers; Overeem 2025; Keem 2026 claim).*
2. **Polar-native QC and infill network.** Use azimuth-periodic convolutions on native (range, azimuth, elevation) grids, as Geiss & Hardin 2021 §4.5 call for. *Gap 6.*
3. **Open radar-QC benchmark.** Publish a small multi-network labelled set (NEXRAD, OPERA, IMD) with per-echo-type labels: clutter, AP, sea, biology, RLAN, sun, wind farm. *Gap 3 (Yang 2026 RC1; Bölz 2026; no shared benchmark).*
4. **Tropical and monsoon HCA via semi-supervised clustering, then DL.** Run radar-wow's Besic implementation on IMD/ISRO S/C/X-band data to obtain regime-specific centroids, as Ribaud 2019 did for the Amazon and Wen 2016 did for Brisbane. Lu & Kumar 2019 explicitly name transfer to C/X band as open. Use those as pseudo-labels for a segmentation network, and add Besic 2018 demixing outputs as soft targets. *Gaps 1, 4 and 8.*
5. **Teacher-free labels from independent sensors.** Use MRR, disdrometer and ERA5/IMDAA temperature profiles as labels for phase classification and melting-layer detection, following Polls 2026 and Brast 2020. India has MRRs at IITM sites. *Gaps 1 and 8.*
6. **A DL melting-layer detector on QVPs and PPIs,** benchmarked against Ryzhkov & Krause 2022 and Sanchez-Rivas 2021, with radiosonde and MRR verification. *Gap 8; Brast 2020 future work ("other climate regions").*
7. **Dealiasing for C/X band and sparse echoes.** Start from the open mit-ll/unet-vda weights and fine-tune on self-consistent truth: dual-PRF and staggered-PRT, or synthetic folding of unambiguous velocities. This avoids ORPG-teacher bias. Add a top-2 / probabilistic fold output, which Kim & Cheong found would lift accuracy from 88% to 99.7% and Veillette lists as future work. Support |n| > 2 for low-Nyquist C/X radars. *Gaps 1 and 5.*
8. **Uncertainty-aware infill.** An ensemble or diffusion infill model with calibrated spread, plus a "do-not-trust" mask, for beam blockage and cone of silence. Evaluate on QPE, not PSNR, as Tan 2025 did. *Gap 7 (Geiss & Hardin §4.6 and §5).*
9. **Single-pol legacy QC.** A Z/V/W-only model distilled from a dual-pol teacher, in the MistNet style, so dual-pol-era labels can be used on single-pol IMD archives. *Gap 9 (Yang 2026 Z-only result; Wang 2024).*
10. **RLAN, sun-spike and interference detector.** A radial-structure CNN or 1-D model trained on synthetic spikes injected into clean data. No DL literature exists for this. *Gap 10.*
11. **ML calibration monitoring.** Anomaly detection on network-wide ZDR and Z statistics (light-rain ZDR, cross-radar overlap, sun) to flag drift. There is no prior ML work, and it complements the Frech & Hubbert 2020 physical monitoring. *Section 6.5 gap.*
12. **Biology and dust classifier for South Asia.** Fine-tune MistNet-style segmentation on IMD summer and pre-monsoon cases (insects, birds, dust storms), using Dark Ecology 2026 labels for pretraining. *Gap 4 (survey 04 gap; Jatau 2021 S-band-only).*

## (c) Open code and weights usable now

| Method | Availability | Use in radar-wow |
|---|---|---|
| MistNet (Lin 2019) | Code and weights: github.com/darkecology/wsrlib; PyTorch port github.com/adokter/MistNet; inside vol2bird/bioRad | Biology masks on S band. Unvalidated on C/X band outside the US. |
| Veillette 2023 U-Net VDA | **github.com/mit-ll/unet-vda** (code, weights, sample data) | Ready-to-test dealiasing baseline (S band). Fine-tune for C/X. |
| Geiss & Hardin 2020 super-resolution | github.com/avgeiss/nexrad_sr | Super-resolution baseline. |
| Geiss & Hardin 2021 inpainting | Code doi:10.5281/zenodo.5643624; sample outputs doi:10.5281/zenodo.5744857 | Infill baseline. Retrain on target radars. |
| Lu & Kumar 2019 HCA CNN | github.com/YupingLu/Radar | HCA-emulation baseline. |
| Roost detection (Cheng 2020; Perez 2024) | github.com/darkecology/roost-system, roost-dataset, wsrdata | Biological-object detection plus labelled data. |
| Chilson 2019 roost CNN | github.com/carmenchilson/BirdRoostDetection (MIT) | Minor. |
| Dark Ecology dataset (2026) | github.com/darkecology/darkeco-dataset; Zenodo (CC BY 4.0) | Biology profiles from 1995 to 2025 for pretraining and validation. |
| Lukach 2022 data | CEDA doi:10.5285/ffc9ed384aea471dab35901cf62f70be | X-band insect QVP data. |
| wradlib fuzzy echo classification (Overeem 2020 baseline) | Open source | Non-ML baseline for any ML QC. |
| Bölz 2026, Keem 2026, Tan & Chen cGAN, WTC CNNs, SPFANet, Li 2023, Kim & Cheong 2023, Yang 2023 LightGBM, Radar-SR3 | Not public (on request or confidential) | Reimplement from the papers. |

**Excluded (DOI not verified via Crossref):** XCORnet (Plateau Meteorology 2026), the Hosseini et al. 2026 EGUsphere melting-layer preprint, the Berndsen TU Delft thesis, and the Met Office wind-turbine CNN slides.
