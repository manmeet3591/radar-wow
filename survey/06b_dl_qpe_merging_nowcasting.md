# Survey 06b: Deep learning and modern ML for radar QPE, merging, mosaicking, nowcasting and snow (2016–2026)

*Survey date: 2026-12-04. Scope: ML/DL methods for (1) radar QPE, including DSD retrieval; (2) radar–gauge, radar–satellite and radar–PWS merging, plus ML-based VPR correction; (3) multi-radar mosaicking and ML quality indices; (4) precipitation nowcasting and its benchmarks; (5) snowfall and precipitation type. The aim is to find gaps that radar-wow can fill for Indian monsoon radars with AWS gauges.*

This file adds to `04_ml_verification_india_data.md` (Part A) and does not replace it. The two overlap on RainForest, RQPENet/StarNet, Yo 2021, Osborne 2023, QPENet, CNGAT and RadarGaugeNet. Here the emphasis is on **stated gaps and limitations** and on **nowcasting**, which survey 04 left out.

## 0. How the items were checked

- **Verified (DOI).** Every DOI below was resolved through the Crossref REST API (`api.crossref.org/works/<doi>`) on 2026-12-04. Title, first author and year matched.
- **Verified (arXiv).** Every arXiv id was resolved through the arXiv export API (`export.arxiv.org/api/query?id_list=`). Title and first author matched.
- **URL only.** Items with no DOI or arXiv id (PMLR, NeurIPS datasets, ECMWF newsletter) are marked this way.
- **Limitations text.** "Gaps / limitations" give the authors' own stated limitations as a close paraphrase, with at most one short quote.
  - Where only the abstract could be read (paywall), the entry says **[abstract only]**.
  - Where the gap is my inference and not the authors' statement, it says **[inferred]**.
- **Numbers.** Skill numbers come from the paper text or abstract. Recheck them before quoting in a publication.
- **Excluded.** Items I could not verify are not included, e.g. Kumar et al. 2024 (Bhopal ConvLSTM), which is known only from a secondary citation.

Abbreviations:
- **AWS**: automatic weather station
- **PWS**: personal weather station
- **KED**: kriging with external drift
- **CSI / FSS / CRPS**: critical success index / fractions skill score / continuous ranked probability score
- **DSD**: drop size distribution
- **VPR**: vertical profile of reflectivity

---

## 1. Radar QPE with ML/DL

### 1.1 Tree ensembles and MLPs on polarimetric features

**[Q1] Wolfensberger, D., Gabella, M., Boscacci, M., Germann, U., Berne, A. (2021). RainForest: a random forest algorithm for quantitative precipitation estimation over Switzerland.** *AMT* 14, 3169–3193. doi:10.5194/amt-14-3169-2021. **Verified.**
- **Method:** Random forest (15 trees, depth 20).
  - Radar observations aloft are projected to the ground with altitude-dependent weights.
  - A spline-based CDF bias correction is applied to the output.
- **Inputs, band, region:**
  - C band: Zh, Zv, KDP, ρhv, spectrum width, radar fractions.
  - COSMO temperature, visibility, altitude.
  - Five MeteoSwiss radars; Alpine terrain.
- **Data and labels:**
  - About 288 SwissMetNet gauges, 2016–2019 (about 3.3 M 10-min observations).
  - Cross-validation split by whole events.
- **Skill:** Lower error and bias than the operational RZC (Z = 316R^1.5), especially for heavy and solid or mixed precipitation. Better in 5 of 6 case events.
- **Code:** github.com/MeteoSwiss/rainforest (`rainforest-mch`). Quasi-operational at MeteoSwiss.
- **Gaps:**
  - Weak precipitation is overestimated even after the bias correction: "Further work is required to improve its capability to predict weak precipitation".
  - Without polarimetric inputs it is no better than RZC.
  - Needs periodic retraining.
  - The output is meant to feed CombiPrecip (gauge–radar co-kriging), not to replace it.

**[Q2] Hassan, D., Isaac, G.A., Taylor, P.A., Michelson, D. (2022). Optimizing radar-based rainfall estimation using machine learning models.** *Remote Sens.* 14, 5188. doi:10.3390/rs14205188. **Verified.**
- **Method:** Decision-tree, RF and gradient-boosting (GB) classifiers. For each radar bin they choose the best of R(Z), R(Z,ZDR) and R(KDP).
- **Data:**
  - Trained on C-band King City radar and a GEONOR gauge (Toronto), summers 2011–12, 263 samples.
  - Tested on the Exeter radar and a tipping bucket, 2016.
- **Skill:** GB hourly RMSE 1.66 mm vs 2.09 for Marshall–Gunn. NSE 0.76 vs 0.62.
- **Code:** Data and trained models at doi:10.5281/zenodo.6979720.
- **Gaps:**
  - More samples are needed.
  - Undercatch of the validation gauge was not corrected.
  - Data were hand-vetted for virga, anomalous propagation and bright band, so the method assumes upstream QC.
  - The ML models overshoot seasonal totals (124–141 %).
- **Note:** A "selector over physical estimators" design like this fits radar-wow's `SyntheticRainRate` directly.

**[Q3] Chen, H., Chandrasekar, V., Tan, H., Cifelli, R. (2019). Rainfall estimation from ground radar and TRMM precipitation radar using hybrid deep neural networks.** *GRL* 46, 10669–10678. doi:10.1029/2019GL084771. **Verified.**
- **Method:** Two-stage MLP.
  - MLP-1: ground S-band Z profiles at 1–4 km → gauge rain.
  - MLP-2: TRMM PR (Ku) → MLP-1 output. The ground radar is the "bridge" between gauge and spaceborne scales.
- **Region and data:** KMLB, Florida, 2009, with an extra test year in 2013.
- **Skill:** Against PR 3A25/3A26, regional NMD 14.7 % and correlation 0.89.
- **Code:** None.
- **Gaps:** Zonal means are biased high at higher latitudes. The authors attribute this to a Florida-trained model that represents low-latitude rain better (a climate-transfer limit).

**[Q4] Chen, H., Chandrasekar, V., Cifelli, R., Xie, P. (2020). A machine learning system for precipitation estimation using satellite and ground radar network observations.** *IEEE TGRS* 58, 982–994. doi:10.1109/TGRS.2019.2942280. **Verified.**
- **Method:** Deep MLP fusing GEO infrared and LEO passive microwave (CMORPH-regridded). Labels are X-band CASA dual-pol R(KDP) QPE.
- **Region and data:** Dallas–Fort Worth; 14 events (2014–15), about 1.15 M pairs.
- **Skill:** Beats CMORPH in NSE and rain-rate distribution.
- **Code:** None.
- **Gaps:** An initial urban demonstration. The authors say "more case studies and extensive evaluation over different climate regions" are needed.
- **Note:** This is a template for using ground radar as the teacher for satellite QPE in radar-gap regions of India.

### 1.2 CNNs and 3-D CNNs on radar volumes or mosaics

**[Q5] Yo, T.-S., Su, S.-H., Chu, J.-L., Chang, C.-W., Kuo, H.-C. (2021). A deep learning approach to radar-based QPE.** *Earth Space Sci.* 8, e2020EA001340. doi:10.1029/2020EA001340. Also arXiv:2402.09846. **Verified.**
- **Method:** "Volume-to-point" CNN, one model per gauge. Input is 1 h (6 frames) of the QPESUMS maximum-reflectivity mosaic over Taiwan.
- **Data and labels:** 45 Central Weather Bureau gauges (Taipei). Trained 2013–15, tested 2016.
- **Skill:**
  - Mean RMSE 1.86 vs 1.90 mm/h for operational Z–R (not significant).
  - Hit rate for ≥30 mm/h is 0.80 vs 0.34, but the false-alarm rate rises.
- **Code:** OSF osf.io/pkxu6 (features, gauge data).
- **Gaps:**
  - A model for one gauge cannot be applied to another, so it works only where history exists.
  - Learned features are hard to interpret.
  - Future work: add NWP wind and temperature, and extend to QPF.

**[Q6] Wei, C.-C., Hsieh, P.-Y. (2020). Estimation of hourly rainfall during typhoons using radar mosaic-based convolutional neural networks.** *Remote Sens.* 12, 896. doi:10.3390/rs12050896. **Verified.**
- **Method:** Two networks on Central Weather Bureau radar mosaics over Taiwan: a CNN (RMCNN) and an MLP (RMMLP).
- **Labels:** Hourly typhoon rain at 3 gauges (Hualien, Sun Moon Lake, Taichung).
- **Skill:** Relative RMSE 0.71 vs 1.03 for Marshall–Palmer and 1.39 for a station-fitted Z–R.
- **Code:** None.
- **Gaps [abstract only]:**
  - All models underestimate peaks.
  - Large divergence at mountain stations, i.e. terrain effects are unresolved.

