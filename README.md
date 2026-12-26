[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001800-blue)](https://doi.org/10.82901/nemar.nm001800)

# DeGennaro_OlderAdults (Scarpelli et al., 2023)

## Overview

BIDS-EEG conversion of the **Dream EEG and Mentation (DREAM) database Set ID 12 (`DeGennaro_OlderAdults`)** deposited on Figshare (`doi:10.6084/m9.figshare.14500563.v1`, Version 1, `CC-BY-4.0`) by Luigi De Gennaro and Serena Scarpelli.

- **Participants:** 40 healthy older adults (`sub-01`..`sub-40`)
- **Recordings:** 40 continuous overnight/late-night polysomnography EEG recordings in BrainVision format (`.vhdr`, `.vmrk`, `.eeg`), totaling **175.2627 hours** (`task-task`)
- **Channels:** 24 channels per recording (`*_channels.tsv`): 21 scalp/mastoid EEG channels (`Fp1-A1+A2`, `Fp2-A1+A2`, `F3-A1+A2`, `F4-A1+A2`, `Fz-A1+A2`, `F7-A1+A2`, `F8-A1+A2`, `C3-A1+A2`, `C4-A1+A2`, `Cz-A1+A2`, `P3-A1+A2`, `P4-A1+A2`, `Pz-A1+A2`, `T3-A1+A2`, `T4-A1+A2`, `T5-A1+A2`, `T6-A1+A2`, `O1-A1+A2`, `O2-A1+A2`, `A1-A1+A2`, `A2-A1+A2`) plus 3 polygraphic auxiliary channels (`EMG1+`, `EOG1+`, `ECG1+`, stored with `type=EEG` in `*_channels.tsv` and counted in `EEGChannelCount=24` in `*_eeg.json`)
- **Sampling rate:** 256 Hz (`*_eeg.json`)
- **Paradigm:** Undisturbed night sleep PSG with provoked morning awakening and free dream-recall report (50% REM, 50% N2; 45% dream experience, 55% no experience).

## Privacy and De-identification

Acquisition timestamps in all 40 `sub-*_scans.tsv` files have been replaced with `n/a`.

## Ethics

Source ethics approval and informed consent (verbatim from Figshare `10.6084/m9.figshare.14500563.v1`):

> All the participants signed informed consent before the experimental session. The study protocol (#1128/2016) was approved on 1 December 2016 by the Institutional Ethics Committee of the Department of Psychology of the "Sapienza" University of Rome according to the Declaration of Helsinki.

## Source and License

- **Source DOI:** `10.6084/m9.figshare.14500563.v1` (Version 1, https://figshare.com/articles/dataset/14500563)
- **Originating Publications:** Scarpelli et al., *Brain Sciences* 10(6):343 (2020, `doi:10.3390/brainsci10060343`); Scarpelli et al., *Frontiers in Neurology* 10:985 (2019, `doi:10.3389/fneur.2019.00985`); DREAM database paper (*Nature Communications* 2025, `doi:10.1038/s41467-025-61945-1`).
- **License:** `CC-BY-4.0` (see `LICENSE`)

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, counts, de-identification note, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (40 participants).
- `sub-01/` .. `sub-40/`: 40 continuous 24-channel 256 Hz BrainVision EEG recordings (`eeg/`) and anonymized `*_scans.tsv`.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.

## Recording System and Label Availability

- Recording system: `Manufacturer` is set to `Micromed` across all 40 EEG sidecar JSON files.
- Participant labels: `participants.tsv` has six columns; `sex` is filled for all 40 participants (22 M, 18 F), and `age`, `hand`, `weight` and `height` are `n/a`. Per-participant sleep-stage and dream-report labels summarized from the source publication are not stored in `participants.tsv`.
