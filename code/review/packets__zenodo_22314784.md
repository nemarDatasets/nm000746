# Review packet: zenodo_22314784

- cid: zenodo:22314784 | family: snirf | census format: snirf | device: Artinis | licence: CC-BY-4.0 | census hours 28.64 | census participants 30
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/zenodo_22314784/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/911207ec88/scripts/fnirs_bids (commit 911207ec88)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/911207ec88/scripts/fnirs_bids/configs/zenodo_22314784.json

## Gate report
```json
{
 "id": "zenodo_22314784",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2135,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1864,
   "warning:JSON_KEY_RECOMMENDED": 271
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 90,
  "ok": 90,
  "data_exact": 90,
  "n_times_ok": 90,
  "time_equal": 90,
  "mne_ok": 90
 },
 "events": {
  "expected": 139,
  "tsv": 139,
  "src_stim_rows": 139,
  "duplicate_rows": 2,
  "placeholder_rows": 0,
  "from_source_events_tsv": 64
 },
 "warnings": [],
 "privacy": {
  "n_files": 402,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 402,
 "bytes": 1859498632,
 "subjects": 30,
 "hours": 28.641,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 90, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 90; ok 90; fail 0; subjects 30 (census measured 30); hours 28.641; subject rules {'bids': 90}
- errors: 0
- first and last recordings (of 90):
  - {"bids": "sub-01/nirs/sub-01_task-highcomplexity_nirs.snirf", "n_times_src": 52059, "n_times_out": 52059, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "source_events_tsv", "fs": 75.0002, "duration_s": 694.118, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 0, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-10/nirs/sub-10_task-highcomplexity_nirs.snirf", "n_times_src": 35460, "n_times_out": 35460, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "source_events_tsv", "fs": 25.0, "duration_s": 1418.4, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-11/nirs/sub-11_task-highcomplexity_nirs.snirf", "n_times_src": 50689, "n_times_out": 50689, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 5, "events_tsv": 5, "events_from": "source_events_tsv", "fs": 25.0, "duration_s": 2027.56, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-08/nirs/sub-08_task-restingstate_nirs.snirf", "n_times_src": 10603, "n_times_out": 10603, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 424.12, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-09/nirs/sub-09_task-restingstate_nirs.snirf", "n_times_src": 10581, "n_times_out": 10581, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 423.24, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
- aggregates over recordings: {'data_exact': 90, 'time_equal': 90, 'mne_ok': 90, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 90, 'events_from_source_events_tsv': 64, 'events_from_snirf_stim': 26}

## Tree (top level + first subject; tree total 402 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20

## dataset_description.json
```
{
  "Name": "Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Macias-Velasquez, Sharon",
    "Guevara, Edgar",
    "Medellín-Castillo, Hugo I.",
    "Torres-Galván, Juan Carlos",
    "Amaral-Navarro, Andrea Celeste",
    "Portillo, Erick"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5281/zenodo.22314785",
    "https://zenodo.org/doi/10.5281/zenodo.22314784"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "911207ec88",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5281/zenodo.22314785",
      "URL": "https://zenodo.org/doi/10.5281/zenodo.22314784"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id	original_id	age	sex	handedness
sub-01	sub01	24	M	R
sub-02	sub02	27	M	R
sub-03	sub03	23	M	R
sub-04	sub04	25	M	R
sub-05	sub05	23	M	R
sub-06	sub06	20	M	R
sub-07	sub07	20	F	R
sub-08	sub08	23	M	R
sub-09	sub09	22	M	R
sub-10	sub10	22	M	R
sub-11	sub11	22	M	R
sub-12	sub12	22	F	R
sub-13	sub13	19	M	R
sub-14	sub14	20	F	R
sub-15	sub15	21	F	R
sub-16	sub16	21	F	R
sub-17	sub17	21	M	R
sub-18	sub18	21	M	R
sub-19	sub19	23	M	R
sub-20	sub20	21	M	R
sub-21	sub21	22	M	R
sub-22	sub22	22	M	R
sub-23	sub23	22	F	R
sub-24	sub24	21	F	R
sub-25	sub25	23	F	R
sub-26	sub26	20	M	L
sub-27	sub27	23	M	R
sub-28	sub28	25	M	R
sub-29	sub29	21	M	R
sub-30	sub30	19	F	R

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "original_id": {
    "Description": "original_id as given in the source per-subject table or folder layout"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "handedness": {
    "Description": "Handedness as given in the source"
  }
}

```
## README
```
# Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Prefrontal fNIRS dataset: functional connectivity during haptic-enabled virtual assembly training at three levels of task complexity OVERVIEWRaw and Homer3-processed functional near-infrared spectroscopy (fNIRS) recordings from 30 novice participants who performed industrial assembly tasks of [...]

## Source

- Repository: zenodo (zenodo:22314784)
- Dataset DOI: https://doi.org/10.5281/zenodo.22314785
- URL: https://zenodo.org/doi/10.5281/zenodo.22314784
- Creators (repository metadata): Macias-Velasquez, Sharon; Guevara, Edgar; Medellín-Castillo, Hugo I.; Torres-Galván, Juan Carlos; Amaral-Navarro, Andrea Celeste; Portillo, Erick
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

## Contents of this copy

- Recordings converted: 90 of 90 selected (snirf files in the release); subjects: 30; total duration: 28.641 h.
- fNIRS recording files found by the census, by format: {'snirf': 90}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 284, 'yaml': 6, 'csv': 1}. They stay available from the source repository.
- Homer3-processed derivatives (derivatives/homer: per-subject and group .mat files), the depositors' BIDS-tool staging logs (_staging) and the per-task README files are not included. The session videos mentioned in the release README are not part of the release.
- Tasks (BIDS task labels): highcomplexity, lowcomplexity, restingstate.
- Device (census): Artinis.
- Wavelengths (census, nm): 757; 843.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 4320}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 30 converted subjects. Columns original_id, age, sex, handedness come from the source participants.tsv or the recording file headers (30 subjects).
- Census value, sex split: 9 F / 21 M (source: metadata/paper text).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 90 of 90 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 139 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 64 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Events are copied from the depositors' events.tsv files; several write the marker name as a Python byte string ([b'Z'] is the marker Z of the SNIRF stim group). The meaning of the markers Z, C and R is not stated in the release. In sub-02 task-highcomplexity the source lists each marker twice (two identical stim groups).
- Condition labels found by the census: Z; [b'Z']; [b'C']; [b'R']; C; R.