**[Q7] Zhang, Y., Bi, S., Liu, L., et al. (2021). Deep learning for polarimetric radar quantitative precipitation estimation during landfalling typhoons in South China.** *Remote Sens.* 13, 3157. doi:10.3390/rs13163157. **Verified.**
- **Method:** QPENet, an Inception-style multiscale CNN.
- **Inputs:**
  - Zh, ZDR and KDP from the 4 lowest tilts of the Guangzhou S-band CINRAD, at 15–100 km range.
  - Patches of 13², 25² and 41² bins around each gauge.
- **Labels and data:** About 1,060 AWS. Trained on 11 typhoons (2017–19); tested on typhoon Merbok.
- **Skill:**
  - All rates: RMSE 1.75 vs 2.87 mm/h for a DSD-fitted relation.
  - Rain ≥30 mm/h: RMSE 16.0 vs 30.0.
- **Code:** None.
- **Gaps:**
  - Strongly affected by radar data quality. ZDR and KDP noise at light rain gives a large bias ratio, and the DSD baseline wins below 5 mm/h.
  - Training and test sets are small.
  - Needs more types of severe event.
  - Hydrometeor drift under strong wind is not modelled.
- **Note:** The closest analogue to Indian monsoon or cyclone landfall (S band, AWS labels).

**[Q8] Li, W., Chen, H., Han, L. (2023). Polarimetric radar quantitative precipitation estimation using deep convolutional neural networks (RQPENet).** *IEEE TGRS* 61, 1–11. doi:10.1109/TGRS.2023.3280799. **Verified.**
- **Method:** Four CNN variants: dense-block D1/D2, RepVGG and ResNet.
- **Inputs:** Z, ZDR and KDP at the 2 lowest tilts, KMLB S band, within 150 km.
- **Data and labels:** South Florida Water Management District gauges. Trained 2016–18, tested 2019.
- **Skill:**
  - D1 hourly RMSE 2.68 mm.
  - CSI at 5 mm is 0.73 vs 0.64 for R(KDP) and 0.39–0.51 for Z–R relations.
- **Code:** On request.
- **Gaps:** None explicit. One radar and one climate **[inferred]**.

**[Q9] Li, W., Chen, H., Han, L., Lee, W.-C. (2024). StarNet: a deep learning model for enhancing polarimetric radar QPE.** *IEEE TGRS* 62, 1–13. doi:10.1109/TGRS.2024.3426532. **Verified.**
- **Method:** 3-D "star" CNN with attention over successive volumes. Adds a **height-prior** channel and a reweighted B-Huber loss for the heavy-rain tail.
- **Data:** As [Q8].
- **Skill:** Hourly RMSE 2.63 mm. At 7.6 mm/h, RMSE 4.52 vs 6.17 for R(KDP) and 8.8–9.5 for Z–R. The ablation confirms both the prior and the loss help.
- **Code:** None found.
- **Gaps:** Framed as remedies for range and attenuation effects, missing spatio-temporal context and long-tail imbalance. No future work stated.

**[Q10] Li, W., Chen, H., Han, L. (2024). Improving explainability of deep learning for polarimetric radar rainfall estimation.** *GRL* 51, e2023GL107898. doi:10.1029/2023GL107898. **Verified.**
- **Method:** DQPENet with SHAP and permutation importance.
- **Finding:** Lowest-tilt Z and KDP, and bins nearest the gauge, dominate.
- **Gaps [abstract only]:** Not obtained.
- **Note:** Supports feeding physically derived features to ML.

**[Q11] Wang, Y., Chen, H. (2024). General capability of an adaptive learning model for dual-polarization radar rainfall mapping.** *IGARSS 2024*, 5567–5570. doi:10.1109/IGARSS53475.2024.10642359. **Verified.**
- **Method:** ShuffleNet CNN on 9×9 patches of Z, ZDR and KDP plus a distance channel.
- **Data:** Trained on KMLB (Florida); tested zero-shot on KTLX (Oklahoma) against MADIS and Little Washita gauges.
- **Skill:** Lower RMSE than Z–R and the WSR-88D dual-pol algorithm.
- **Code:** None.
- **Gaps:**
  - Only 3 test events.
  - No fine-tuning baseline.
  - The "strong generalisation" claim is therefore weakly supported **[inferred]**.

**[Q12] Osborne, A.P., Zhang, J., Simpson, M.J., Howard, K.W., Cocks, S.B. (2023). Application of machine learning techniques to improve MRMS precipitation estimates in the western United States.** *AIES* 2. doi:10.1175/AIES-D-22-0053.1. **Verified.**
- **Method:** CNN on small grids of 13 MRMS fields around each point.
  - Fields: SHSR, VIL, **RQI**, CREF, bright-band top and bottom, and Z at isotherms.
- **Labels:** MADIS hourly gauges plus MRMS Q3MS. Cool-season training.
- **Skill:**
  - March 2020 atmospheric river: bias −41 % → −2 %, MAE −32 %.
  - Cool season 2021: bias 20–40 % lower than MRMS.
  - Fills radar-coverage gaps.
- **Code:** None.
- **Gaps:**
  - Worse than MRMS in the warm season, with strong overestimation in scattered convection, because training was cool-season only.
  - Bright-band contamination causes overestimates.
  - Hourly aggregation wastes the 2-min input; an LSTM is suggested.
- **Follow-up:** Osborne et al. 2026, *AIES* 5, doi:10.1175/AIES-D-24-0013.1 (**verified**), optimises the approach.

**[Q13] Peng, X., Li, Q., Jing, J. (2022). CNGAT: a graph neural network model for radar quantitative precipitation estimation.** *IEEE TGRS* 60, 1–14. doi:10.1109/TGRS.2021.3120218. **Verified.**
- **Method:** Graph attention network with categorical node types (strong vs weak echo).
- **Data:** East China radar network plus gauges, 2017–18.
- **Skill:** Higher precision and detection than Z–R and earlier data-driven methods; reduces underestimation at high rain rates.
- **Code:** None.
- **Gaps [abstract only]:** Not obtained.

**[Q14] Moraux, A., Dewitte, S., Cornelis, B., Munteanu, A. (2021). A deep learning multimodal method for precipitation estimation.** *Remote Sens.* 13, 3278. doi:10.3390/rs13163278. **Verified.**
- **Method:** Encoder–decoder CNN that jointly predicts rain probability and rate at 2 km.
- **Inputs:** Sparse gauges, OPERA C-band composite and SEVIRI infrared, over Belgium, the Netherlands, Germany and the North Sea.
- **Data:** 2015–19.
- **Skill:**
  - RMSE 1.49 vs 1.87 mm/h for OPERA, and 1.14 vs 1.79 for RADOLAN YW.
  - Gauges plus radar give most of the gain; the satellite helps over the sea.
- **Code:** None.
- **Gaps:**
  - Needs gauges and retraining for each new area (satellite viewing geometry).
  - Future work: Europe-wide, nowcasting, accumulation-focused training.

**[Q15] Hilburn, K.A., Ebert-Uphoff, I., Miller, S.D. (2021). GREMLIN: neural-network synthetic radar reflectivity from GOES-R.** *JAMC* 60, 3–21. doi:10.1175/JAMC-D-20-0084.1. **Verified.**
- **Method:** U-Net from GOES-16 ABI and GLM to MRMS composite Z, with explainable-AI analysis.
- **Code:** See survey 04.
- **Note:** Template for an INSAT-3DR/3DS → radar fallback where radars are down.

### 1.3 Disdrometer-trained DSD retrieval and dual-pol rain relations

**[Q16] Ho, et al. (2023). Improving polarimetric radar-based drop size distribution retrieval and rain estimation using a deep neural network.** *J. Hydrometeor.* 24, 2057–2073. doi:10.1175/JHM-D-22-0166.1. **Verified.**
- **Method:** DNN from Z and ZDR to DSD parameters and R.
- **Data:** Trained on a 2DVD disdrometer (Kessler Field Station, Oklahoma, 2006–17).
- **Skill:** Rain-rate bias 3.3 % vs 50.1 % for the empirical formula; up to 5 % lower RMSE under model error.
- **Code:** None.
- **Gaps [abstract only]:** One site and one climate **[inferred]**.

