# Channel landmarks for unilateral tapping

Figure 1 of [Bak et al. (2019)](https://doi.org/10.3390/electronics8121486) places channels 1–10 around C3 and channels 11–20 around C4. The two rows of `paper_placements.tsv` associate C3 with channel 9 and C4 with channel 18. The coordinates are MNE standard_1005 template positions in fsaverage MRI space (millimetres). They are not measured optode positions.

The `file`, `line` and `quote` fields refer to line 67 of the README at commit `cfa24890e45b13b99b04dd5a28e820e8a17b22d3`. The placement table preserves excerpts from that description. The historical conversion manifest records the original outputs.

The same montage applies to all 30 recordings in `montage_recordings.tsv`. The T7p classification in `montages.tsv` means that the text identifies landmarks without assigning individual sources or detectors. The total duration uses the number of samples in each recording multiplied by the 75 ms sample interval.
