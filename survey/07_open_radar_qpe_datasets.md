# 07 — Open national radar networks with BOTH raw volumes and an official QPE (validation-dataset inventory)

*Compiled 2026-12-04/05 (UTC). Every URL below was fetched from this machine with `curl` or WebFetch unless it is
marked **unverified**. "Verified" means the endpoint answered and the content (directory listing, API JSON,
dataset page or PDF) matched the claim; it does not mean every file in the archive was checked. Retention numbers
marked "observed" come from the oldest and newest file in a live listing on 2026-12-05 and can change.*

**The question.** radar-wow needs places where it can (a) read the national service's own polar volumes and
(b) download that service's operational QPE for the same times, so the official QPE can act as a reference
(not true ground truth; gauges are still the real truth, see section 4).

**Short answer.** Five networks meet both conditions with a long, open archive on **both** sides or a free key:
**KNMI (NL)**, **DWD (DE)**, **KMA (KR)**, **NOAA NEXRAD + MRMS (US, already used)** and **FMI (FI, already used)**.
**AURA (AU)** has the best open volume archive outside the US but no open numeric official QPE.
**CHMI (CZ)**, **Météo-France**, **MeteoSwiss** and **DMI** publish both, but the volumes are only on short
rolling windows, so radar-wow would have to harvest them itself. **Japan (JMA, XRAIN) and Taiwan (CWA)** have no
open raw volumes: JMA sells them through JMBSC, XRAIN is research-only under application, and CWA gives
composites only.

**New since the last survey (important).** EUMETNET's **Open Radar Data (ORD) API on MeteoGate** went live in 2026
under the EU High-Value-Datasets regulation. It serves single-site ODIM scans from **150 radars in 21 countries**
(CC BY 4.0) through one OGC-EDR API, plus the OPERA pan-European RATE/ACRR composites. It holds only a
**rolling 24 h** window, and most countries send only DBZH/TH/VRAD. Full dual-pol comes only from NL, DK, EE and
(partly) HR. See section 2.0.

---

## 1. Summary matrix

Raw = single-radar polar volumes. QPE = the service's own precipitation estimate. "Arch." = how far back an
open archive goes. ✔ = verified, ? = unverified.

| Network | Raw format, dual-pol | Raw archive (open) | Official QPE (open) | QPE archive | Access | Licence |
|---|---|---|---|---|---|---|
| **KNMI** NL | ODIM-like KNMI HDF5, full DP ✔ | Herwijnen since 2016-08-26 ✔; Den Helder archive (tar) ✔ | RAC MFBS gauge-adjusted 5 min / 1 h / 24 h, 1 km ✔; RTCOR real-time gauge-corrected 5 min ✔ | since 2008-01-01 ✔ | Data Platform API (free key) | CC BY 4.0 ✔ |
| **DWD** DE | ODIM HDF5, **one file per moment per sweep**, full DP + KDP ✔ | **~2 days rolling** (observed) | RADOLAN RW (hourly, gauge-adj.), YW (5 min), RY; RADKLIM reanalysis ✔ | RW since 2005 ✔, RADKLIM since 2001 ✔ | open HTTPS, no key | DWD GeoNutzV (open, attribution) ? |
| **KMA** KR | **UF** (also NetCDF on request), S-band DP ? | via API by date (span ?) | HSR composite (500 m, 5 min, dBZ) ✔; no gauge-adjusted RAR on the API ✔ | HSR since 2016 (paper) ? | API Hub, free key + per-API activation ✔ | KOGL Type 1 (attribution) ? |
| **NOAA** US | NEXRAD Level II, full DP ✔ | 1991– ✔ | MRMS radar-only + multi-sensor QPE ✔ | ~2020– on AWS | AWS S3, anonymous | open (US gov) |
| **FMI** FI | ODIM 2.3 HDF5 volumes ✔ | 2007–(year prefixes) ✔ | RR + 1/12/24 h accumulations (radar) ✔ | per bucket | AWS S3, anonymous | CC BY 4.0 ? |
| **AURA/BoM** AU | ODIM HDF5, 25 DP sites of 127 site-epochs ✔ | 1993– ✔ | Rainfields: **not open numeric** (PNG only / paid FTP) ✔ | — | NCI THREDDS, anonymous | CC BY 4.0 ✔ |
| **CHMI** CZ | ODIM HDF5 per moment, full DP (Z,U,V,W,ZDR,RHOHV,PHIDP) ✔ | ~3 days (observed) | MERGE 1 h radar+gauge, every 10 min ✔ | ~7 days (observed) | open HTTPS | open data ? |
| **Météo-France** | BUFR (PAM DP tours: Zh, ZDR, ρHV, ΦDP; PAG single-pol) ✔ | real time only ? | 5-min lame d'eau mosaic 1 km BUFR / 500 m HDF5 ✔; COMEPHORE hourly reanalysis ✔ | COMEPHORE since 1997 ✔ | API portal (free key) + data.gouv | Licence Ouverte 2.0 ✔ |
| **MeteoSwiss** | via ORD only: DBZH, TH, VRADH ✔ | 24 h (ORD) | CombiPrecip (CPC) 1 h gauge-adj.; PRECIP (RZC) ✔ | 14 days rolling ✔; older on request | STAC API, no key | open, cite "Source: MeteoSwiss" ✔ |
| **DMI** DK | ODIM HDF5 `.vol.h5`, full DP via ORD ✔ | ~5 months (observed, since 2026-06-30) | none open (composites are reflectivity) ✔ | — | open STAC API, no key | open ? |
| **MET Norway** | via ORD only (Z, TH, V) ✔ | 24 h | radar-only 1 h accumulation (SRI ACRR), 1 km ✔ | since 2010 ✔ | THREDDS, anonymous | CC BY 4.0 ✔ |
| **SMHI** SE | ODIM `qcvol` per site ✔ | ~24 h ✔ | none (composite reflectivity only, since 2008) ✔ | — | open API | CC BY 4.0 ? |
| **UK Met Office** | NIMROD polar (CEDA, restricted) ✔ | long (CEDA) | 1 km rain-rate composite, 15 min, ODIM ✔ | 2024– on AWS ✔ | AWS S3 anonymous / CEDA application | Met Office / CEDA licences |
| **JMA** JP | GRIB2 polar Z and V per site, 10 min (paid) ✔ | paid (JMBSC) | Radar/Raingauge-Analyzed Precip (paid); 1 km composite at Kyoto RISH ✔ | RISH 2003– ✔ | JMBSC; RISH for education/research | not open |
| **MLIT XRAIN** JP | X-band MP raw (power, ΦDP, ρHV, V, W) ✔ | 2010-07– ✔ | XRAIN rain composite (not on DIAS) ✔ | — | DIAS application | research-only, no redistribution ✔ |
| **CWA** TW | not open | — | QPESUMS 1 h QPE (JSON/XML, latest) ✔ | latest only | free key | Open Gov Data Licence 1.0 ✔ |
| **ECCC** CA | not open (GIF only) ✔ | — | DPQPE GIF ✔ | today only | Datamart | open |
| **IDEAM** CO | NetCDF PPI volumes (Vaisala), ~60 MB each ✔ | 2018-06– ✔ | none | — | AWS S3 anonymous | open ? |

