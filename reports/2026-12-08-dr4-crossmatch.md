# Gaia DR4 catalogue tables x the 100 pc white dwarfs: first look

Written 2026-12-05 (investigador), dated for the 2026-12-08 deadline. Code: `wdplanets/labs/dr4_common.py`
(cross-match), `wdplanets/labs/dr4_variability.py` (table joins), `wdplanets/labs/dr4_exocand_wd.py` (new: masses
for the white-dwarf hosts). Output table: [`data/dr4_wd_exoplanet_candidates.csv`](../data/dr4_wd_exoplanet_candidates.csv).

## Summary

- 16,670 of our 16,676 white dwarfs (99.96 %) have a Gaia DR4 counterpart; 16,635 are `probable_match` in
  `dr3_neighbourhood`, 33 keep the same source_id, 2 are nearest-neighbour matches. Six DR3 ids have no counterpart
  through `dr3_neighbourhood`, among them Stein 2051 B (high proper motion); its DR4 id equals the DR3 one. All
  16,670 matched stars have DR4 epoch photometry and epoch astrometry (`all_source_flags`).
- `vari_planetary_transit` (1,007 sources) and `vari_compact_companion` (6,224 sources) contain **none** of our
  white dwarfs.
- `gaia_exoplanet_candidates` (9,595 rows) contains **14** of our white dwarfs (13 through the DR3->DR4 match plus
  Stein 2051 B). All 14 are ESA's published candidates, not ours. One is already flagged SPURIOUS by ESA
  (WD 0141-675, the refuted DR3 candidate) and two have the long-period/poorly constrained solution types.
- ESA's mass table (`nss_masses`) assumes m1 = 0.65 Msun for every white-dwarf host and gives companion masses as
  intervals 0.001-0.97 Msun. Recomputed with each star's own mass (Gentile Fusillo et al. 2021) and a dark
  companion, the 12 entries with an orbit give 2-42 Jupiter masses: 2 near 2-2.5 M_J (both with orbits as long as
  the 5.5-yr DR4 baseline; one in a known wide binary), 3 between 11 and 15 M_J, and 7 between 24 and 42 M_J
  (brown-dwarf range). The other two have no orbit (van Maanen 2, acceleration solution; WD 0141-675, spurious).
- Separately, the Gaia DR4 10 pc paper (arXiv:2612.03619, Table 9, "Robust solutions") lists a 0.38 +/- 0.13 M_J
  companion candidate on a 403 +/- 12 d orbit around the DQ8 white dwarf EGGR 41 (WDJ043747.41-084910.62, 9.4 pc).
  It is not in `gaia_exoplanet_candidates`. This is ESA's result, published 2026-12-02.
- The DR4 brown-dwarf-desert paper (arXiv:2612.06171) states that white-dwarf hosts were excluded from its
  analysis (its Section 3 and Appendix B.2). The white-dwarf entries in the candidate table come from the
  `ExoProba`/`LowmassProba` channels and the DR3 list.
- Nothing here is a discovery of ours, and no entry is vetted. The value for this project is a short, WD-specific
  list with proper host masses, our TESS and WISE results attached, and a literature status per object.

## Data

| File | Rows | Source |
|---|---|---|
| `data/dr4/full/gaia_exoplanet_candidates.csv` | 9,595 | ESA Gaia archive, gaiadr4, downloaded 2026-12-05 |
| `data/dr4/full/vari_planetary_transit.csv` | 1,007 | same |
| `data/dr4/full/vari_compact_companion.csv` | 6,224 | same |
| `data/dr4/exocand_wd_nss_two_body_orbit.csv`, `exocand_wd_nss_masses.csv` | 16, 13 | gaiadr4.nss_two_body_orbit / nss_masses for the WD candidates |
| `data/dr4/dr3_dr4_xmatch.csv`, `xmatch_summary.json` | 16,670 | gaiadr4.dr3_neighbourhood x all_source_flags (ARI Heidelberg TAP) |
| `data/catalog/wd_100pc.csv` | 16,676 | Gentile Fusillo et al. (2021), Pwd >= 0.75, d <= 100 pc |
| `research/targets.csv` | 3,339 | our TESS survey (finished 2026-11-30) |
| `data/irx/irx_first_pass.csv` | 12,477 | our WISE/Legacy Survey DR11 excess test |
| `data/dr4/papers/2612.03619.txt`, `2612.06171.txt` | | Gaia DR4 papers (arXiv, 2026-12-02/03) |

## Method

1. Cross-match: DR3 ids of the sample in IN() lists of 500 against `dr3_neighbourhood` joined with
   `all_source_flags`; per DR3 source keep `probable_match`, else the same id, else the nearest with |dG| < 0.5.