**[Q17] Zhu, et al. (2024). Raindrop size distribution (DSD) retrieval from polarimetric radar observations using neural networks.** *Atmos. Res.* 310, 107638. doi:10.1016/j.atmosres.2024.107638. **Verified.**
- **Method:** LSTM retrieval of D0, log Nw and μ.
- **Data:** Chilbolton (UK) radar plus a laser-disdrometer network.
- **Skill:** NSE for D0 0.93 → 0.95 and for Nw 0.70 → 0.93 vs polynomial fits. Gains also hold in temporal and spatial transfer tests.
- **Code:** None.
- **Gaps [abstract only]:** Not obtained.

**[Q18] Conrick, R., Zagrodnik, J.P., Mass, C.F. (2020). Dual-polarization radar retrievals of coastal Pacific Northwest raindrop size distribution parameters using random forest regression.** *JTECH* 37, 229–242. doi:10.1175/JTECH-D-19-0107.1. **Verified.**
- **Method:** Random forest vs nonlinear regression for D0, LWC and R.
- **Data:** NPOL S band plus PARSIVEL2 disdrometers, OLYMPEX 2015/16, orographic.
- **Skill:** RF is more accurate and captures the regime of many small drops.
- **Code:** None.
- **Gaps [abstract only]:** Not obtained.

**[Q19] Ladino-Rincon, A., et al. (2025). Droplet size distribution retrieval from dual-frequency precipitation radar measurement using a deep neural network.** *JTECH* 42, 1549–1566. doi:10.1175/JTECH-D-25-0004.1. **Verified.**
- **Method:** DNN on GPM DPR (Ku, Ka, DFR and Ka specific attenuation), trained on CAMP2Ex in-situ PSDs. CAMP2Ex is a tropical maritime campaign over the Philippines.
- **Skill:** The 3-input DNN has MAE 1.7 mm/h vs 6.2 for GPM-operational.
- **Code:** github.com/aladinor/Ladino_et_al_2025_DNN_PSD_retrieval (Zenodo 15079675).
- **Gaps:** Only two independent observables, so simplifying assumptions remain.
- **Note:** The only tropical-trained DSD network found. Relevant for GPM-DPR cross-checks of Indian radars.

---

## 2. Radar–gauge, radar–satellite and radar–PWS merging; ML VPR correction

**[M1] Sarafian, et al. (2025). RadarGaugeNet: radar-rain-gauge-based AI architecture for real-time QPE.** *IEEE TGRS* 63, 1–15. doi:10.1109/TGRS.2025.3640078. **Verified.**
- **Method:** Encoder–decoder CNN that learns spatially varying radar error. Supervised only by real-time gauges.
- **Data:** About 10 years of Israel Meteorological Service radar data.
- **Skill:** Better precision, recall and RMSE across climate and terrain regimes. The biggest gains are in areas with poor radar coverage.
- **Code:** None.
- **Gaps [abstract only]:**
  - Not obtained.
  - No comparison numbers against conditional merging or KED in the abstract **[inferred]**.

**[M2] Li, Peng, Wang (2025). Radar–gauge merging of hourly rainfall based on the multisource spatial merging network model (MSMN).** *JTECH* 42, 729–741. doi:10.1175/JTECH-D-23-0110.1. **Verified.**
- **Method:** Gauge interpolation, then a neural network corrects the interpolation error using radar Z at the target, with a custom loss that targets areas of large interpolation error.
- **Region:** Yangtze basin.
- **Skill:** Beats single- and dual-source methods, especially for intense rain.
- **Code:** None.
- **Gaps [abstract only]:** Not obtained.

**[M3] Zhang, et al. (2022). Multi-source precipitation data merging for heavy rainfall events based on cokriging and machine learning methods.** *Remote Sens.* 14, 1750. doi:10.3390/rs14071750. **Verified.**
- **Method:** Hourly merging of stations, radar, satellite and geography. Compares XGBoost, GBDT, RF, LightGBM and MLR with **cokriging**.
- **Region and data:** Northern Guangdong, 4 events.
- **Skill:** **Cokriging gave the best spatial pattern**; tree models were second.
- **Code:** None.
- **Gaps:**
  - All ML methods were poor at weak-rain timesteps.
  - Tree models over-relied on latitude, longitude and distance-to-coast covariates.
  - Both are clear warnings for monsoon merging.

**[M4] Baez-Villanueva, O.M., Zambrano-Bigiarini, M., et al. (2020). RF-MEP: a novel random forest method for merging gridded precipitation products and ground-based measurements.** *Remote Sens. Environ.* 239, 111606. doi:10.1016/j.rse.2019.111606. **Verified.**
- **Method:** RF using satellite and reanalysis products, terrain and gauges.
- **Region and data:** Chile, 2000–16, 258 training gauges.
- **Skill:** Beats its inputs and MSWEP; robust with only 10 % of the gauges.
- **Code:** R package `RFmerge` (github.com/hzambran/RFmerge; CRAN).
- **Gaps [abstract only]:** Not obtained.
- **Note:** Its robustness with sparse gauges matters for India.

**[M5] Wu, H., Yang, Q., Liu, J., Wang, G. (2020). A spatiotemporal deep fusion model for merging satellite and gauge precipitation in China.** *J. Hydrol.* 584, 124664. doi:10.1016/j.jhydrol.2020.124664. **Verified.**
- **Method:** CNN for space plus LSTM for time, merging TRMM 3B42, gauges and infrared.
- **Data:** 796 evaluation gauges.
- **Skill:** RMSE −17 % vs TRMM.
- **Code:** None.
- **Gaps:** Motivated by earlier methods using only spatial or only temporal correlation. Limitations **[abstract only]**.

**[M6] Bui, et al. (2025). Near-real-time integration of multisource precipitation products using a multiscale convolutional neural network.** *J. Hydrometeor.* 26, 1017–1035. doi:10.1175/JHM-D-24-0120.1. **Verified.**
- **Method:** Multiscale CNN fusing PERSIANN-CCS, GSMaP-NRT, IMERG-Early, radar and gauges, with occurrence-probability features.
- **Output and region:** Hourly at 0.04°, north-central Vietnam, 2019–23. A tropical, monsoon-affected, complex-terrain region.
- **Skill:**
  - CSI 0.65, RMSE 3.34 mm/h.
  - Beats GSMaP-Gauge, IMERG-Final, the radar product, RF and LSTM.
- **Code:** None.
- **Gaps [abstract only]:** Not obtained.
- **Note:** The closest published analogue to an Indian IMERG + radar + AWS merge.

**[M7] Wang, Y., Wang, Y.? (2024). Using LSTM to merge precipitation data over mountainous area in Sierra Nevada.** arXiv:2404.10135. **Verified (arXiv).**
- **Method:** LSTM merging a radar-based product with IMERG at hourly scale, trained on California gauges.
- **Gaps:** Not extracted. Listed as an LSTM radar + IMERG merging reference.

**[M8] Overeem, A., de Vos, L.W., et al. (2024). Merging with crowdsourced rain gauge data improves pan-European radar precipitation estimates.** *HESS* 28, 649–668. doi:10.5194/hess-28-649-2024. **Verified.**
- **Method:** Not ML, but the reference PWS pipeline.
  - Netatmo PWS are quality-controlled.
  - OPERA hourly fields are adjusted with Barnes objective analysis.
- **Skill:** Daily underestimation about 28 % → about 3 %; hourly about 36 % → about 12 %.
- **Code and data:** QC code at Zenodo 10.5281/zenodo.10629489; dataset at 4TU.
- **Gaps:**
  - Unheated PWS miss snow.
  - Weak where PWS are sparse.
  - QC was tuned on Dutch data.
  - The reference is not independent of the inputs.
  - Future work: dynamic per-station bias, quality-weighted merging, regional QC.

**[M9] de Vos, L.W., Leijnse, H., Overeem, A., Uijlenhoet, R. (2019). Quality control for crowdsourced personal weather stations to enable operational rainfall monitoring.** *GRL* 46, 8820–8829. doi:10.1029/2019GL083731. **Verified.**
- **Content:** PWS QC filters (faulty zeros, high-influx and station-outlier filters).
- **Note:** A prerequisite for any ML that uses Indian low-cost or PWS gauges.

**[M10] Rosenhoover, et al. (2025). Improving Doppler radar precipitation prediction with citizen science rain gauges and deep learning.** *Sensors* 25, 3719. doi:10.3390/s25123719. **Verified.**
- **Method:** ResNet-101 that classifies 4 rain-intensity classes from 20 min of NOAA 2-min surface precipitation rate around each Weather Underground PWS.
- **Region and data:** Hawaii, 305 valid PWS, more than 1.75 M events.
- **Skill:**
  - Seen clusters: macro-F1 0.91 vs 0.55 for radar.
  - **Unseen cluster: 0.52 vs 0.51**, i.e. no gain.