---

## 2. Network-by-network detail

### 2.0 EUMETNET Open Radar Data (ORD) API: one client for 21 European countries

- **Docs:** https://eumetnet.github.io/openradardata-documentation/ (verified). **Swagger:**
  https://api.meteogate.eu/eu-eumetnet-weather-radar/docs (verified). OpenAPI JSON at
  `.../eu-eumetnet-weather-radar/openapi.json` (verified). Title "OpenRadarData API", OGC EDR, licence CC BY 4.0
  (verified from the spec).
- **Endpoints (verified):** `/collections/observations/locations` (list of 151 locations: 150 radars + "OPERA"
  composite), `/collections/observations/items?platform=<WIGOS id>&format=ODIM` (lists one item per moment and
  elevation, with `radar_meta` nbins/rscale/elangle/frequency), `/collections/observations/locations/{id}?parameter-name=DBZH:scan&level=0.5&format=ODIM` (data).
  Real-time MQTT notifications are documented.
- **Temporal extent: rolling ~24 h** (collection metadata showed 2026-12-04T04:58Z to 2026-12-05T04:57Z, verified).
- **Moments per country (verified, from the locations listing):**

| Country (radars) | Moments in ORD |
|---|---|
| NL (2) | DBZH, TH, VRADH, WRADH, ZDR, RHOHV, PHIDP, SQIH, CCORH (full DP) |
| DK (5) | DBZH, TH, VRAD, WRAD, ZDR, RHOHV, PHIDP, LDR (full DP) |
| EE (2) | DBZH, TH, VRADH, WRADH, ZDR, RHOHV, PHIDP, SQIH (full DP) |
| HR (6) | DBZH, TH, VRADH, ZDR, RHOHV |
| BE 3, CH 5, CZ 2, DE 17, ES 15, FI 12, FR 24, HU 5, IE 1, IS 3, LT 2, NO 12, PL 10, RO 7, SE 12, SK 4 | DBZH, TH, VRAD(H) only |
| MT 1 | DBZH |
| OPERA composite | DBZH, RATE, ACRR (pan-European) |

- **Use for radar-wow:** a single EDR client replaces the per-country scrapers for real-time work, and the OPERA
  ACRR/RATE composite gives a common radar-only QPE reference over all 21 countries. The 24 h window means a
  validation campaign needs a daily cron harvester. radar-wow already has OPERA split-file assembly
  (`core.opera_files`), so the change is mostly a new fetcher.

### 2.1 Germany — DWD

**Raw (verified).** https://opendata.dwd.de/weather/radar/sites/ has directories per moment and scan type:
`sweep_vol_{z,v,zdr,rhohv,phidp,kdp}` (volume scan, 10 elevations, 5 min) and `sweep_pcp_{z,v,zdr,rhohv,phidp,kdp}`
(precipitation scan, terrain-following). `sweep_vol_kdp`/`sweep_pcp_kdp` were added 2026-11-12. There are 17 sites
(asb, boo, drs, eis, ess, fbg, fld, hnr, isn, mem, neu, nhb, oft, pro, ros, tur, umd), and each has
`hdf5/filter_polarimetric`, `hdf5/filter_simple` and `unfiltered`. Files are ODIM HDF5, **one moment of one sweep
per file**, e.g. `ras07-vol5minng01_sweeph5onem_dbzh_00-YYYYMMDDHHMMSS-...hdf5`, about 105–115 kB each (DBZH vol)
and about 210 kB (pcp). All radars are C-band dual-pol. **Retention: ~2 days (observed: oldest file 2026-12-03
05:00, 5,761 files in one directory).** Older single-site data are not on opendata. There is no open long archive,
so radar-wow must harvest continuously (about 17 sites × 6 moments × 11 scans × 288/day ≈ 330 k files/day,
roughly 40–50 GB/day for everything).
Legacy products `dx, pz, px, px250, pe, pf, pr, lmax` are also listed (frozen since 2023).

