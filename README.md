[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000746-blue)](https://doi.org/10.82901/nemar.nm000746)

# Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

## Overview and scope of this NEMAR deposit

BIDS-NIRS (`BIDSVersion` `1.10.0`, SNIRF 1.1) conversion of the public functional near-infrared spectroscopy (fNIRS) release **"Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity"** (`10.5281/zenodo.22314785`, Version `1.0.0`, https://zenodo.org/records/22314785). This release includes all `30` participants (`sub-01` through `sub-30`) and all `90` raw prefrontal fNIRS SNIRF recordings across `task-restingstate`, `task-lowcomplexity`, and `task-highcomplexity` (`48` channels per recording: 22 long-separation and 2 short-separation source-detector pairs across 757 and 843 nm wavelengths on an Artinis Brite MKII system, sampled at `25 Hz` in 83 runs and `75 Hz` [`75.0002 Hz` exact] in 7 runs, with `MeasurementDate` coarsened to `2025-01-01`). `participants.tsv` provides `participant_id`, `age`, `sex`, and `handedness`.

## Source and citation

- **Source title**: Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity
- **Source dataset DOI**: https://doi.org/10.5281/zenodo.22314785
- **Source URL**: https://zenodo.org/records/22314785
- **Pinned source version**: `1.0.0`
- **Creators (repository metadata)**: Macias-Velasquez, Sharon; Guevara, Edgar; Medellín-Castillo, Hugo I.; Torres-Galván, Juan Carlos; Amaral-Navarro, Andrea Celeste; Portillo, Erick
- **Licence**: `CC-BY-4.0` (full official text in `LICENSE`)
- **How to cite**: Please cite Macias-Velasquez, S., Guevara, E., Medellín-Castillo, H. I., Torres-Galván, J. C., Amaral-Navarro, A. C., & Portillo, E. (2026). "Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity" (Zenodo Version 1.0.0, https://doi.org/10.5281/zenodo.22314785).

## Dataset summary (measured at HEAD)

- **Modality**: Raw continuous-wave functional near-infrared spectroscopy (`DatasetType: "raw"`, `nirs`, SNIRF 1.1)
- **Participants**: `30` (`sub-01`..`sub-30`, 0 BIDS session levels; `participants.tsv` columns: `participant_id`, `age`, `sex`, `handedness`)
- **SNIRF recordings**: `90` recordings (`3` task runs per participant; `28.64` hours total)
- **BIDS task labels**: `restingstate` (`task-restingstate`, 30 runs), `lowcomplexity` (`task-lowcomplexity`, 30 runs), `highcomplexity` (`task-highcomplexity`, 30 runs)
- **Channels per recording**: `48` optical `NIRSCWAMPLITUDE` channels per recording (`24` source-detector pairs: 22 long + 2 short x `2` wavelengths 757/843 nm)
- **Sampling frequencies**: `25 Hz` (83 recordings) and `75 Hz` (`75.0002 Hz` exact, 7 recordings: `sub-01` high/low, `sub-02` high/low, `sub-16` high, `sub-17` high, `sub-30` low)
- **Header acquisition dates (`MeasurementDate`)**: `2025-01-01` (coarsened to year-only across all 90 SNIRF headers so no day- or month-level dates are retained)

## Licence and ethics

- **Licence**: Distributed under `CC-BY-4.0`, matching the open licence of the upstream Zenodo release (`LICENSE`).
- **Ethics**: Approved by the Comité de Ética en Investigación, Hospital Central 'Dr. Ignacio Morones Prieto' (IRB protocol `24-CEI-001-20160427`, recorded in `dataset_description.json` `EthicsApprovals`); the Zenodo `1.0.0` record additionally states: *"The study followed the Declaration of Helsinki and institutional data-confidentiality policies. Electronic informed consent was obtained before participation and data were handled anonymously."*

## Conversion and provenance

- Continuous-wave optical time-series samples, time vectors, optode/probe coordinates, and event onsets/durations were converted to BIDS-NIRS SNIRF without filtering, resampling, or rescaling (`code/` contains the sanitized conversion, pipeline, paper-match, and QC scripts).
- Original `sourcedata/` provenance files were removed from this NEMAR copy on 2026-12-25. Upstream condition ZIP archives, Homer3 processed `.mat` derivatives, group connectivity matrices, and the upstream `participants.csv` spreadsheet remain available at https://doi.org/10.5281/zenodo.22314785.
- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control summary (`dataset_description.json`, `README.md`, `summary.json`, and `report.html`), and `derivatives/fnirs-montage/` holds optode montage coordinate tables.

Note: Any timestamps appearing in `derivatives/neuralreport/` or `code/` reflect automated QC processing or upstream download/retrieval times, not participant recording/acquisition dates.

## Directory layout

```text
nm000746/
├── dataset_description.json
├── README
├── CHANGES
├── LICENSE
├── participants.tsv
├── participants.json
├── task-highcomplexity_events.json
├── task-lowcomplexity_events.json
├── task-restingstate_events.json
├── sub-01/ .. sub-30/            # 30 participant directories
│   └── nirs/                     # 90 runs: *_nirs.snirf, *_nirs.json, *_channels.tsv, *_events.tsv (task runs), *_coordsystem.json, *_optodes.tsv
├── derivatives/
│   ├── fnirs-montage/            # Optode montage coordinate tables
│   └── neuralreport/             # dataset_description.json, README.md, summary.json, report.html
├── code/                         # Sanitized conversion, pipeline, paper_match, processing, and QC scripts
```

## Known issues

- Optode layout distances in the source montage reflect the upstream configuration as provided; users applying Beer-Lambert / optical-density modeling should verify source-detector separations carefully (see CHANGES 1.0.6).
- Automated QC identified 2 outlier recordings; see `derivatives/neuralreport/summary.json` for details.

## Channel quality

In `*_channels.tsv`, 46 of the 4,320 channel entries in 16 recordings (6 participants) are marked `bad`. `status_description` gives the reason. No recording was changed.

Each recording was divided into windows of one second. The typical light of a recording is the median over its channels of each channel's median. A channel is marked `bad` if, for at least half of the windows, one of these holds:

- it is constant, or it is bright and flat at a ceiling (standard deviation below 0.01% of the mean);
- its mean is below 1% of the typical light, and no heartbeat is visible in its spectrum.

| Reason | Channels | Recordings | Participants |
| --- | --- | --- | --- |
| Constant | 11 | 6 | 2 |
| Saturated at about 0.95 | 2 | 1 | 1 |
| Probably saturated at about 0.88 | 20 | 10 | 4 |
| Dark, no heartbeat | 13 | 7 | 3 |

**Heartbeat test.** The spectrum is the median over segments of 25 seconds. At the pulse frequency common to the recording's channels (searched from 0.8 to 2 Hz), a peak at least twice as high as its surroundings counts as a heartbeat. The test needs a sampling rate of at least 8 Hz and two minutes of data, and it is used only where at least 80% of the channels with normal light pass it. Movement can hide a heartbeat, and channels close to the limit can fall on either side.

**Dark channels.** The table lists the 34 channels below 1% of the typical light in at least half of the windows, apart from the constant ones. The 13 marked `bad` are in bold. The other 21 are still marked `good`, because a heartbeat is visible. They are weak; check them before computing HbO and HbR.

| Recording | Dark channels |
| --- | --- |
| sub-22_task-lowcomplexity_acq-tf | S8_D6 757 |
| sub-22_task-restingstate | S8_D6 757 |
| sub-23_task-highcomplexity | **S6_D5 757** |
| sub-23_task-lowcomplexity_acq-tf | **S6_D5 757** |
| sub-23_task-restingstate | **S6_D5 757** |
| sub-26_task-highcomplexity | S8_D8 757, S8_D8 843 |
| sub-26_task-lowcomplexity_acq-tf | S8_D8 757, S8_D8 843 |
| sub-26_task-restingstate | S8_D8 757, S8_D8 843 |
| sub-27_task-highcomplexity | S5_D2 757 |
| sub-28_task-highcomplexity | **S5_D2 757**, **S6_D6 757**, S6_D7 757, S8_D7 757 |
| sub-28_task-lowcomplexity_acq-tf | **S5_D2 757** |
| sub-28_task-restingstate | S5_D2 757 |
| sub-29_task-highcomplexity | **S8_D6 757**, **S8_D7 843**, **S9_D6 757**, **S9_D6 843** |
| sub-29_task-lowcomplexity_acq-tf | S5_D2 757, S8_D6 757, S9_D6 757, S9_D6 843 |
| sub-29_task-restingstate | S5_D2 757, **S8_D6 757**, **S9_D6 757**, **S9_D6 843** |
| sub-30_task-highcomplexity | S9_D6 757 |
| sub-30_task-lowcomplexity_acq-tf | S9_D6 757 |
| sub-30_task-restingstate | S8_D7 757, S9_D6 757 |

**Constant and saturated channels.** S8_D6 in sub-28 and S8_D7 in sub-29 stay at or near the smallest stored value. S7_D4 in sub-28 stays at the ceiling of about 0.95. S10_D8 stays at about 0.88, and its values at 757 and 843 nm are nearly the same, so it is probably saturated too; this is not confirmed. All channels in this table are marked `bad`.

| Recording | Constant or saturated channels |
| --- | --- |
| sub-16_task-highcomplexity | S10_D8 757, S10_D8 843 |
| sub-16_task-lowcomplexity_acq-tf | S10_D8 757, S10_D8 843 |
| sub-16_task-restingstate | S10_D8 757, S10_D8 843 |
| sub-23_task-highcomplexity | S10_D8 757, S10_D8 843 |
| sub-23_task-lowcomplexity_acq-tf | S10_D8 757, S10_D8 843 |
| sub-23_task-restingstate | S10_D8 757, S10_D8 843 |
| sub-24_task-highcomplexity | S10_D8 757, S10_D8 843 |
| sub-24_task-lowcomplexity_acq-tf | S10_D8 757, S10_D8 843 |
| sub-24_task-restingstate | S10_D8 757, S10_D8 843 |
| sub-25_task-restingstate | S10_D8 757, S10_D8 843 |
| sub-28_task-highcomplexity | S8_D6 757, S8_D6 843 |
| sub-28_task-lowcomplexity_acq-tf | S7_D4 757, S7_D4 843, S8_D6 757, S8_D6 843 |
| sub-28_task-restingstate | S8_D6 757, S8_D6 843 |
| sub-29_task-highcomplexity | S8_D7 757 |
| sub-29_task-lowcomplexity_acq-tf | S8_D7 757, S8_D7 843 |
| sub-29_task-restingstate | S8_D7 757, S8_D7 843 |

**No heartbeat in other channels.** In 38 more channels, no heartbeat is visible, but they get at least 1% of the typical light, so they are not marked. Number of channels by recording: sub-06_task-highcomplexity (1), sub-06_task-lowcomplexity_acq-tf (2), sub-14_task-highcomplexity (7), sub-14_task-lowcomplexity_acq-tf (1), sub-15_task-highcomplexity (5), sub-15_task-lowcomplexity_acq-tf (3), sub-22_task-highcomplexity (2), sub-22_task-lowcomplexity_acq-tf (2), sub-22_task-restingstate (2), sub-23_task-lowcomplexity_acq-tf (1), sub-25_task-lowcomplexity_acq-tf (1), sub-28_task-lowcomplexity_acq-tf (2), sub-29_task-highcomplexity (1), sub-29_task-lowcomplexity_acq-tf (1), sub-29_task-restingstate (1), sub-30_task-highcomplexity (3), sub-30_task-lowcomplexity_acq-tf (3).

**Repeated samples.** In 8 recordings, all 48 channels hold the same values for longer than one second, 102 times and about 495 seconds in total: sub-23, sub-25, sub-27, sub-29 and sub-30 (low complexity) and sub-25, sub-28 and sub-29 (high complexity). The cause is not known.
