[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001211-blue)](https://doi.org/10.82901/nemar.nm001211)

Adult EEG subset only; no infant recordings.

# Distributional learning in adults and infants

## What this dataset is

BIDS derivative EEG dataset: Distributional learning in adults and infants. This deposit contains 39 participant(s); 39 EEG recording(s); task(s): voweldiscrimination. Source record: https://figshare.com/articles/dataset/Distributional_learning_in_adults_and_infants/1157804/5.
The pinned source provides adult EEG during a discrimination test after distributional vowel training. The mismatch response (MMR) was measured in an oddball paradigm. The source states that Biosemi ActiveTwo recordings were downsampled from 8 kHz to 512 Hz with Biosemi Decimator 86 before deposit; this is therefore a derivative dataset. Infant recordings belong to a separate source deposit and are not included here.

This BIDS dataset contains 39 recordings (39 BDF) from 39 subject labels, 11.0 h of data in total (measured from the file headers).


## Citation and contact

Karin Wanrooij, Paul Boersma, Titia van Zuijen. "Distributional learning in adults and infants". https://figshare.com/articles/dataset/Distributional_learning_in_adults_and_infants/1157804/5. This deposit packages that release into BIDS format.

## Source
Upstream record: Distributional learning in adults and infants, https://doi.org/10.6084/m9.figshare.1157804.v5 (version 5, CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1371/journal.pone.0109806
Participant count: the pinned source description states that the 39 EEG files are adult recordings, one per participant. The conversion contains 39 subject labels and 39 recordings.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject (and, where present, session and run) labels come from the upstream file and folder names; the task label is explained below.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The task label `voweldiscrimination` describes the source protocol: a discrimination test after distributional vowel training, with an oddball mismatch-response measurement. It does not assert a P300 task or component.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 1 .csv file(s); 1 .pdf file(s); 1 .txt file(s); 1 .xlsx file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `derivative`) with BIDS sidecars with upstream-downsampled recordings packaged into BIDS. Sidecar sampling frequency: 512.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The Ethical Committee of the Faculty of Social and Behavioral Sciences at the University of Amsterdam approved the study protocol.

## At a glance

- 39 participant(s); 39 EEG recording(s); task(s): voweldiscrimination; device (sidecar): Biosemi; sampling 512.0 Hz (upstream-downsampled recordings packaged into BIDS; details in Conversion above).

## Licence basis

The Figshare API record states no licence; the licence of this deposit (CC-BY-4.0) is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.1157804.v5.