**QPE (verified).**
- Real time: https://opendata.dwd.de/weather/radar/radolan/ has `rw/` (hourly gauge-adjusted, files
  `raa01-rw_10000-YYMMDDHHMM-dwd---bin.hdf5`, about 70 kB, updated every 10 min), `ry/` (5-min radar-only),
  `yw/` and `sf/` (24 h gauge-adjusted). Composites (`dmax, hx, rv, rs, wn, hymecng, ...`) are in
  https://opendata.dwd.de/weather/radar/composite/.
- Archive (CDC): https://opendata.dwd.de/climate_environment/CDC/grids_germany/hourly/radolan/ `historical/bin/`
  has RW for **2005–2024** (yearly folders) and `recent/{asc,bin,hdf5}`. 5-minute YW is in
  `.../5_minutes/radolan/recent/` (daily `YW-YYMMDD.tar.gz`, about 20 MB/day).
- **RADKLIM** (climate reprocessing, V2017.002): `.../hourly/radolan/reproc/2017_002/{asc,bin,netCDF}` and
  `.../5_minutes/radolan/reproc/2017_002/...`, **2001–2023+** (verified year folders).
- 1 km polar-stereographic grid, 900×900 (RW) / 1100×900 (YW). wradlib reads the binary format.

**Licence:** DWD open data under the GeoNutzV / attribution terms (**unverified** for this survey; long-standing).
**Notes:** the gauge-adjusted RW together with the dual-pol sweeps makes DWD the best European testbed in real
time. Building a historical volume set requires continuous harvesting from now on.

### 2.2 Netherlands — KNMI

**Raw (verified, dataset pages).**
- `radar_volume_full_herwijnen` v1.0: https://dataplatform.knmi.nl/dataset/radar-volume-full-herwijnen-1-0 :
  "Volume data of all polarimetric radar variables, including those related to quality", 5 min, HDF5,
  **coverage from 2016-08-26**, open-ended, **CC BY 4.0** (verified via WebFetch).
- `radar_tar_volume_denhelder` v1.0: https://dataplatform.knmi.nl/dataset/radar-tar-volume-denhelder-1-0 :
  "Archive of volume data of all radar moments (reflectivity, radial velocity, polarimetric variables, quality
  indicators) for the radar in Den Helder", 5 min (verified). The start date was not read (**unverified**).
- Moments in ORD for nldhl/nlhrw: DBZH, TH, VRADH, WRADH, ZDR, RHOHV, PHIDP, SQIH, CCORH (verified). Both radars
  are C-band dual-pol (Gematronik/Leonardo).

**QPE (verified).**
- Climatological, gauge-adjusted with both KNMI gauge networks (MFBS): `rad_nl25_rac_mfbs_5min` v2.0,
  `rad_nl25_rac_mfbs_01h` v2.0, `rad_nl25_rac_mfbs_24h` v2.0, plus `rad_nl25_rac_mfbs_em_5min` v2.0
  (https://dataplatform.knmi.nl/dataset/rad-nl25-rac-mfbs-01h-2-0 etc.). 1 km grid, KNMI HDF5 (NetCDF4 also
  offered), **from 2008-01-01**, updated every ten days with about one month delay, CC BY 4.0 (verified).