- **Code:** GitHub and a Kaggle dataset.
- **Gaps:**
  - Poor spatial generalisation; the corrections learned are region-specific.
  - Label noise from non-standard gauges.
  - Future work: ConvLSTM or Transformers, satellite and NWP inputs, uncertainty.

**[M11] van den Heuvel, F., Foresti, L., Gabella, M., Germann, U., Berne, A. (2020). Learning about the vertical structure of radar reflectivity using hydrometeor classes and neural networks in the Swiss Alps.** *AMT* 13, 2481–2500. doi:10.5194/amt-13-2481-2020. **Verified.**
- **Method:** MLP that predicts the change in Z between a height level and a 1000 m reference. Adding hydrometeor-class proportions lets it extrapolate from 500–1000 m higher.
- **Data:** Albis C band; 30 events.
- **Skill:** Beats the operational meso-beta VPR up to about 4 km.
- **Code:** None.
- **Gaps:**
  - Single radar.
  - Stratiform events over-represented.
  - Deterministic output loses variance; probabilistic models are suggested.
  - Needs a fallback if dual-pol fails.

**[M12] Wang, Y., Zhang, J., Chang, P.-L., Cao, Q.? (2015). Radar vertical profile of reflectivity correction with TRMM observations using a neural network approach.** *J. Hydrometeor.* 16, 2230–2247. doi:10.1175/JHM-D-14-0136.1. **Verified.** Just before 2016; kept because it is the closest analogue for blocked Himalayan radars.
- **Method:** ANN that maps Taiwan S-band VPRs to TRMM PR VPRs and corrects higher tilts where low tilts are blocked.
- **Gap:** TRMM's temporal sampling rules out real-time use, hence a climatological ANN.

**[M13] Sharma, K.V., Kannan, B.A.M.? (2021). Intercomparison between IMD ground radar and TRMM PR observations using alignment methodology and ANN.** *J. Earth Syst. Sci.* 130, 20. doi:10.1007/s12040-020-01540-8. **Verified.**
- **Companion:** "Upscaling IMD ground radar vertical reflectivity using TRMM PR and ANN", IGARSS 2021, 7079–7082, doi:10.1109/IGARSS47720.2021.9553734. **Verified.**
- **Note:** The only Indian ML-with-radar papers found. Both concern the vertical profile and calibration, not QPE.

**[M14] Mishra Sharma, S.C., Mitra, A. (2024). Deep learning based bias correction of TRMM precipitation estimates using IMD-gridded precipitation as ground observation.** *Environ. Data Sci.* 3, e41. doi:10.1017/eds.2024.39. **Verified.**
- **Method:** 3-D CNN (CNNBC) using the current day plus 9 prior days, compared with SRDRN, quantile mapping (QM) and quantile delta mapping (QDM).
- **Data:** India, June–September, 0.25°. Trained 1998–2014, tested 2015–19.
- **Skill:** Lowest RMSE and highest correlation of the methods tested.
- **Code:** None.
- **Gaps:**
  - Reduce FLOPs.
  - Extend to other variables and regions.
  - Reviewers questioned whether the modest gain justifies the cost.
- **Follow-up:** MAUNet-Light, arXiv:2602.12980 (**verified**).
- **Note:** Satellite and daily only, not radar.

**ML for gap infill before merging** (details in survey 04):
- Tan & Chen 2023, cGAN beam-blockage correction, *IEEE TGRS* 61, doi:10.1109/TGRS.2023.3286181 (**verified**).
- Geiss & Hardin 2021, *AMT* 14:7729.

---

## 3. Multi-radar mosaicking and ML quality indices

No peer-reviewed paper was found that learns a multi-radar **compositing rule** or a **radar quality index (RQI)**. Searches were run on 2026-12-04. What exists:

- **RQI as an input, not an output.** RQI is used as an ML *input* in MRMS-West CNN QPE [Q12].
- **Gap-filling of mosaics.** 2026 preprints from China (BiConvLSTM-UNet, DSA-UNet on SWAN/Hubei mosaics) fill missing mosaic regions. They are EGUsphere preprints, not verified, and not cited as items here.
- **Mosaic error recognised as a problem.** SatRain [D5] explicitly lists radar overshoot, missing snow gauge correction and mountain quality as reference errors. The same problems that an ML quality index should flag.
- **Quality code shipped with data.** RODEO OPERA data ship a quality indicator (QI) per pixel [D4]. It is a ready-made label or input for learning a quality-aware merge.

**Gap:** A learned, gauge-calibrated, per-pixel uncertainty or quality field for multi-radar composites does not exist in the literature. This is opportunity O6 below.

---

## 4. Precipitation nowcasting

### 4.1 Extrapolation and stochastic baselines (pySTEPS family)

**[N1] Bowler, N.E., Pierce, C.E., Seed, A.W. (2006). STEPS: a probabilistic precipitation forecasting scheme which merges an extrapolation nowcast with downscaled NWP.** *QJRMS* 132, 2127–2155. doi:10.1256/qj.04.100. **Verified.** The pre-2016 foundation of S-PROG and STEPS cascades. It is the operational baseline at BoM, the Met Office and DWD (STEPS-DWD).

**[N2] Pulkkinen, S., Nerini, D., Pérez Hortal, A.A., et al. (2019). Pysteps: an open-source Python library for probabilistic precipitation nowcasting (v1.0).** *GMD* 12, 4185–4219. doi:10.5194/gmd-12-4185-2019. **Verified.**
- **Content:**
  - Optical flow (Lucas–Kanade, VET, DARTS), semi-Lagrangian advection, S-PROG and STEPS ensembles.
  - Verification tools.
  - Tested on radar data from Finland, Switzerland, the US and Australia.
- **Skill:**
  - Useful skill lasts about 3 h at 0.1 mm/h but only about 45 min at 5 mm/h.
  - S-PROG improves CSI by about 20 % over plain extrapolation after 2 h.
- **Code:** github.com/pySTEPS/pysteps.
- **Gaps:**
  - Ensembles are underdispersive because initiation is not modelled.
  - QPE (initial-state) uncertainty is not represented: "Currently, pysteps focuses on the representation of the model errors".
  - Isotropic noise cannot represent rain bands.
  - Calibration is needed.

**[N3] Imhoff, R.O., De Cruz, L., Dewettinck, W., et al. (2023). Scale-dependent blending of ensemble rainfall nowcasts and NWP in the open-source pysteps library.** *QJRMS* 149, 1335–1364. doi:10.1002/qj.4461. **Verified.**
- **Method:** Per-cascade-level skill-based blending of nowcast, NWP and noise (`pysteps.blending`).
- **Data:** Belgium (RMI radar plus ALARO), July 2021 floods.
- **Gaps [abstract only]:**
  - Only 3 events evaluated.
  - Extrapolation skill is lost after about 2 h.

**[N4] Pulkkinen, S., Chandrasekar, V., Niemi, T. (2021). Lagrangian integro-difference equation model for precipitation nowcasting (LINDA).** *JTECH* 38, 2125–2145. doi:10.1175/JTECH-D-21-0013.1. **Verified.**
- **Method:** Separates advection from growth and decay, using integro-difference kernels plus local autoregression.
- **Data:** NEXRAD, Dallas–Fort Worth.
- **Skill:** ETS +15 % at 5 mm/h, 30 min, vs the next-best method.
- **Code:** `pysteps.nowcasts.linda`.
- **Gaps [abstract only]:** Targets rapidly evolving convection.

### 4.2 Deterministic deep nowcasters

**[N5] Shi, X., Chen, Z., Wang, H., et al. (2015). Convolutional LSTM network (ConvLSTM).** arXiv:1506.04214. **Verified.**
**[N6] Shi, X., Gao, Z., Lausen, L., et al. (2017). Deep learning for precipitation nowcasting: a benchmark and a new model (TrajGRU, HKO-7).** arXiv:1706.03458. **Verified.**
- These two are the classic baselines that every later DL nowcaster compares against.

**[N7] Ayzel, G., Scheffer, T., Heistermann, M. (2020). RainNet v1.0: a convolutional neural network for radar-based precipitation nowcasting.** *GMD* 13, 2631–2644. doi:10.5194/gmd-13-2631-2020. **Verified.**
- **Method:** U-Net applied recursively at 5-min steps.
- **Data:** DWD RY composite.
- **Skill:** Beats optical flow up to 5 mm/h; loses at 10–15 mm/h.
- **Code and weights:** github.com/hydrogo/rainnet; Zenodo 3630429 (weights).
- **Gaps:**
  - Smoothing grows with recursion and wipes out intense features.
  - Proposed fixes: a loss on small-scale power, 3-D or dual-pol inputs, NWP.

