[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001335-blue)](https://doi.org/10.82901/nemar.nm001335)

# EEG Dataset for 'Decoding of selective attention to continuous speech from the human auditory brainstem response' and 'Neural Speech Tracking in the Theta and in the Delta Frequency Band Differentially Encode Clarity and Comprehension of Speech in Noise'.

## Dataset overview

Unprocessed continuous 63-channel scalp EEG recordings (`DatasetType: "raw"`, `1000.0 Hz`, stimulus-onset aligned via `StimTrack` audio cross-correlation in `align_data.py` without filtering or artifact removal, converted from SI Volts HDF5 arrays in `eeg.zip` to `IEEE_FLOAT_32` BrainVision `.vhdr/.vmrk/.eeg`) from all `18` healthy adult participants (`432` runs) listening to English audiobooks across quiet, speech-in-babble-noise, and two-talker selective-attention conditions (`task-speechattention`) at Imperial College London:

- Upstream Zenodo release creators (`dataset_description.json` `Authors`): Octave Etard and Tobias Reichenbach, https://doi.org/10.5281/zenodo.7778289 (`CC-BY-4.0`; original release https://doi.org/10.5281/zenodo.7086209)
- Companion *NeuroImage* article authors (English speech-attention cohort): Octave Etard, Mikolaj Kegler, Chananel Braiman, Antonio E. Forte, & Tobias Reichenbach (2019), *NeuroImage* 200:1–11, https://doi.org/10.1016/j.neuroimage.2019.06.029

Total duration across all 432 BrainVision runs is `20.58 hours` (`20.578570 h`) measured directly from the headers.

## Task, `acq-<condition>`, and `run-01..04` key

Each participant completed `6` English listening conditions (`4` story parts `run-01..04` per condition = `24` runs/subject) under `task-speechattention`:

- `acq-clean`: Single narrator English audiobook in quiet (`clean/part_1..4`).
- `acq-lowbabble`: English audiobook in low babble noise, SNR `+0.4 dB` (`lb/part_1..4`; `1.0 s` leading/trailing babble).
- `acq-mediumbabble`: English audiobook in medium babble noise, SNR `-1.4 dB` (`mb/part_1..4`; `1.0 s` leading/trailing babble).
- `acq-highbabble`: English audiobook in high babble noise, SNR `-3.2 dB` (`hb/part_1..4`; `1.0 s` leading/trailing babble).
- `acq-focusmale`: Competing male and female English narrators, attending the male speaker (`fM/part_1..4`).
- `acq-focusfemale`: Competing male and female English narrators, attending the female speaker (`fW/part_1..4`).

Per-run `*_events.tsv` and root `events.json` mark `attended_story` (`0.0 s` in `clean`/`fM`/`fW`; `1.0 s` in `lb`/`mb`/`hb`) and `babble_background` (`0.0 s` in `lb`/`mb`/`hb`).

## Participant count and subset scope (`sourcedata/README`)

All 18 healthy English native-speaking participants in Etard et al. (2019, NeuroImage 10.1016/j.neuroimage.2019.06.029) and Zenodo 7778289 session_info.json english_session_participants (P00..P10 and P13..P19) are included one-to-one as sub-P00..sub-P10 and sub-P13..sub-P19 (24 runs each = 432 runs). The 15 dutch_session_participants groups (including P11.h5 and P12.h5) are omitted fail-closed because Etard & Reichenbach (2019, J. Neurosci.) and Zenodo 7086209 report N=12 Dutch participants without an upstream reconciliation table for the 3 additional Dutch sessions. Stimulus audio archive `audiobooks.zip` (`1.91 GB`) and `align_data.py` are also omitted.

## Acquisition and channel configuration

EEG was acquired un-filtered at `1000.0 Hz` (`50 Hz` UK mains, `SoftwareFilters: "n/a"`, `HardwareFilters: "n/a"`) using a 64-electrode 10-20 `Brain Products actiCAP` / `actiCHamp` system with physical reference at `PO4` and ground on the right earlobe (`63` active EEG channels after dropping the `StimTrack` `Sound` channel in `align_data.py`).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.7778289`).
- Ethics approval (from Etard et al., 2019, https://doi.org/10.1016/j.neuroimage.2019.06.029, Section 2.1 Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "All participants provided written informed consent. The experimental procedures were approved by the Imperial College Research Ethics Committee."