- Real time: `nl_rdr_data_rtcor_5m` v1.0 (https://dataplatform.knmi.nl/dataset/nl-rdr-data-rtcor-5m-1-0):
  5-min accumulations "corrected by rain gauge data", composite of Dutch, Belgian and German radars (verified).
- Also `radar_reflectivity_composites` v2.0 and `radar_forecast` v2.0 (pages verified).

**Access:** KNMI Data Platform Open Data API, `https://api.dataplatform.knmi.nl/open-data/v1/datasets/{name}/versions/{v}/files`
(answers 401 without a key, verified). A free registered key or the public anonymous key from the developer
portal is required. **Licence CC BY 4.0.**
**Notes:** this is the best fully open European pair: **about 10 years of dual-pol volumes plus a gauge-adjusted
5-min/1-h/24-h QPE on the same days.** Maritime and flat, so beam blockage is small, but the climate is less
diverse (stratiform and summer convection).

### 2.3 Korea — KMA

**Raw (verified API spec).** The KMA API Hub radar catalogue is at https://apihub.kma.go.kr/specs/04-radar/index.md
(39 APIs, OpenAPI 3.0.3 specs, verified):
- `GET https://apihub.kma.go.kr/api/typ01/url/rdr_file_down.php` : UF file download for a given time and site.
- `.../typ01/url/rdr_file_down_nc.php` : the same data as NetCDF.
- `.../typ01/url/rdr_uf_list.php`, `rdr_file_list.php` (file list with sizes), `cgi-bin/url/nph-rdr_uf_inf`
  (UF metadata), `nph-rdr_uf_data` (volume/sweep extraction).
- `.../typ01/url/rdr_stn_file_list.php?stn=KWK&rdr=RAW|QCD|HSR|HCI&tm=YYYYMMDD` (verified spec). Site codes
  include GNG, GSN, KWK, GDK, PSN, MYN, BRI, SSP, KSN, JNI, IIA, GAS, YBS, GRS, SBS, SDS, BSL, MHS. KMA sites and
  partner-agency radars (MOLIT/ME) are included with `ext=Y`.
- `.../typ04/url/rdr_site_file.php` : per-site QCD, raw or image download.
- Authentication: `authKey` query parameter. The key is free after login, **and each API must be activated
  separately** (403 "활용신청 필요" otherwise) (verified spec text). Times are **KST**.
- KMA's S-band network is dual-pol since the 2010s–2019 upgrades (**unverified** here; the UF moments must be
  checked with `nph-rdr_uf_inf`). The span of the raw archive on the API is **unverified**. The KMA open data
  portal (https://data.kma.go.kr/data/rmt/rmtList.do?code=10) also offers site data as "QCD / image / raw" with a
  login and a bulk-request queue (verified page text).

**QPE (verified spec).**
- `.../typ04/url/rdr_cmp_file.php?cmp=hsr|hsp|cpp|ppi|cmx&data=bin` : composite binaries. HSR is the Hybrid
  Surface Rainfall composite: the lowest unblocked-elevation reflectivity at 500 m, 5 min, 2305×2881 grid. KMA's
  operational rain estimate is HSR plus KMA's Z–R. Available since 2016 per an ESSD 2026 preprint (**unverified**).
- `.../typ01/cgi-bin/url/nph-rdr_cmp1_api` : HSR grid values (ASCII/binary). `nph-rdr_cmp_aws_all_pt_data` :
  composite echo at every AWS gauge, which is a ready-made radar–gauge pair table.
- **No gauge-adjusted RAR/QPE product exists on the API Hub** (I searched all 490 spec indexes for QPE/RAR: only
  QPF images). The historical RAR (2014–2019) is described on NASA's Korean QPE pages (**unverified** access).
- AWS gauges (10-min, about 500 stations) are on the same API Hub and are the better truth.

**Licence:** KOGL Type 1 (attribution) shown on data.kma.go.kr (verified badge; terms per dataset **unverified**).
**Notes:** this is the only fully open East-Asian monsoon/typhoon dual-pol S-band source with a programmatic
raw-volume API. One UF volume is likely 10–30 MB (**unverified**).

### 2.4 United States — NEXRAD + MRMS (already used)

- Level II: `s3://unidata-nexrad-level2/YYYY/MM/DD/SITE/` (the registry says the old `noaa-nexrad-level2`
  bucket was deprecated on 2025-09-01). Year prefixes 1991–2026 verified, e.g. `KTLX20240601_000353_V06`, about
  4.7 MB. Also `unidata-nexrad-level2-chunks` (real time) and `unidata-nexrad-level3`.
  https://registry.opendata.aws/noaa-nexrad/ (verified).
- MRMS: `s3://noaa-mrms-pds/{CONUS,ALASKA,HAWAII,CARIB,GUAM,...}/` (verified), with RadarOnly_QPE,
  MultiSensor_QPE Pass1/Pass2 and others in GRIB2. A Zarr/Icechunk hourly copy is at
  `s3://dynamical-noaa-mrms` (registry `dynamical-noaa-mrms`, verified).

### 2.5 Finland — FMI (already used)

- `s3://fmi-opendata-radar-volume-hdf5/YYYY/MM/DD/<site>/` (ODIM 2.3 volumes; year prefixes 2007–2026 and 11
  sites on 2024-06-01 verified). Composites and accumulations (RR, 1/12/24 h) are in
  `s3://fmi-opendata-radar-geotiff` (registry description verified). https://registry.opendata.aws/fmi-radar/.
- QPE is radar-based. Whether the accumulations are gauge-adjusted is **unverified**.

### 2.6 Australia — BoM / AURA (Monash + BoM)

**Raw (verified).** NCI THREDDS https://thredds.nci.org.au/thredds/catalog/rq0/catalog.html, "Level 1: Radar
Volumes": "volumetric weather radar data from the Australian operational weather radar network created by Monash
University and the Bureau of Meteorology. Data usage is under a **CC BY 4.0** licence. 79 weather radar sites ...
ODIM HDF5 ... reflectivity, and when available, Doppler velocity, spectrum width and dual-polarised measurements"
(verified catalog text, licence PDF `rq0_level1_license-cc4.pdf`).
Layout `rq0/<site id>/<year>/vol/` (e.g. site 2 has years 1993–2026, verified). The site list
`rq0/radar_site_list.csv` (verified) has 127 site-epochs, **25 flagged dual-pol**, including S-band Melbourne,
Mackay, Brisbane (Mt Stapylton/Marburg), Adelaide, Perth, Sydney, Townsville, Richmond, Toowoomba, Karratha,
Taroom and Greenvale, and C-band Gove, Geraldton, Dampier and others. That covers tropical cyclone and monsoon
regimes (Townsville, Karratha, Gove).
**QPE.** Rainfields (5-min, 1-h, since-9am and 24-h accumulations) is **not openly available as numbers**. The
anonymous FTP `ftp://ftp.bom.gov.au/anon/gen/radar/` holds only PNG images (`IDRxxA/B/C/D` rainfall images among
11 k PNGs, verified). Numeric Rainfields needs the registered/paid FTP (BoM user guide, from search; **unverified**
pricing). → **Use gauges (BoM daily/1-min AWS) as truth instead.**
**Notes:** the best long-term open dual-pol archive outside the US. It fails only the "official QPE" criterion.

### 2.7 Czech Republic — CHMI

**Raw (verified).** https://opendata.chmi.cz/meteorology/weather/radar/sites/{brd,ska}/vol_{z,u,v,w,zdr,rhohv,phidp}/hdf5/
ODIM HDF5 v2.0, one moment per file, `T_PAxx50_C_OKPR_YYYYMMDDhhmmss.hdf` (xx = part of the volume, GZ = main
volume), about 266 kB (Z). **About 3 days rolling (observed).** Documentation:
`radar_description_en.pdf` in the radar directory (verified), which lists Z, U, V, W, ZDR, RHOHV and PHIDP for
both radars.
**QPE (verified).** `composite/merge1h/hdf5/`: "merged 1h precipitation estimates from radar and rain gauges
(MERGE)", ODIM HDF5, every 10 min, `T_PASV23_C_OKPR_*.hdf` (about 16 kB). **About 7 days rolling (observed).**
Also `pseudocappi2km`, `maxz`, `echotop` and forecasts.
**Licence:** CHMI open data (HVD), probably CC BY 4.0 (**unverified**).
**Notes:** a small, clean, fully dual-pol, gauge-merged pair in central-European orography. Needs a harvester.

### 2.8 France — Météo-France

**Raw (verified, product spec).** The data.gouv entry "Données Radar" (https://www.data.gouv.fr/datasets/donnees-radar,
verified via the data.gouv API) points to the Météo-France API portal (https://portail-api.meteofrance.fr/,
verified 200). The technical PDFs are attached (verified and read):
- **PAM** (dual-pol radars): polar BUFR per antenna tour (tours A–H on a 5-min cycle), Zh, ZDR, ρHV, ΦDP at 0.5° ×
  240 m × 1066 gates (256 km; 400 km overseas), plus Σ and advection on Cartesian grids. About **2 GB/radar/day**.
  Coverage: metropolitan France, the Antilles and Réunion. **Tropical-cyclone radars in Réunion and the Antilles
  are a plus.**
- **PAG** (single-pol): Z (0.5° × 1 km), Σ and V in gzipped concatenated BUFR.
- BUFR uses Météo-France local descriptors. A decoding table zip `RADAR_tables_decodage.zip` is provided (verified link).
- The retention on the API is real-time only ("dernières données"; exact depth **unverified**). It needs a free
  account and API key.

**QPE (verified).**
- 5-min national rainfall ("lame d'eau") mosaic, quality-weighted: `IPRN21_C_LFPW` (1 km BUFR, 1536², about
  170 MB/day) and `IPRN20_C_LFPW` (500 m ODIM-style HDF5, 3472², about 600 MB/day), with quality code 0–100.
  Real-time product. Whether it is the gauge-calibrated ANTILOPE or radar-only is not stated (**unverified**).
  Monthly gauge calibration is applied to Z.
- **COMEPHORE** hourly radar+gauge reanalysis, 1 km, metropolitan France, **since 1997-01-01**, monthly tars of
  GeoTIFF (RR in 0.1 mm, ERR, QUALIF): https://www.data.gouv.fr/datasets/reanalyses-comephore (359 resources,
  verified).
