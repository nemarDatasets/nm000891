# Open Access fNIRS Dataset for Classification of Unilateral Finger- and Foot-Tapping

This BIDS-NIRS derivative contains continuous oxygenated and deoxygenated haemoglobin changes for all 30 volunteers in the unilateral tapping experiment. Each participant has one SNIRF recording. Together the recordings span 18.7525 hours.

## Source

Sujin Bak, Jinwoo Park, Jaeyoung Shin and Jichai Jeong (2019). Figshare version 2, https://doi.org/10.6084/m9.figshare.9783755.v2. The [DataCite rights record](https://api.datacite.org/dois/10.6084/m9.figshare.9783755.v2) specifies Creative Commons Attribution 4.0 International (CC-BY-4.0). See LICENSE.

The [study paper](https://doi.org/10.3390/electronics8121486) describes the protocol and cites the first release in reference 59. This conversion uses version 2. It includes signals and markers from all 30 MATLAB files in the single Figshare archive. The ZIP, MATLAB originals, plotting layout and per-channel signal-to-noise estimates are omitted. The paper describes three sessions. The continuous files have no session boundary labels, so the conversion preserves each series intact.

## Channels and apparatus

Bak et al. describe a Shimadzu LIGHTNIRS system with 8 sources and 8 detectors around C3 and C4. The source tables give the same counts. Each file contains 20 measurement channels with two signals each, for 40 columns of data. Labels run from Ch01 to Ch20 with oxy and deoxy suffixes. The source rate and SNIRF rate are both 13⅓ Hz (13.33 Hz rounded). Values retain the source unit mM*cm (mM.cm in channels.tsv). Conversion interleaves HbO and HbR without filtering, resampling or scaling. The paper's subsequent filtering and epoching are analysis steps.

The MATLAB files lack physical pair assignments and measured coordinates. Each optodes.tsv lists the physical inventory with unavailable coordinates. The source and detector columns of channels.tsv are n/a. In SNIRF, matching sourceIndex and detectorIndex values from 1 to 20 identify logical channels only. Position arrays contain NaN. The montage derivative gives template anchors for context and cannot localize individual optodes.

The SNIRF probe wavelengths of 780, 805 and 830 nm are borrowed from [Shin et al. (2018)](https://doi.org/10.3389/fninf.2018.00005) for the same device model. Bak et al. describe a three-wavelength system without specifying the values. The released concentration signals contain no wavelength measurements, so wavelength_nominal is n/a.

## Events

The task-tapping label covers all three conditions. Each recording contains 75 trials with 25 per condition, giving 2,250 trials overall. Each marker starts a 10-second task interval. The trial_type labels follow the MATLAB marker classes.

| Class | trial_type | Movement |
|---|---|---|
| RIGHT | right_finger_tapping | Right-hand finger tapping at 2 Hz |
| LEFT | left_finger_tapping | Left-hand finger tapping at 2 Hz |
| FOOT | foot_tapping | Foot on the dominant-hand side at 1 Hz |

## Ethics and privacy

Bak et al., section 2.1, report the following.

> Written consent from the participants approved by the Korea University Institutional Review Board (KUIRB-2019-0254-01) were submitted prior to data recording.

The participant table contains only numeric BIDS labels with the sub- prefix. SNIRF measurement dates and times are unknown. The current tree contains 30 SNIRF files and no ZIP or subject map. Earlier commits contain 30 additional SNIRF objects from before the coordinate correction, the original archive and a table repeating the numeric labels.

## Quality checks

The light NeuralReport in derivatives/neuralreport/report.html covers all 30 recordings. It checks metadata, timelines and channels. The earlier magnitude check in code/qc/ flagged the units. The MATLAB field dat.yUnit specifies mM*cm, so the conversion retains the original scale. The conversion scripts require the separately downloaded source archive.