**[N8] Trebing, K., Stańczyk, T., Mehrkanoon, S. (2021). SmaAt-UNet.** *Pattern Recogn. Lett.* 145, 178–186. doi:10.1016/j.patrec.2021.01.036. **Verified.**
- **Content:** Lightweight attention U-Net on the KNMI radar archive.
- **Code:** github.com/HansBambel/SmaAt-UNet.

**[N9] Gao, Z., Shi, X., Wang, H., et al. (2022). Earthformer: exploring space-time transformers for Earth system forecasting.** NeurIPS 2022, arXiv:2207.05833. **Verified.**
- **Method:** Cuboid-attention transformer, deterministic.
- **Skill:** SEVIR CSI-M 0.442 vs 0.359 for U-Net.
- **Code:** github.com/amazon-science/earth-forecasting-transformer.
- **Gaps:**
  - Deterministic, so forecasts are blurry.
  - No physics.
  - Future work: a probabilistic version and physical constraints.

**[N10] Sunil, A., et al. (2026). Physics-based deep spatiotemporal hyperlocal radar nowcasting with a multi-variable U-Net.** arXiv:2607.16080. **Verified (arXiv).** **The only IMD-radar DL nowcasting paper found.**
- **Method:** U-Net with inputs of multi-tilt Z, Doppler velocity and kinematic proxies (divergence, shear, vorticity), plus a high-reflectivity attention module.
- **Data:**
  - IMD Veravali C band (Mumbai), May–August 2023.
  - 12 frames × 7.5 min (90 min).
  - Checked against 35 stations.
- **Skill:**
  - CSI at 90 min: 0.44 at 10 dBZ and 0.19 at 30 dBZ.
  - Beats persistence after the first step.
  - No pySTEPS or DL baselines.
- **Code:** None.
- **Gaps:**
  - Intense cores are underpredicted.
  - Progressive smoothing.
  - Deterministic.
  - Future work: generative models, continuity constraints, extreme-aware losses.

**[N11] Pan, et al. (2026). Advancing convective precipitation nowcasting via 3D polarimetric radar data and physics-constrained deep learning (FURECast).** *GRL* 53, e2025GL120431. doi:10.1029/2025GL120431. **Verified.**
- **Inputs:** 3-D Zh, ZDR and KDP.
- **Physics loss:** Penalises violations of the Zh–ZDR–KDP self-consistency relation.
- **Data:** S band (Guangdong) and C band (Nanjing).
- **Skill:** CSI at 35 dBZ, 90 min, +14 % vs a 2-D Z-only baseline. Physical inconsistency drops about 100-fold.
- **Code:** Zenodo 10.5281/zenodo.17550278.
- **Gaps [abstract only]:** Not obtained.

### 4.3 Generative nowcasters (GAN, diffusion, flow)

**[N12] Ravuri, S., Lenc, K., Willson, M., et al. (2021). Skilful precipitation nowcasting using deep generative models of radar (DGMR).** *Nature* 597, 672–677. doi:10.1038/s41586-021-03854-z. **Verified.**
- **Method:** Conditional GAN with spatial and temporal discriminators. Input is 20 min; output is 90 min.
- **Data:** UK 1 km radar; US MRMS used to test generalisation.
- **Skill:**
  - CSI better than pySTEPS.
  - Ranked first by 89 % of 56 meteorologists.
- **Code and weights:** github.com/deepmind/deepmind-research/tree/master/nowcasting (pretrained UK model).
- **Gaps:**
  - Heavy rain at long leads "remains difficult for all approaches"; intensity decays by T+90.
  - Struggles with isolated showers.
  - Standard metrics disagree with forecaster value, so new verification is needed.

**[N13] Zhang, Y., Long, M., Chen, K., et al. (2023). Skilful nowcasting of extreme precipitation with NowcastNet.** *Nature* 619, 526–532. doi:10.1038/s41586-023-06184-4. **Verified.**
- **Method:** A physics-conditioned generator. A neural advection "evolution" network at about 20 km conditions a GAN that adds 1–2 km convective detail. Leads up to 3 h.
- **Data:**
  - US MRMS.
  - China CMA, transfer-learned from the US model.
- **Skill:** Ranked first in 71.9 % of US and 64.4 % of China cases, ahead of DGMR and pySTEPS.
- **Code and weights:** Code Ocean doi:10.24433/CO.0832447.v1. The China data are not public.
- **Gaps:**
  - "Much future work is needed".
  - Add more physics (e.g. momentum conservation) and more sources (satellite).

**[N14] Leinonen, J., Hamann, U., Nerini, D., Germann, U., Franch, G. (2023). Latent diffusion models for generative precipitation nowcasting with accurate uncertainty quantification (LDCast).** arXiv:2304.12891. **Verified.**
- **Method:** VAE plus an AFNO conditioner plus latent diffusion.
- **Data:** MeteoSwiss composite; out-of-domain test on DWD data.
- **Skill:**
  - Best CRPS.
  - Most uniform rank histograms; DGMR's are U-shaped (overconfident).
  - The advantage over DGMR shrinks out of domain.
- **Code:** github.com/MeteoSwiss/ldcast.
- **Gaps:**
  - Slow, about 19 s per member.
  - Hard to enforce physical constraints during diffusion.
  - Future work: satellite and NWP predictors.

**[N15] Gao, Z., Shi, X., Han, B., et al. (2023). PreDiff: precipitation nowcasting with latent diffusion models.** NeurIPS 2023, arXiv:2307.10422. **Verified.**
- **Method:** Latent diffusion with an Earthformer backbone, plus a "knowledge alignment" step that steers samples toward physical constraints.
- **Skill:**
  - Much better FVD and CRPS than Earthformer.
  - Plain CSI is lower (0.410 vs 0.442).
- **Code:** github.com/gaozhihan/PreDiff.
- **Gaps:**
  - Benchmarks and metrics are immature.
  - Scarce data can cause hallucinations under guidance.
  - Integrating physics is still open.

**[N16] Yu, D., Li, X., Ye, Y., et al. (2024). DiffCast: a unified framework via residual diffusion for precipitation nowcasting.** CVPR 2024, arXiv:2312.06734. **Verified.**
- **Method:** Deterministic backbone plus residual diffusion for local detail.
- **Data:** SEVIR, MeteoNet, Shanghai radar, CIKM.
- **Skill:** CSI +2–20 % over the backbone alone.
- **Code:** github.com/DeminYu98/DiffCast.
- **Gaps:** Memory and parameter growth; no limitations section.

**[N17] Gong, J., Bai, L., Ye, P., et al. (2024). CasCast: skillful high-resolution precipitation nowcasting via cascaded modelling.** ICML 2024, arXiv:2402.04290. **Verified.**
- **Method:** Deterministic mesoscale model plus a frame-guided latent diffusion transformer for detail.
- **Data:** SEVIR, HKO-7, MeteoNet.
- **Skill:** Pooled CSI at VIL 219 is 0.284 vs 0.148 for Earthformer.
- **Code:** github.com/OpenEarthLab/CasCast.
- **Gaps:**
  - Must be retrained for each dataset.
  - Future work: one model for all datasets.

**[N18] Xu, H., et al. (2026). NowcastDiT: diffusion transformers are effective precipitation nowcasters.** arXiv:2609.37038. **Verified (arXiv).**
- **Method:** Plain DiT with a dynamics-aware noise prior. Post-trained with GRPO-style reinforcement learning whose reward is a timestep-aware mix of CSI, SSIM and LPIPS.
- **Data:** SEVIR and MRMS.
- **Skill:**
  - SEVIR CSI 0.324 vs 0.298 for DiffCast.
  - MRMS CSI 0.270 vs 0.224 for NowcastNet.
  - +20–31 % at high thresholds.
- **Code:** None found.
- **Gaps:**
  - Future work: generalise across observing systems, resolutions and longer horizons.
  - No CRPS or FSS reported **[inferred]**.
- **Note:** The baseline for the user's NowCast-RL project.

**[N19] Sun, H., et al. (2026). StormDiT: a generative AI model bridges the 2–6 hour "gray zone" in precipitation nowcasting.** arXiv:2601.20342. **Verified (arXiv).**
- **Method:** Unified spatio-temporal DiT.
- **Data:** CMA composite at 3 km over 6 h, and SEVIR.
- **Skill:** Spread–skill ratio 0.96; CRPS 10–15 % better than DiffCast.
- **Code and weights:** github.com/sunhaofei/StormDiT.
- **Gaps:**
  - "Radar observes the consequence of atmospheric instability", so initiation and dissipation are unreliable.
  - No conservation.
  - Possible out-of-distribution artifacts.

