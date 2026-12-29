[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001113-blue)](https://doi.org/10.82901/nemar.nm001113)

# An EEG dataset for interictal epileptiform discharge with spatial distribution information

This BIDS derivative contains 84 continuous clinical scalp EEG recordings from 84 patients at Peking Union Medical College Hospital (PUMCH). The authors filtered the signals before release. EEG experts annotated interictal epileptiform discharges (IEDs) and periods of wakefulness and sleep.

## Source

Lin et al., [Figshare version 2](https://doi.org/10.6084/m9.figshare.28069568.v2), DOI 10.6084/m9.figshare.28069568.v2. This release incorporates 37 annotation changes (31 deletions and six updates). The authors describe the study in [Scientific Data 12, 229 (2025)](https://doi.org/10.1038/s41597-025-04572-1) and document the channel names and markers in their [code repository](https://github.com/vepiset/vepiset_dataset).

The conversion covers all 84 MAT recordings and their annotations, plus age and sex from `base_info.csv`. The event tables preserve the timing and class of 25,449 NPY epochs. These excerpts overlap the continuous data. The source ZIP, MAT, CSV and NPY files and the authors’ analysis code are omitted.

## Recordings and participants

Each participant contributed one excerpt selected by an epilepsy specialist from at least two hours of clinical monitoring. The label `task-interictal` denotes the clinical recording context. Activities could include resting with eyes open or closed, sleeping and daily activities. There are no separate sessions or runs.

The excerpts span 1,102 to 1,417 seconds and total 28.2417 hours (50,835,000 samples per channel across recordings). The paper rounds these durations to 20 minutes per recording and 28 hours overall.

`participants.tsv` lists a local participant label, age in years, sex and whether the recording contains an IED annotation. Of the 84 recordings, 52 have IED annotations and 32 do not. One age is unavailable. The recorded ages follow the source table, whose IED group median (22 years among 51 available ages) and other group maximum (73 years) differ from the paper (24 and 77 years, respectively). See `participants.json` for the column definitions.

## Signals and processing

The authors acquired the signals with a Nihon Kohden EEG-1200C at 500 Hz and 16-bit resolution. They report a 0.1–70 Hz filter and a 50 Hz notch filter for EEG. The acquisition reference is undocumented, so `EEGReference` is `n/a`. The deposited sampling frequency remains 500 Hz.

Each recording contains 29 channels in source order.

- 23 EEG channels comprise 19 standard 10–20 electrodes and PG1, PG2, A1 and A2. The paper names T1 and T2 where the files list PG1 and PG2. The files retain the original channel names. C3 and C4 are strongly anticorrelated across recordings.
- Two ECG channels and four deltoid EMG channels remain separate. The authors’ analysis code derives differences between pairs. Filter cutoffs for these six channels are undocumented.

The MAT arrays lack a unit field. The conversion interpreted values around 10⁻⁴ as volts based on their magnitude and the spike amplitudes reported in the paper. It scaled them to microvolts for BrainVision export. The binary samples are 32-bit floats with a header resolution of 0.1 µV per stored unit.

## Events

The event tables contain 4,035 MAT annotations across the cohort. The BrainVision marker files carry these same annotations.

- `!` marks a discharge (3,164 events). `!start` and `!end` mark boundaries of discharge runs (197 starts and 211 ends). These markers have zero duration.
- `Waking` (167) and `Sleeping` (296) describe the period up to the next state annotation. The last state in each recording has unknown duration (`n/a`).

The tables also contain 25,449 epoch rows from the source filenames and folders. Of these, 22,933 are Non-IED and 2,516 are IED epochs spanning five spatial classes (573 generalized, 458 frontal, 702 temporal, 366 centro-parietal and 417 occipital). Most epochs last four seconds and 65 are shorter. Epochs can overlap MAT annotations. Onsets and durations use seconds, and sample indices start at zero.

## Contents

Each participant directory contains a scans table with acquisition time set to `n/a`. Its `eeg/` directory contains a BrainVision triplet (`.vhdr`, `.eeg`, `.vmrk`), an EEG JSON sidecar, a channel table and an event table with its JSON dictionary. The quality summary and self-contained HTML report are in `derivatives/neuralreport/`.

## Ethics

The study authors report in the [Methods section](https://pmc.ncbi.nlm.nih.gov/articles/PMC11805897/):

> The study was conducted in accordance with the 1964 Helsinki Declaration and its later amendments or comparable ethical standards. Patients or patients’ parents (for patients under the age of 18) had provided written informed assent for the Collection and Application of Clinical Sample and Medical Data at the time of admission, including publish and public of clinical data without direct identifiable information, as certified and approved by the ethics committee of PUMCH upon their hospital admission (NO. I-22PJ169).

## Licence and citation

The source and this conversion are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE` for the terms. Please cite the Figshare release and the paper linked above.