## Known gaps

- no associated paper identified.
- The census paper search proposed doi:10.31219/osf.io/6y2ze by title similarity only; it is not related to this dataset. No associated paper is identified..
- 7 recordings (sub-01 high and low, sub-02 high and low, sub-16 high, sub-17 high, sub-30 low) are sampled at 75.0002 Hz; the release README states 25 Hz, which holds for the other 83..


```
## sample sub-01/nirs/sub-01_task-highcomplexity_nirs.json
```
{
  "TaskName": "highcomplexity",
  "SamplingFrequency": 75.0002,
  "NIRSChannelCount": 48,
  "NIRSSourceOptodeCount": 10,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 694.118,
  "RecordingType": "continuous"
}

```
## sample sub-01/nirs/sub-01_task-highcomplexity_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 757	NIRSCWAMPLITUDE	S1	D1	757.0	n/a	good
S4_D1 757	NIRSCWAMPLITUDE	S4	D1	757.0	n/a	good
S3_D1 757	NIRSCWAMPLITUDE	S3	D1	757.0	n/a	good
S1_D2 757	NIRSCWAMPLITUDE	S1	D2	757.0	n/a	good
S2_D2 757	NIRSCWAMPLITUDE	S2	D2	757.0	n/a	good
S4_D2 757	NIRSCWAMPLITUDE	S4	D2	757.0	n/a	good
S5_D2 757	NIRSCWAMPLITUDE	S5	D2	757.0	n/a	good
S4_D3 757	NIRSCWAMPLITUDE	S4	D3	757.0	n/a	good
S5_D3 757	NIRSCWAMPLITUDE	S5	D3	757.0	n/a	good
S2_D4 757	NIRSCWAMPLITUDE	S2	D4	757.0	n/a	good
S5_D4 757	NIRSCWAMPLITUDE	S5	D4	757.0	n/a	good
S6_D4 757	NIRSCWAMPLITUDE	S6	D4	757.0	n/a	good
S7_D4 757	NIRSCWAMPLITUDE	S7	D4	757.0	n/a	good
S5_D5 757	NIRSCWAMPLITUDE	S5	D5	757.0	n/a	good
S6_D5 757	NIRSCWAMPLITUDE	S6	D5	757.0	n/a	good
S6_D6 757	NIRSCWAMPLITUDE	S6	D6	757.0	n/a	good
S7_D6 757	NIRSCWAMPLITUDE	S7	D6	757.0	n/a	good
S8_D6 757	NIRSCWAMPLITUDE	S8	D6	757.0	n/a	good
S9_D6 757	NIRSCWAMPLITUDE	S9	D6	757.0	n/a	good
S6_D7 757	NIRSCWAMPLITUDE	S6	D7	757.0	n/a	good
S8_D7 757	NIRSCWAMPLITUDE	S8	D7	757.0	n/a	good
S8_D8 757	NIRSCWAMPLITUDE	S8	D8	757.0	n/a	good
S9_D8 757	NIRSCWAMPLITUDE	S9	D8	757.0	n/a	good
S10_D8 757	NIRSCWAMPLITUDE	S10	D8	757.0	n/a	good
S1_D1 843	NIRSCWAMPLITUDE	S1	D1	843.0	n/a	good
S4_D1 843	NIRSCWAMPLITUDE	S4	D1	843.0	n/a	good
S3_D1 843	NIRSCWAMPLITUDE	S3	D1	843.0	n/a	good
S1_D2 843	NIRSCWAMPLITUDE	S1	D2	843.0	n/a	good
S2_D2 843	NIRSCWAMPLITUDE	S2	D2	843.0	n/a	good
S4_D2 843	NIRSCWAMPLITUDE	S4	D2	843.0	n/a	good
S5_D2 843	NIRSCWAMPLITUDE	S5	D
```
## sample sub-01/nirs/sub-01_task-highcomplexity_events.tsv
```
onset	duration	trial_type
89.853109	5.0	[b'Z']

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	-6.0	0.0	n/a	n/a	n/a	n/a
S2	source	-3.0	0.0	n/a	n/a	n/a	n/a
S3	source	-8.49999	2.59809	n/a	n/a	n/a	n/a
S4	source	-6.0	5.19618	n/a	n/a	n/a	n/a
S5	source	-3.0	5.19618	n/a	n/a	n/a	n/a
S6	source	0.0	5.19618	n/a	n/a	n/a	n/a
S7	source	0.0	0.0	n/a	n/a	n/a	n/a
S8	source	3.0	5.19618	n/a	n/a	n/a	n/a
S9	source	3.0	0.0	n/a	n/a	n/a	n/a
S10	source	5.49999	2.59809	n/a	n/a	n/a	n/a
D1	detector	-7.5	2.59809	n/a	n/a	n/a	n/a
D2	detector	-4.5	2.59809	n/a	n/a	n/a	n/a
D3	detector	-4.5	7.79427	n/a	n/a	n/a	n/a
D4	detector	-1.5	2.59809	n/a	n/a	n/a	n/a
D5	detector	-1.5	7.79427	n/a	n/a	n/a	n/a
D6	detector	1.5	2.59809	n/a	n/a	n/a	n/a
D7	detector	1.5	7.79427	n/a	n/a	n/a	n/a
D8	detector	4.5	2.59809	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