2. The three small tables were downloaded whole and joined locally on the DR4 source_id.
3. For the exoplanet-candidate hosts, the companion mass was solved from the photocentric orbit,
   a0[au] = a0[mas]/parallax, a0^3 = m2^3 (m1+m2)^-2 P^2 (au, yr, Msun), with m1 = MassH. This assumes the
   companion gives no light; a luminous companion makes the photocentre orbit smaller, so the mass is then a lower
   limit and the companion could be a star. Where two solutions exist for a star, the one with the higher
   `significance` is used (the periods agree within errors in every case).
4. Each host was looked up in SIMBAD (Harvard mirror; identifiers and the full reference list) and arXiv (API search
   by name and by "Gaia DR4" + "white dwarf"), and in the DR4 papers above by source_id.

## Results

### The 14 white-dwarf entries in `gaia_exoplanet_candidates`

Masses in Jupiter masses for a dark companion; "TESS" is our survey status; "W1 sig" is our W1 excess in sigma
(> 3 would indicate a cool companion or dust; NaN = no clean WISE measurement).

| WD (catalogue name) | Common name | d (pc) | Gaia id | Solution | P (d) | signif. | m2 (M_J) | TESS | W1 sig | Literature (SIMBAD/arXiv) |
|---|---|---|---|---|---|---|---|---|---|---|
| WDJ004909.90+052318.99 | van Maanen 2 (WD 0046+051) | 4.3 | ASOI-07932 | acceleration (jerk) | - | - | - | no TIC | - | heavily studied (266 refs); in the DR4 10 pc paper's WD table |
| WDJ043112.57+585841.29 | Stein 2051 B (WD 0426+588) | 5.5 | ASOI-01310 | poorly constrained | 2011 | 4.6 | 2.1 | searched | - | wide binary with Stein 2051 A (itself A+C in the 10 pc paper); 142 refs. The A-B orbital motion is the obvious alternative |
| WDJ004126.03-222102.29 | WD 0038-226 (LHS 1126) | 9.1 | ASOI-06653 | alternative, flags=2^40 | 2.04 | 5.1 | 24 | searched (best 2.047 d, SDE 5.0) | -6.5 (IR deficit, known CIA) | 121 refs; DQpec/ultracool; listed in 2026 speckle double-star measures |
| WDJ014300.98-671830.35 | WD 0141-675 | 9.7 | ASOI-00008 | DR3 orbital | - | - | - | searched | -4.7 | DR3 candidate refuted (arXiv:2310.05778; 2026AJ 171 279); ESA comment SPURIOUS |
| WDJ141159.17-592044.99 | WD 1408-591 | 14.4 | ASOI-06167 | orbital | 10.61 | 5.1 | 13 | searched (nothing) | - | 16 refs, none about companions |
| WDJ174950.15+824626.06 | WD 1756+827 (EGGR 199) | 16.3 | ASOI-02222 | orbital, e = 0.69 | 1896 | 8.4 | 2.5 | no TIC | - | 94 refs; listed in 2026 speckle double-star measures (not read yet) |
| WDJ094846.64+242125.88 | WD 0945+245 (PG 0945+246) | 36.2 | ASOI-01464 | orbital | 124.3 | 27.0 | 42 | searched | 0.2 | 70 refs; SIMBAD type "**" (double star); magnetic WD |
| WDJ221321.31+034911.08 | LP 579-33 | 41.2 | ASOI-03036 | orbital | 1525 | 5.7 | 27 | not searched (G = 17.8) | -2.1 | 7 refs, catalogues only |
| WDJ013028.05-383038.49 | WD 0128-387 | 53.8 | ASOI-06796 | alternative | 60.8 | 7.5 | 27 | searched | -0.4 | 28 refs, none about companions |
| WDJ203816.85-530425.34 | WD 2034-532 (L 279-25) | 62.1 | ASOI-00033 | orbital | 462.5 | 18.5 | 15 | searched | -1.4 | DR3 candidate; spectroscopic follow-up of DR3 candidates (2023AJ 165 266) and Gaia-4b/5b paper cite it |
| WDJ184059.33+395001.50 | - | 64.2 | ASOI-02852 | alternative | 243.8 | 25.2 | 29 | searched | 8.0 in W1 only, blended (fracflux 0.56) | DR3 multiplicity paper; ML astrometric-orbit paper (2025MNRAS 537 1130) |
| WDJ202425.76+333643.95 | - | 75.5 | ASOI-02560 | alternative | 1150 | 8.7 | 11 | not searched (G = 17.1) | - | 7 refs, catalogues only |
| WDJ094156.22-153214.49 | WD 0939-153 | 84.7 | ASOI-06970 | alternative | 74.3 | 3.7 | 39 | searched | -0.5 | 21 refs, none about companions |
| WDJ054625.88-203436.47 | - | 95.0 | ASOI-06643 | alternative | 378.9 | 5.8 | 24 | not searched (G = 17.7) | 13.8, but blended (fracflux 12) | 9 refs, catalogues only |

Notes on individual objects:

- **WD 1408-591** (14.4 pc, P = 10.6 d, 13 M_J): if real, a brown dwarf at ~0.09 au around a 6,650 K white dwarf,
  which would be rare. The significance (5.1) is low. The predicted radial-velocity semi-amplitude of the white
  dwarf is ~1.6 km/s (our arithmetic, for sin i ~ 1), measurable from H-alpha with a large telescope. Our TESS
  search found nothing at 10.6 d; at Gaia's inclination (84 +/- 9 deg) a transit is not expected anyway (it needs
  i > ~89.9 deg).
- **WD 0038-226**: the Gaia astrometric period (2.0384 d) and our TESS best period for this star (2.0468 d,
  SDE 5.0, below our threshold) are close but not equal (0.4 %). Checked 2026-12-05: a Lomb-Scargle periodogram
  of each TESS sector (S3, 2018: rms 11.4 ppt; S107, 2026: 10.3 ppt) shows no power at 2.0384 d (amplitude
  < 0.3 ppt, folded bins scatter +/- 1 ppt), and the strongest peaks (0.30 d, 0.56 d) are not significant
  (FAP 0.09, 0.67). The TESS 2.047 d value was noise; the coincidence is chance. An astrometric companion of
  24 M_J would not be expected to show in photometry anyway at 5,500 K.
- **WD 1756+827** and **Stein 2051 B** give the only Jupiter-mass values (2.5 and 2.1 M_J), both from orbits as long
  as or longer than the DR4 baseline (66 months). Stein 2051 B is in a known wide binary, so its signal is most
  likely the binary's orbital curvature.
- Besides WD 1756+827 (8.4, above), the signals with significance > 7 are WD 0945+245 (27.0; 42 M_J), WDJ1840+3950 (25.2;
  29 M_J), WD 2034-532 (18.5; 15 M_J), WDJ2024+3336 (8.7; 11 M_J) and WD 0128-387 (7.5; 27 M_J). For white dwarfs a
  10-40 M_J companion on a 60-1,200 d orbit would itself be rare; equally, an unresolved low-mass star would make
  the photocentre orbit look smaller. Our WISE test shows no clean infrared excess for any of them (WDJ1840+3950
  and WDJ0546-2034 are blended), which argues against M-dwarf companions but does not rule out old, cold brown dwarfs.

### EGGR 41 in the DR4 10 pc paper

arXiv:2612.03619, Table 9, robust solutions: EGGR 41 (Gaia DR4 3186021141200137472, DQ8, G = 13.62),
M_WD = 0.614 +/- 0.002 Msun, companion 0.38 +/- 0.13 M_J, P = 403 +/- 12 d, a0 = 0.056 +/- 0.020 mas, a = 0.907
+/- 0.019 au (circular fit). In our files this is WDJ043747.41-084910.62 at 9.4 pc; our TESS search found nothing
(best period 11.6 d, SDE 4.3). The paper's text names it as the only white-dwarf host among its 19 single stars with
orbital signals.

### Negative results

- No white dwarf of the 100 pc sample is among the 1,007 DR4 planetary-transit candidates or the 6,224 compact-
  companion (ellipsoidal) candidates.

## Limitations

- The big tables (`vari_classifier_result`, `vari_eclipsing_binary`, `vari_short_timescale`, `nss_two_body_orbit`
  for all 16,670 stars, `nss_acceleration_astro`) are being queried now (`logs/dr4_vari.log`); their results will be
  added in a second section. Until then, white dwarfs with DR4 astrometric orbits that ESA did not flag as
  exoplanet candidates are not counted here.
- The dark-companion masses ignore companion light and use photometric white-dwarf masses; uncertainties on a0
  (10-30 %) propagate to ~10-30 % on m2 for small companions.
- SIMBAD titles were read, not the papers; the 2026 speckle double-star paper (2026AJ 171 149) could not be read
  (ADS blocks scripts), so whether it resolves companions to WD 1756+827, WD 0038-226 or van Maanen 2 is unknown.
- None of these entries has passed our vetting checklist, and every one is ESA's candidate.

## References

- Gaia Collaboration (2026), Gaia DR4: High-accuracy dynamics of the nearest stars, arXiv:2612.03619.
- Gaia Collaboration (2026), Gaia DR4: Exploring the brown-dwarf desert and the architectures of multiple systems,
  arXiv:2612.06171.
- Gaia Collaboration (2026), Gaia DR4: Astrometric orbit determination for exoplanet discovery, arXiv:2612.02820
  (downloaded; no white-dwarf discussion found).
- Gentile Fusillo N. P. et al. (2021), MNRAS 508, 3877.
- WD 0141-675 follow-up: arXiv:2310.05778; 2026AJ....171..279V (title only, via SIMBAD).
- Limbach M. A. et al. (2024), ApJL 973, L11 (MEOW; WD 0310-688, not one of these objects; SIMBAD lists
  WD 1756+827 in it, presumably as a survey target).