**Licence:** Licence Ouverte v2 ("lov2", verified in the data.gouv API).
**Notes:** COMEPHORE is an excellent long gauge-merged reference, but the matching raw volumes are not archived
openly, so radar-wow must harvest PAM for new events. Mediterranean (Cévennes) heavy rain and Alpine terrain.
BUFR decoding is the main cost.

### 2.9 Switzerland — MeteoSwiss (open data since 2025)

- Docs: https://opendatadocs.meteoswiss.ch/d-radar-data (verified). **D5 Polar 3D:** single-site volumes are
  provided **only via the EUMETNET ORD API** (verified page), so DBZH, TH and VRADH only, 24 h. Dual-pol moments are
  not published openly. D2 reflectivity products are "expected in 2026".
- **D1 Precipitation (verified):** STAC collection
  `https://data.geo.admin.ch/api/stac/v1/collections/ch.meteoschweiz.ogd-radar-precip`. Products: PRECIP
  `RZCyyjjjHHMM*.h5` (5 min rain rate, radar-only), PRECIP-SV `TZC...`, **CombiPrecip** `CPCyyjjjHHMMQ_00060.*.h5`
  (60-min radar+gauge total every 5 min, plus a reanalysis that overwrites the hourly files 8 days later). ODIM
  HDF5, under 1 MB, Swiss LV95 (EPSG:2056). **14-day rolling window**. Archive on request.
- Licence: free use, cite "Source: MeteoSwiss" (verified).
- **Notes:** CombiPrecip in complex Alpine terrain is a valuable reference. The open volumes lack dual-pol and
  last only 24 h. Usable only with a harvester, and only for Z-based QPE.

### 2.10 Denmark — DMI

