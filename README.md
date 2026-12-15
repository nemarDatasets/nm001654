[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001654-blue)](https://doi.org/10.82901/nemar.nm001654)

Derivative EEG from 24 young and elderly adults performing auditory-cued sensorimotor integration; all 96 deposited epoch files are converted to BrainVision.

# EEG dataset for evaluation of a single-session SIT effect in healthy aging

Source: EEG dataset for evaluation of a single-session SIT effect in healthy aging. https://doi.org/10.6084/m9.figshare.14695578.v1. CC-BY-4.0.
Companion paper: https://doi.org/10.3390/s23146420; its data availability statement cites this exact release.

Scope: 11 elderly and 13 young participants, four interval files each, 10 retained epochs per file (960 epochs). All 96 FIFF signal files are included as converted BrainVision recordings. The sole remaining upstream file, fig1.png, is omitted because it is a figure. Continuous unsegmented EEG and EMG are not deposited in this source and are not included. No source archives, images or participant crosswalks are distributed.

The task label sensorimotorintegration denotes the source task: auditory-duration discrimination followed by hand clenching. acq-intervalT1, intervalT2, intervalT3 and intervalT4 denote the four successive source training intervals. Elderly and young participant namespaces remain separate. Gaps in the source numbering are retained and do not imply missing deposited participants.

Upstream processing: 50 Hz notch, fifth-order 1-100 Hz Butterworth filtering, ICA removal of ocular/cardiac artifacts, epoching, and manual artifact rejection. Acquisition and deposited sampling rates are both 250 Hz. All recordings have 31 EEG channels. FIFF headers declare volts; BrainVision stores the same values in microvolts using float32 encoding. The paper describes acquisition values in microvolts. No additional filtering, re-referencing or interpolation was performed.

Epochs include -3 through +3 seconds inclusive: 1501 samples at 250 Hz, or 6.004 seconds of stored samples each. Epochs are concatenated only for storage and must not be treated as uninterrupted time series. RecordingType is epoched; events mark every epoch boundary and original time-zero stimulus. Original inter-epoch clock gaps are not reconstructed. Generic upstream event code 1 does not identify short versus long stimuli, so no condition labels are invented. Stored header-measured duration is 1.601066667 hours, excluding unretained intervals.

Ethics approval (verbatim from the companion paper): An experimental study was approved by the local ethics committee of the Immanuel Kant Baltic Federal University and performed in accordance with the Declaration of Helsinki.

Conversion omits source dates, personal metadata, free-text annotations and unnecessary extras. The BrainVision headers and markers contain no acquisition date. Participants metadata contain only participant labels. No private mapping is included.