**[N20] Chen, H., et al. (2025). Nowcast3D for effective precipitation nowcasting.** arXiv:2511.04659. **Verified (arXiv).**
- **Method:** Gray-box model. Physics-structured neural operators handle 3-D advection, diffusion and microphysics; conditional diffusion produces ensembles.
- **Data:** CMA 3-D reflectivity (24 levels), South China.
- **Skill:** Beats pySTEPS and NowcastNet. Preferred by forecasters in 57 % of cases.
- **Code:** github.com/Huaguan-Chen/Nowcast3D.
- **Gaps:**
  - Depends on radar quality (attenuation, clutter, near-surface gaps).
  - 3-D flow from Z alone is under-constrained.
  - Future work: add Doppler velocity, satellite and lightning.

### 4.4 Operational and multi-source systems

**[N21] Espeholt, L., Agrawal, S., Sønderby, C., et al. (2022). Deep learning for twelve hour precipitation forecasts (MetNet-2).** *Nat. Commun.* 13, 5145. doi:10.1038/s41467-022-32483-x. **Verified.**
- **Inputs:** MRMS, GOES and HRRR analysis.
- **Skill:** Beats HREF on CRPS to 12 h.
- **Code:** Colab notebook only; no weights.
- **Gaps:** Future work: replace the HRRR input with raw observations.
- **Also:** MetNet (Sønderby et al. 2020), arXiv:2003.12140, **verified**.

**[N22] Andrychowicz, M., Espeholt, L., Li, D., et al. (2023). Deep learning for day forecasts from sparse observations (MetNet-3).** arXiv:2306.06079. **Verified.**
- **Method:** U-Net plus MaxViT. Inputs are radar, stations, GOES and HRRR. "Densification" trains on sparse station targets.
- **Skill:** Beats ENS and HREF on precipitation CRPS to about 19 h.
- **Code and weights:** None (runs in Google products).
- **Gaps:** It "still uses a tiny fraction of all available atmospheric data".
- **Note:** **Densification is directly relevant to sparse Indian AWS targets.**

**[N23] Leinonen, J., Hamann, U., Sideris, I.V., Germann, U. (2023). Thunderstorm nowcasting with deep learning: a multi-hazard data fusion model.** *GRL* 50, e2022GL101626. doi:10.1029/2022GL101626. **Verified.**
- **Predecessor:** *NHESS* 22, 577 (2022), doi:10.5194/nhess-22-577-2022, **verified**.
- **Method:** Recurrent-convolutional model; the lineage of MeteoSwiss COALITION-4.
- **Inputs:** Radar, lightning, SEVIRI, COSMO NWP and DEM. Robust to missing sources.
- **Skill:** Radar is the top source for all hazards.
- **Code:** github.com/MeteoSwiss/c4dl-multi.
- **Gaps:**
  - Hail is unreliable at pixel scale.
  - Future work: 3-D and polarimetric radar.

**[N24] Miralles, O., et al. (2026). Observation-guided interpolation using graph neural networks for high-resolution operational nowcasting in Switzerland.** *AIES* 5, doi:10.1175/AIES-D-25-0081.1. Also arXiv:2509.00017. **Verified.**
- **Method:** Anemoi GNN (AINCA) between ICON-CH1 NWP and station observations.
- **Skill:** Beats INCA for precipitation FSS after about 40 min.
- **Code:** Anemoi forks on GitHub.
- **Gaps:**
  - Few extremes in training.
  - No uncertainty quantification.
  - Short record.

**Operational status (as of the sources found):**
- **MeteoSwiss:** COALITION-4 DL thunderstorm nowcasting is in operational use (ECSS/EMS 2025 abstracts, not cited as items).
- **DWD:** Runs STEPS-DWD and KONRAD3D-EPS. DL is still research.
- **KNMI:** Open archive and pysteps blending; no DL operational system found.

### 4.5 Benchmarks

| ID | Dataset | Verified as | Content | Access |
|---|---|---|---|---|
| D1 | SEVIR (Veillette, Samsi, Mattioli 2020, NeurIPS) | URL only | More than 10k CONUS events, 384 km × 4 h. GOES (3 channels), NEXRAD VIL, GLM. | `s3://sevir`, no restrictions. CONUS, convective-sampled; VIL is not rain rate. |
| D2 | HKO-7 [N6] | arXiv:1706.03458 | HKO radar 2009–15 | On request |
| D3 | Weather4cast (Gruca et al.; PMLR 220, 2023 for the NeurIPS 2022 edition; PMLR 276 for 2023) | URL only (proceedings.mlr.press/v220/gruca23a) | SEVIRI (12 km) → OPERA rain rate (2 km), up to 8 h. 7 core regions plus 3 transfer regions. | weather4cast.net. Organisers: "more sophisticated metrics will be required". |
| D4 | RODEO OPERA ML datasets (ECMWF Newsletter 185) | URL only | OPERA total precipitation with **quality indicator (QI)** and data mask. 1 h/6 h, 2013–23, 2 km plus regridded. | `s3://ecmwf-rodeo-benchmark`; github.com/ecmwf/rodeo-ai-static-datasets |
| D5 | SatRain (Pfreundschuh et al. 2026), *Sci. Data* 13, 244 | doi:10.1038/s41597-026-06565-0; arXiv:2509.08816 | Satellite → gauge-corrected MRMS. Out-of-distribution tests in Austria and Korea. | `pip install satrain` |
| D6 | TAASRAD19 (Franch et al. 2020), *Sci. Data* 7, 234 | doi:10.1038/s41597-020-0574-8 | Alpine C band, 2010–19 | Open |
| D7 | UK Nimrod curated set (Atureta et al. 2025) | arXiv:2512.17924 | 1,000 stratified sequences, 5 km | Zenodo 10.5281/zenodo.17713617 |
| D8 | EURADCLIM (Overeem et al. 2023), *ESSD* 15, 1441 | doi:10.5194/essd-15-1441-2023 | Gauge-adjusted OPERA, 2 km | Open |

There is **no tropical or monsoon nowcasting or QPE benchmark**. All of the above are CONUS, Europe or East Asia.

---

## 5. Snowfall estimation and precipitation type with ML

**[S1] King, F., Duffy, G., Milani, L., Fletcher, C.G., Pettersen, C., Ebell, K. (2022). DeepPrecip: a deep neural network for precipitation retrievals.** *AMT* 15, 6035–6050. doi:10.5194/amt-15-6035-2022. **Verified.**
- **Method:** 1-D CNN plus MLP on a K-band Micro Rain Radar column (0.3–3 km) and ERA5 inputs. Predicts 20-min surface accumulation for rain, snow and mixed precipitation.
- **Labels:** Pluvio2 gauges at 9 sites.
- **Skill:** MSE 21 % lower than RF and far lower than Z–S/Z–R.
- **Code:** github.com/frasertheking/DeepPrecip.
- **Gaps:**
  - Leave-one-site-out fails at OLYMPEX (+375 % MSE).
  - Gauge undercatch.
  - Only 9 sites.

**[S2] Chase, R.J., Nesbitt, S.W., McFarquhar, G.M. (2021). A dual-frequency radar retrieval of two parameters of the snowfall PSD using a neural network.** *JAMC* 60, 341–359. doi:10.1175/JAMC-D-20-0177.1. **Verified.**
- **Method:** NN from Ku/Ka DFR plus temperature to Dm and Nw. Trained on synthetic data.
- **Code:** github.com/dopplerchase/Chase_et_al_2021_NN.
- **Gaps:**
  - Needs more diverse and rimed PSDs.
  - Future work: add μ and snowfall-rate outputs.
  - Real-world Nw error is large.

**[S3] Yu, T., Chandrasekar, V., Xiao, H., et al. (2022). Dual-frequency radar retrievals of snowfall using random forest.** *Remote Sens.* 14, 2685. doi:10.3390/rs14112685. **Verified.**
- **Method:** RF vs a look-up table for Dm, μ, Nw, IWC and S.
- **Data:** D3R Ku/Ka radar plus PARSIVEL2 disdrometers, ICE-POP 2018 (Korea).
- **Skill:** Smaller errors than the look-up table.
- **Gaps:** A single campaign **[inferred]**.

**[S4] Yu, T., Chandrasekar, V., et al. (2025). The accuracy of different methods in improving quantitative snowfall estimation based on dual-frequency dual-polarization radar.** *IEEE TGRS* 63, 1–16. doi:10.1109/TGRS.2025.3629129. **Verified.**
- **Method:** Compares S–Z, S–Z–DFR and S–Z–KDP formulas with CNN, BPNN, RF, SVM and LSTM.
- **Skill:** CNN is reported best (R² 0.98 vs 0.93 for the best formula).
- **Caveat:** From search snippets only; check before citing.