- STAC API https://opendataapi.dmi.dk/v1/radardata/collections (verified; the old `dmigw.govcloud.dk` host no
  longer resolves). Collections: `volume` ("Raw, unfiltered and unprocessed scanning data from each of DMI's radar
  stations"), `pseudoCappi`, `composite`. Items such as `dkbor_202606300400.vol.h5` with `scanType`
  doppler/fullRange; downloads from `.../radardata/download/<file>`. No key needed (verified).
- **Archive observed from 2026-06-30 onward** (earlier queries returned 0 items), so about 5 months rolling or
  since a system change. Moments in ORD: full DP + LDR.
- **No official QPE** open (composite = max reflectivity). → Not a QPE-validation candidate, but a good dual-pol
  source.

### 2.11 Norway — MET Norway

- Raw volumes: only via ORD (DBZH, TH, VRADH, 24 h, verified).
- QPE: radar-only hourly accumulation, `norway.mos.sri-acrr-1h.noclass-clfilter-vpr-clcorr-block.utm33-1000.YYYYMMDD.nc`,
  daily NetCDF, 1 km UTM33, **2010–2026**:
  https://thredds.met.no/thredds/catalog/remotesensingradaraccr/catalog.html (verified). A Nordic reflectivity
  mosaic archive is at `.../remotesensing/reflectivity-nordic/` (2018–, verified). Licence CC BY 4.0 (THREDDS footer, verified).

### 2.12 Sweden — SMHI

- API https://opendata-download-radar.smhi.se/api/version/latest/area (verified): per-site `qcvol` ODIM HDF5
  (e.g. `.../area/kiruna/product/qcvol/2026/12/04/radar_kiruna_qcvol_202612040500.h5`). **Only about 24 h**: the
  2025 year folders are empty (verified). Sweden `comp` composite: PNG/GeoTIFF since 2008-10-01 and HDF5 recent
  (verified).
- No official QPE open. Licence CC BY 4.0 (**unverified**).

### 2.13 Belgium — RMI

- Volumes only via ORD (behel, bejab, bewid; DBZH, TH, VRAD; 24 h, verified). The opendata.meteo.be catalogue
  (JS app) shows no radar or QPE datasets (I searched the bundle for "radar": no hits).

### 2.14 United Kingdom — Met Office

- **QPE (verified):** `s3://met-office-radar-obs-data/radar/YYYY/MM/DD/YYYYMMDDHHMM_ODIM_ng_radar_rainrate_composite_1km_UK.h5`,
  15-min, about 330 kB, **2024–2026** ("2-year rolling" per the registry). Radar-only surface rain-rate
  composite: https://registry.opendata.aws/met-office-uk-radar-observations/.
- **Raw:** NIMROD single-site polar data, including dual-pol ZDR/LDR scans, on CEDA
  (https://data.ceda.ac.uk/badc/ukmo-nimrod/data/single-site, directory verified). The data are under Met Office
  academic/government licences, some records are restricted ("REQUEST ACCESS"), and the format is the
  non-standard NIMROD polar binary (CEDA records via search; **unverified** per site).
- UK raw volumes are not on ORD (no `gb` sites in the listing, verified). → Research-licence route only.

### 2.15 Spain — AEMET

- Volumes via ORD only (15 radars; DBZH, TH, VRADH; 24 h, verified). The AEMET OpenData portal
  (https://opendata.aemet.es/centrodedescargas/inicio, verified 200) offers radar images. **No numeric QPE**
  (**unverified**).

### 2.16 Estonia, Poland, Croatia, others in ORD

- **Estonia** (eehar, eesur): full DP in ORD (verified). No national QPE found.
- **Poland IMGW:** 10 radars in ORD (Z, TH, V). The IMGW public data store (https://danepubliczne.imgw.pl/datastore,
  verified 200) is a JS app. An operational "Polrad" product tree was historically exposed; it could not be
  confirmed this time (**unverified**). No open QPE confirmed.
- **Austria GeoSphere:** no volumes in ORD. INCA 1 h 1 km radar+gauge analysis is open
  (`/grid/historical/inca-v1-1h-1km`, `inca-v2-1h-1km` on https://dataset.api.hub.geosphere.at/v1/datasets, verified).
  This is a QPE reference without matching raw data.

### 2.17 Japan — JMA

- **Raw:** the JMA catalogue (https://www.data.jma.go.jp/suishin/cgi-bin/catalogue/make_product_page.cgi?id=Radar,
  verified) lists per-radar polar echo intensity GPV and polar Doppler velocity GPV (GRIB2, 500 m × 0.7°, 10 min)
  and a per-radar Cartesian 15-level product, distributed through **JMBSC (支援センター), paid**. **No
  dual-polarisation moments are listed** (verified page), even though JMA has been upgrading to dual-pol since 2020.
- **QPE:** Radar/Raingauge-Analyzed Precipitation (解析雨量, 1 km, 30 min) and 250 m composite rain rate are paid
  JMBSC products (**unverified** pricing).
- **Kyoto University RISH archive** (http://database.rish.kyoto-u.ac.jp/arch/jmadata/, verified): "for education
  and research institutions". It carries JMBSC data, including the national composite radar GPV at
  `data/jma-radar/synthetic/original/YYYY/MM/DD/` (2003–2024+, verified): `..._RDR_GPV_Ggis1km_Phhlv_Aper5min_ANAL_grib2.bin.gz`
  (echo top) and `..._RDR_JMAGPV_Ggis1km_Prr05lv_ANAL_grib2.bin` (1 km 5-min precipitation intensity). **No
  single-site volumes and no 解析雨量** were found there.
- JMA WIS2 Global Cache on AWS (`s3://global-cache-of-japan/wis2/`, 24 h retention, verified) currently holds
  unrelated (non-JMA radar) items. Not a radar source.
- → **Not feasible as an open validation set.** The composite at RISH could be a QPE-only reference.

### 2.18 Japan — MLIT XRAIN (X-band MP)

- DIAS metadata pages `MLIT_XRAIN_raw` (verified via WebFetch). Raw X-MP data **since 2010-07-05**: H/V received
  power (normal and MTI), ΦDP, ρHV, V, W. Format document in Japanese. Download through the "XRAIN Original Data
  Download System" after an **application form**. **Research/education only, 3-year term, no modification, no
  third-party redistribution, delete after use.** The composite rain product is not downloadable on DIAS.
- → Worth an application for X-band typhoon/Baiu cases, but radar-wow cannot ship or re-host the data, and the
  official XRAIN rain product needs a separate request.

### 2.19 Taiwan — CWA

- Open data: QPESUMS 1-h QPE `O-B0045-001` (JSON/XML, every 10 min, Open Government Data Licence 1.0, free key) via
  `https://opendata.cwa.gov.tw/fileapi/v1/opendataapi/O-B0045-001?Authorization=<key>&format=JSON` (data.gov.tw
  page verified). QPESUMS composite echo `data.gov.tw/dataset/76629` (0.0125°, 921×881). The AWS bucket
  `s3://cwaopendata` holds "latest" files only (verified: no radar volumes; `O-A0043` HDF files are satellite).
- **No open single-radar volumes.** → QPE-only reference. Raw data need a research agreement with CWA (**unverified**).

### 2.20 Canada, Brazil, India, Colombia

- **ECCC:** Datamart `https://dd.weather.gc.ca/today/radar/{CAPPI,DPQPE,24_HR_ACCUM}/GIF/` (verified). Images only,
  no volumes. HRDPA/CaPA analyses exist but their current path was not confirmed (**unverified**). Not usable for raw.
- **Brazil:** no open national volume archive confirmed (CEMADEN/DECEA data on request; **unverified**).
- **India IMD:** volumes not open. For reference, ISRO's TERLS C-band data on MOSDAC (https://mosdac.gov.in/, verified
  200) are already being read in radar-wow. There is no official IMD radar QPE product to compare against.
- **Colombia IDEAM** (bonus open raw): `s3://s3-radaresideam/l2_data/YYYY/MM/DD/<radar>/` (Bogota, Carimagua,
  Guaviare, santa_elena, ...), Vaisala PPI-volume NetCDF (`1399BOG-20240601-000109-PPIVol-1e52.nc`, about 60 MB, or
  10 MB gz), **2018-06 onward**, one-day delay (https://registry.opendata.aws/ideam-radares/, verified). Tropical
  Andes, **no official QPE**.

---

## 3. Ranked shortlist: networks to add as radar-wow validation datasets

Criteria, in order: (1) open raw volumes **and** official QPE over the same period, (2) dual-pol, (3) climate
diversity (monsoon/typhoon, orography, tropics), (4) archive depth (so no harvester is needed), (5) reader cost.
NEXRAD+MRMS and FMI are already in radar-wow and are not ranked.

| Rank | Network | Why | Gaps / caveats | Reader and fetcher work needed |
|---|---|---|---|---|
| **1** | **KNMI (NL)** | ~10 yr of dual-pol C-band volumes (Herwijnen 2016–, Den Helder) **plus** gauge-adjusted 5-min/1-h/24-h QPE (2008–) and real-time RTCOR; CC BY 4.0 | Only 2 radars; flat maritime climate; free API key | KNMI volume HDF5 is ODIM-like with KNMI-specific groups/attributes: check `core.open_volume` on a sample and add a quirks shim. **New:** KNMI HDF5 RAC/RTCOR grid reader (polar-stereographic `geographic` attrs, `image1/image_data`, calibration formula string). Fetcher for the Data Platform `files` API with key and pagination. Den Helder: untar step. |
| **2** | **KMA (KR)** | S-band dual-pol network, **East-Asian monsoon (Changma) and typhoons**, raw UF by API plus the HSR composite and AWS gauge pairs from the same API | No gauge-adjusted official QPE (HSR = radar-only); raw archive depth and moments still to confirm; per-API activation; KST times | **UF reader** (xradar/Py-ART UF backends exist; wrap in `core.open_volume` and confirm KMA UF moment names and DP fields). **HSR composite binary reader** (gzipped, 2305×2881, header per KMA "레이더 합성자료 포맷 정의서"; LCC projection; dBZ×100). API client with `authKey` and KST↔UTC handling. Optional: `rdr_file_down_nc.php` NetCDF path as fallback. |
| **3** | **DWD (DE)** | 17 dual-pol C-band radars incl. KDP, gauge-adjusted RADOLAN RW (2005–), YW, RADKLIM (2001–); fully open, no key | **Raw volumes only ~2 days**: needs a continuous harvester (~40–50 GB/day for all) or event-driven capture | **Per-moment per-sweep ODIM assembly**: extend `core.opera_files` to group DWD `sweep_vol_<moment>/<site>/hdf5/filter_*/` files by timestamp and elevation index (00–09) into one volume, and handle `sweep_pcp` (terrain-following) separately. RADOLAN RW/YW/RY reader (binary plus the newer HDF5 RW) via wradlib or native, on the 900×900 / 1100×900 stereographic grid. Cron harvester. |
| **4** | **AURA (AU)** | CC BY 4.0 ODIM volumes **1993–present**, 25 dual-pol site-epochs incl. **tropical cyclone/monsoon** (Townsville, Karratha, Gove), S and C band | **No open numeric official QPE** (Rainfields PNG only), so validate against BoM gauges instead | Minimal: ODIM HDF5 is already supported. Add a THREDDS/HTTP fetcher for `rq0/<id>/<year>/vol/` (daily zips) and site-epoch metadata from `radar_site_list.csv`. Add a BoM gauge loader for truth. |
| **5** | **Météo-France** | Dual-pol PAM tours in metropolitan France **and Réunion/Antilles (tropical cyclones)**; 5-min QPE mosaic; COMEPHORE hourly radar+gauge reanalysis 1997–; Licence Ouverte | Volumes real-time only (harvest); free API key; ~2 GB/radar/day | **BUFR polar reader** with MF local tables (from `RADAR_tables_decodage.zip`; ecCodes or pybufrkit) and tour (A–H) to volume assembly. Lame d'eau ODIM-style HDF5 reader (500 m) and COMEPHORE GeoTIFF reader (stereographic, 1536²). API-portal client. |
| **6** | **CHMI (CZ)** | Full dual-pol (Z, U, V, W, ZDR, RHOHV, PHIDP) ODIM plus **gauge-merged MERGE 1 h**; open, no key; central-European orography | Raw ~3 days, MERGE ~7 days (harvest); 2 radars | Same per-moment assembly as DWD (`vol_<moment>/hdf5/T_PAxx50_*` naming, part codes). MERGE is ODIM composite (existing reader likely suffices). Cron harvester. |
| **7** | **MeteoSwiss (CH)** | Alpine terrain; **CombiPrecip** radar+gauge 1 h plus PRECIP; STAC API, no key | Volumes only via ORD: **Z/V only, 24 h**; CombiPrecip 14 days | ORD EDR client (shared with all of Europe). STAC client for `ch.meteoschweiz.ogd-radar-precip`. ODIM composite in LV95 (EPSG:2056) projection handling. |
| **8** | **ORD + OPERA ACRR (21 European countries)** | One API for 150 radars; the OPERA RATE/ACRR composite is a common radar-only QPE; adds NL/DK/EE/HR dual-pol and Iberian/Nordic/Balkan climates | 24 h only; mostly Z/V; OPERA QPE is radar-only, not national gauge-adjusted | Generic EDR client (`items` → per-scan ODIM download), daily harvester, then reuse `core.opera_files`. |

**Watch list (not ranked):** **DMI** (full DP volumes for ~5 months, but no QPE); **MET Norway** (QPE 2010–, raw only
24 h); **UK** (QPE open on AWS, raw under CEDA licence and NIMROD format); **XRAIN Japan** (X-band MP since 2010,
research licence and application, no redistribution: worth applying for typhoon cases); **JMA/CWA** (QPE or
composite only; raw is paid or needs an agreement); **IDEAM Colombia** (open tropical raw volumes 2018–, no
official QPE, so use gauges).

## 4. Practical notes for using official QPE as "ground truth"

- Official products are **references, not truth**. RADOLAN RW, KNMI RAC MFBS, CombiPrecip, CHMI MERGE and
  COMEPHORE all ingest gauges, so comparing radar-wow radar-only QPE with them mixes radar error and adjustment
  skill. Report both (a) radar-wow vs official and (b) both vs **withheld gauges** (gauges not used in the official
  adjustment, or leave-one-out).
- Use the **climatological or reanalysis versions** where they exist (KNMI RAC 2.0, RADKLIM, CombiPrecip 8-day
  reanalysis, COMEPHORE). They use validated gauges and are more stable than the real-time products.
- Time conventions differ: RADOLAN RW is labelled at the end of the hour (HH:50 in production), KMA uses KST, and
  CombiPrecip hourly files are overwritten after 8 days. COMEPHORE uses the end of the accumulation period.
- Grids: DWD polar stereographic (RADOLAN), KNMI polar stereographic, MeteoSwiss LV95, MF polar stereographic
  1536², KMA LCC 500 m. radar-wow's mosaic module should regrid its output to each official grid rather than the reverse.
- Harvester budget for short-retention sources (DWD all sites/moments ≈ 40–50 GB/day; MF PAM ≈ 2 GB/radar/day;
  CHMI and ORD are small). On Vista, keep raw in `$SCRATCH` and only the selected event sets in `$WORK`.

## 5. Sources fetched (verification log)

DWD opendata listings (`weather/radar/sites/`, `radolan/`, `composite/`, CDC `grids_germany/{hourly,5_minutes}/radolan/...`);
KNMI dataset pages (radar-volume-full-herwijnen-1-0, radar-tar-volume-denhelder-1-0, rad-nl25-rac-mfbs-{5min,01h,24h,em-5min}-2-0,
nl-rdr-data-rtcor-5m-1-0, radar-reflectivity-composites-2-0); MeteoSwiss opendatadocs D, D1, D5; MeteoGate ORD
openapi.json, /collections/observations, /locations, /items; EUMETNET ORD docs; data.gouv API (donnees-radar,
reanalyses-comephore) and the three Météo-France PDFs; DMI opendataapi.dmi.dk STAC; MET Norway THREDDS
(remotesensingradaraccr, reflectivity-nordic); SMHI radar API; CHMI opendata listings plus radar_description_en.pdf;
CEDA ukmo-nimrod directory; AWS registry pages and anonymous S3 listings (unidata-nexrad-level2, noaa-mrms-pds,
fmi-opendata-radar-volume-hdf5, met-office-radar-obs-data, s3-radaresideam, global-cache-of-japan, cwaopendata);
NCI THREDDS rq0 catalog, radar_site_list.csv; BoM anon FTP listing; KMA API Hub `llms.txt`, `specs/04-radar/index.md`
and yml specs; data.kma.go.kr radar pages; JMA product catalogue; Kyoto RISH jmadata listings; DIAS MLIT_XRAIN_raw;
data.gov.tw O-B0045-001; ECCC Datamart; GeoSphere dataset API; opendata.meteo.be bundle.