**[S5] Shin, K., Kim, K., Song, J.J., Lee, G. (2022). Classification of precipitation types based on machine learning using dual-polarization radar measurements and thermodynamic fields.** *Remote Sens.* 14, 3820. doi:10.3390/rs14153820. **Verified.**
- **Method:** Decision tree, RF and SVM classify rain, mixed, snow and none at the ground over Korea.
- **Skill:** RF beats the operational scheme. Wet-bulb temperature and 1000–850 hPa thickness dominate.

**[S6] Polls, et al. (2026). Precipitation phase classification with X-band polarimetric radar and machine learning using Micro Rain Radar and disdrometer observations.** *Remote Sens.* 18, 433. doi:10.3390/rs18030433. **Verified.**
- **Method:** RF on X-band dual-pol data plus AROME temperature profiles.
- **Region:** Grenoble, French Alps.
- **Skill:** 78 % accuracy, beating fuzzy logic.
- **Gaps:** Mixed phase stays hard.
- **Note:** Relevant to Himalayan X-band radars (Jammu & Kashmir, Himachal Pradesh, Uttarakhand).

For India, snow matters only for the Western Himalayan radars. There, phase classification [S5, S6] matters more than snowfall rate.

---

## 6. Synthesis

### (a) Recurring gaps stated by the authors

1. **Extremes are underestimated and smoothed.**
   - Nowcasting: DGMR [N12], RainNet [N7], Sunil [N10] and Earthformer [N9] lose intensity with lead time.
   - QPE: RMCNN [Q6] underestimates peaks.
   - Long-tail losses are a direct response (StarNet [Q9]; NowcastDiT rewards at high thresholds [N18]).
2. **Light rain is biased.** RainForest overestimates weak rain [Q1]. QPENet has a large light-rain bias from ZDR/KDP noise [Q7]. Hassan's models overshoot totals [Q2]. ML merging fails at weak-rain timesteps [M3].
3. **Transfer across radars, regions and climates is weak.**
   - Per-gauge models cannot transfer [Q5].
   - No gain on an unseen PWS cluster [M10].
   - Florida-trained models drift at other latitudes [Q3].
   - Only 3 zero-shot test events [Q11].
   - Retraining needed for each dataset or area [N17, Q14].
   - The edge over DGMR shrinks out of domain [N14].
   - Leave-one-site-out failure [S1].
   - QC tuned in one country [M8].
4. **Data quality propagates into the model.** QPENet [Q7] and Nowcast3D [N20] state that radar quality (attenuation, clutter, near-surface gaps) limits them. RainForest needs polarimetric inputs [Q1]. Hassan hand-vetted the data [Q2]. Bright-band contamination affects Osborne's model [Q12]. **This puts radar-wow's physics-first stages upstream of every ML model.**
5. **Labels are scarce and noisy.** Gauge undercatch [Q2, S1], non-standard PWS [M10], short records [M3, N24, M11] and reference products that are not independent [M8, D5]. India adds IMD AWS access limits (survey 04, Part C).
6. **Physical consistency is not guaranteed.** Earthformer, PreDiff, LDCast and StormDiT have no physics or conservation [N9, N14, N15, N19]. FURECast's polarimetric self-consistency loss [N11] and NowcastNet's evolution operator [N13] are the exceptions. No physics-constrained QPE model exists.
7. **Uncertainty quantification is missing.** Most QPE and merging models are deterministic [Q1–Q14, M1–M6, M11, N24]. Pysteps ignores QPE uncertainty [N2]. DGMR is overconfident [N14]. Only LDCast [N14] and StormDiT [N19] show calibrated spread.
8. **Metrics disagree with forecaster value** [N12, N15, D3].
9. **Single-source inputs.** Satellite, NWP, lightning and Doppler velocity are repeatedly named as future work [N13, N14, N19, N20, N22, N23, Q5].
10. **Geography is narrow.** Training sets cover only Florida, Oklahoma, Switzerland, East China, Taiwan, the UK and CONUS. **No ML QPE trained on Indian monsoon radar and gauges exists.** The only IMD-radar DL paper is a nowcast with persistence as its only baseline [N10]. No tropical or monsoon benchmark exists (§4.5).

### (b) Research opportunities for radar-wow (India focus)

| # | Opportunity | Why (papers that state the gap) | Concrete radar-wow deliverable |
|---|---|---|---|
| O1 | **First monsoon ML QPE benchmark**: IMD S- and C-band volumes plus AWS/ARG, with leave-radar-out and leave-season-out splits | Gap 10; transfer failures [Q3, Q5, Q11, M10]; SatRain out-of-distribution design [D5] | `radar_wow.bench`: a Zarr store of gauge-centred patches, plus a scorer that runs Z–R, R(A), R(KDP), RainForest and CNN baselines |
| O2 | **Physics-first features for ML**: train on attenuation-corrected Z, KDP, R(A), beam height and blockage fraction, not raw moments | Data-quality propagation [Q7, N20, Q1, Q12]; explainability [Q10]; height prior [Q9] | A `FeatureBuilder` that outputs band-normalised features from the stage 1–7 classes |
| O3 | **Selector or residual ML over physical estimators** (Hassan-style), which degrades gracefully to Z-only for single-pol IMD radars | Light-rain bias [Q1, Q2, Q7]; no gain without polarimetry [Q1] | `MLRainRateSelector` with a residual on top of `SyntheticRainRate` |
| O4 | **Physics-constrained QPE loss** (Zh–ZDR–KDP self-consistency, rain-rate monotonicity in KDP) | No physics-constrained QPE exists (gap 6); FURECast loss [N11] | A loss module plus ablation on the O1 benchmark |
| O5 | **Probabilistic QPE with calibrated uncertainty** (quantile or distributional heads, conformal intervals checked at AWS) | Gap 7 [Q1–Q14, N2, M11] | `QuantileQPE` and a reliability-diagram verifier. Feeds pysteps as an initial-state ensemble, filling the gap in [N2]. |
| O6 | **Learned per-pixel quality index for multi-radar Indian mosaics** (range, blockage, bright band, calibration offset, overlap disagreement → gauge error) | No ML RQI exists (§3); RQI is useful as an input [Q12]; RODEO QI offers labels [D4] | `LearnedQualityIndex` that drives quality-weighted compositing and merging (the future work in [M8]) |
| O7 | **Hybrid radar–AWS merging for sparse, clustered networks**: KED and conditional merging baselines vs RF-MEP-style and graph models, with location covariates banned or regularised | Cokriging beat ML [M3]; location leakage [M3]; graph models [Q13]; robustness with sparse gauges [M4]; no numbers vs KED [M1] | `MergeBench` with KED, conditional merging, RF and GNN, under leave-gauge-cluster-out validation |
| O8 | **Radar + IMERG/GSMaP + AWS fusion for radar-gap regions** (Vietnam-style multiscale CNN; ground radar as teacher) | [M6, Q3, Q4, M14]; Moraux: satellite helps where radar is absent [Q14] | Satellite-gap filler trained where radar exists and applied outside coverage |
| O9 | **Low-cost and PWS gauge QC plus ML merging for Indian cities** (Delhi, Mumbai, Bengaluru crowd networks) | PWS QC tuned in one country [M8, M9]; region-specific corrections [M10] | Port the PWSQC filters and add tropical tuning and a quality-weighted merge |
| O10 | **ML VPR and bright-band correction for long-range and Himalayan radars**, using hydrometeor classes and GPM-DPR VPR climatology | Single radar, stratiform bias [M11]; TRMM sampling [M12]; Indian VPR ANN [M13]; bright-band errors [Q12] | `MLVPRCorrection` with a probabilistic output |
| O11 | **Tropical DSD-trained estimators** from Indian disdrometers (IITM JWD, Parsivel) plus a GPM-DPR-consistent DNN | Mid-latitude-only DSD networks [Q16–Q18]; tropical CAMP2Ex DNN [Q19] | A `DSDNet` that emits band-specific R(Z,ZDR,KDP) coefficients for the monsoon |
| O12 | **Monsoon nowcasting baseline suite**: pysteps (S-PROG, STEPS, LINDA) vs DGMR, LDCast and NowcastDiT-style models, fine-tuned on IMD composites | Only one IMD DL nowcast exists, with a persistence-only baseline [N10]; transfer [N17, N14, N18] | A `nowcast` adapter that exports radar-wow composites to pysteps and to the NowCast-RL repo |
| O13 | **Physics-aware generative nowcasting with Doppler velocity and polarimetric inputs**, with RL rewards on monsoon-relevant skill (high-threshold CSI, FSS, CRPS) | Velocity, 3-D and dual-pol as future work [N7, N10, N20, N23]; reward design [N18]; metric mismatch [N12, N15] | Joint research with the NowCast-RL (Flow-GSPO) project |
| O14 | **Western Himalayan precipitation phase**: RF/XGBoost using X-band dual-pol, ERA5/IMDAA wet-bulb and melting-layer QVP | Phase ML [S5, S6]; mixed phase hard [S6]; snow missing in PWS and MRMS references [M8, D5] | `PhaseClassifierML` as a fallback to the fuzzy-logic HCA |

### (c) Methods with open code or weights

| Method | Code | Weights | Usable directly in radar-wow? |
|---|---|---|---|
| RainForest [Q1] | github.com/MeteoSwiss/rainforest | Swiss-trained | Port the training pipeline; retrain on Indian data |
| Hassan selector [Q2] | Zenodo 6979720 | Ontario models | Reference only; retrain |
| Yo 2021 [Q5] | OSF osf.io/pkxu6 | Features, not the full model | Design reference |
| Ladino-Rincon DSD-DNN [Q19] | github.com/aladinor/Ladino_et_al_2025_DNN_PSD_retrieval | Yes (Zenodo) | Yes, for GPM-DPR cross-checks |
| RF-MEP [M4] | `RFmerge` (R, CRAN) | n/a | Wrap via rpy2 or reimplement |
| PWS QC [M8, M9] | Zenodo 10.5281/zenodo.10629489 (R) | n/a | Port to Python |
| pysteps, blending, LINDA [N2–N4] | github.com/pySTEPS/pysteps | n/a | **Yes, wrap** |
| RainNet [N7] | github.com/hydrogo/rainnet | Zenodo 3630429 (DWD) | Baseline; fine-tune |
| SmaAt-UNet [N8] | github.com/HansBambel/SmaAt-UNet | KNMI | Baseline |
| Earthformer [N9] | github.com/amazon-science/earth-forecasting-transformer | SEVIR checkpoints in repo | Baseline |
| DGMR [N12] | github.com/deepmind/deepmind-research/tree/master/nowcasting | UK pretrained (TF Hub) | Zero-shot test, then fine-tune |
| NowcastNet [N13] | Code Ocean 10.24433/CO.0832447.v1 | Yes (US) | Zero-shot test |
| LDCast [N14] | github.com/MeteoSwiss/ldcast | Yes (Swiss) | Probabilistic baseline |
| PreDiff [N15] | github.com/gaozhihan/PreDiff | SEVIR | Baseline |
| DiffCast [N16] | github.com/DeminYu98/DiffCast | Check the repo | Baseline |
| CasCast [N17] | github.com/OpenEarthLab/CasCast | Check the repo | Baseline |
| StormDiT [N19] | github.com/sunhaofei/StormDiT | SEVIR-1h and SEVIR-3h | Baseline |
| Nowcast3D [N20] | github.com/Huaguan-Chen/Nowcast3D | Check the repo | 3-D volume nowcast reference |
| FURECast [N11] | Zenodo 10.5281/zenodo.17550278 | Check the archive | Borrow the physics loss |
| MeteoSwiss multi-hazard [N23] | github.com/MeteoSwiss/c4dl-multi | Check the repo | Multi-source design reference |
| DeepPrecip [S1] | github.com/frasertheking/DeepPrecip | Yes | Micro Rain Radar sites only |
| Chase 2021 [S2] | github.com/dopplerchase/Chase_et_al_2021_NN | Yes | DFR only (GPM) |

**No code found:** NowcastDiT, MetNet-2/3 (unofficial ports only), Sunil 2026, RadarGaugeNet, MSMN, QPENet, RQPENet/StarNet (on request), CNGAT, Osborne, Bui, Wu.

### (d) Public datasets for training and benchmarking

1. **NEXRAD Level-II plus MRMS** (AWS `noaa-nexrad-level2`, `noaa-mrms-pds`). S-band dual-pol volumes with gauge-corrected labels; the best pretraining source. MRMS does not gauge-correct snow [D5].
2. **SEVIR** [D1]. Nowcasting; VIL, not rain rate.
3. **SatRain** [D5]. A template for out-of-distribution splits; its Korea and Austria tests show biases from training on CONUS only.
4. **OPERA via RODEO** [D4] and **EURADCLIM** [D8]. C-band composites with a quality index and gauge adjustment.
5. **Weather4cast** [D3]. Satellite → OPERA rain rate under spatio-temporal shift.
6. **MeteoNet** (Météo-France radar, rain, stations; meteonet.umr-cnrm.fr). Used by CasCast and DiffCast.
7. **HKO-7** [D2], **TAASRAD19** [D6], **UK Nimrod curated** [D7] and the **KNMI archive** (SmaAt-UNet). Nowcasting.
8. **Disdrometer data.**
   - OLYMPEX, ICE-POP and CAMP2Ex (NASA GHRC) for DSD and snow retrievals [Q18, S3, Q19].
   - Indian IITM disdrometers, on request (survey 04, Part C).
9. **India-specific inputs (not benchmarks):**
   - IMD radar netCDF (RAPID / MOSDAC TERLS, see `radar-wow-qpe` notes).
   - IMD AWS/ARG (formal request).
   - IMD 0.25° gridded gauge data [M14].
   - GPM IMERG and DPR.
   - GSMaP.
   - INSAT-3DR/3DS (MOSDAC).
   - **A combined, shareable Indian radar + gauge benchmark does not exist. Building one (O1) is the single most valuable contribution radar-wow can make.**

---

## 7. Verification log (all checked 2026-12-04)

- **Crossref OK (DOIs):**
  - 10.5194/amt-14-3169-2021; 10.3390/rs14205188; 10.1029/2019GL084771; 10.1109/TGRS.2019.2942280; 10.1029/2020EA001340; 10.3390/rs12050896; 10.3390/rs13163157
  - 10.1109/TGRS.2023.3280799; 10.1109/TGRS.2024.3426532; 10.1029/2023GL107898; 10.1109/IGARSS53475.2024.10642359; 10.1175/AIES-D-22-0053.1; 10.1175/AIES-D-24-0013.1; 10.1109/TGRS.2021.3120218; 10.3390/rs13163278; 10.1175/JAMC-D-20-0084.1
  - 10.1175/JHM-D-22-0166.1; 10.1016/j.atmosres.2024.107638; 10.1175/JTECH-D-19-0107.1; 10.1175/JTECH-D-25-0004.1
  - 10.1109/TGRS.2025.3640078; 10.1175/JTECH-D-23-0110.1; 10.3390/rs14071750; 10.1016/j.rse.2019.111606; 10.1016/j.jhydrol.2020.124664; 10.1175/JHM-D-24-0120.1; 10.5194/hess-28-649-2024; 10.1029/2019GL083731; 10.3390/s25123719
  - 10.5194/amt-13-2481-2020; 10.1175/JHM-D-14-0136.1; 10.1007/s12040-020-01540-8; 10.1109/IGARSS47720.2021.9553734; 10.1017/eds.2024.39; 10.1109/TGRS.2023.3286181
  - 10.1256/qj.04.100; 10.5194/gmd-12-4185-2019; 10.1002/qj.4461; 10.1175/JTECH-D-21-0013.1; 10.5194/gmd-13-2631-2020; 10.1016/j.patrec.2021.01.036; 10.1029/2025GL120431
  - 10.1038/s41586-021-03854-z; 10.1038/s41586-023-06184-4; 10.1038/s41467-022-32483-x; 10.1029/2022GL101626; 10.5194/nhess-22-577-2022; 10.1175/AIES-D-25-0081.1
  - 10.1038/s41597-026-06565-0; 10.1038/s41597-020-0574-8; 10.5194/essd-15-1441-2023
  - 10.5194/amt-15-6035-2022; 10.1175/JAMC-D-20-0177.1; 10.3390/rs14112685; 10.1109/TGRS.2025.3629129; 10.3390/rs14153820; 10.3390/rs18030433
- **arXiv API OK:** 1506.04214, 1706.03458, 2003.12140, 2207.05833, 2304.12891, 2306.06079, 2307.10422, 2312.06734, 2402.04290, 2402.09846, 2404.10135, 2509.00017, 2509.08816, 2511.04659, 2512.17924, 2601.20342, 2602.12980, 2607.16080, 2609.37038.
- **Author initials:** Entries with "?" ([M7], [M12], [M13]) have verified titles and DOIs, but the full author initials were not confirmed. Check them before citing.
- **Not included (could not verify a primary source):**
  - Kumar et al. 2024 Bhopal ConvLSTM.
  - Chinese mosaic gap-filling preprints (EGUsphere 2026).
  - The KIT radar–gauge–CML GNN (conference abstract only).
  - The GraphIDW preprint.
  - Tosas et al. 2025 quantile nowcasting (IEEE RadarConf).
