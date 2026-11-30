[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000996-blue)](https://doi.org/10.82901/nemar.nm000996)

# An fNIRS dataset on prefrontal cortical activation and behavioral performance during Stroop task before and after acute VR-integrated cycling in healthy young adults
Prefrontal functional near-infrared spectroscopy (fNIRS) recorded during a colour-word Stroop task before (`ses-pre`) and after
(`ses-post`) 20 minutes of VR-integrated cycling, conventional cycling, or quiet sitting, in 42 healthy university students
(14 per group). Released on the Open Science Framework by Jingjing Li (https://doi.org/10.17605/OSF.IO/DHQB3, CC-By Attribution 4.0 International) and described in
a Scientific Data article (https://doi.org/10.1038/s41597-026-08608-y). This is a BIDS copy of the fNIRS recordings of that release. The dataset name is the title of
the source project.
## What the source contains, and what is here
- The fNIRS recordings are in `source_fNIRS_data/raw_fNIRS/<group>/sub-NN/` of the source, one text export of the Shimadzu LABNIRS
  software per session. The source README and the paper call the raw format ".OMM"; the files in the release are the text exports
  (`NN.TXT`). Each holds oxy-, deoxy- and total-haemoglobin values for 22 channels at a 0.075 s step. The file headers state
  `Data Type Hb`, `Smoothed Type None` and `Baseline Method None`. They are continuous recordings of the whole Stroop session,
  but they are haemoglobin values computed by the device software, not light intensities. For that reason the dataset is typed as a
  BIDS derivative (`DatasetType: derivative`).
- 81 recordings of 42 participants are here. HbO and HbR are in the first SNIRF data block (`/nirs/data1`), total haemoglobin
  (HbT), for which MNE-Python has no channel type, is in the second (`/nirs/data2`); `channels.tsv` lists all 66 channels.
  Values and time stamps are unchanged.
- Participants: the source numbers participants 01 to 14 inside each group folder. Here they are `sub-controlNN`,
  `sub-traditionalNN` and `sub-vrNN`; `participants.tsv` gives the group and the sex and age from the source participant table.
- Events: the `Task` column of each export carries the trigger sent at each Stroop stimulus onset (code 1 or 2, 32 trials per
  session). `events.tsv` lists them; code 1 is the congruent and code 2 the incongruent condition (see `events.json` for how this
  was established from the E-Prime logs and stimulus pictures of the release).
- Source and detector of each channel come from the pair list in the export header; the same list is in all files.
## Notes on individual recordings
- Control Group sub-01: an extra copy of the post-session file lies outside the session folders; ignored.
- Control Group sub-02: an extra copy of the post-session file lies outside the session folders; ignored.
- Control Group sub-10: the source holds the same file in the pre and the post folder. Its trigger sequence equals the post-session behaviour log, so it is written once as ses-post; the pre-session recording is not in the release.
- Traditional Cycling Group sub-02: the post-session file is not in a session folder at the source; identified as the post session by its trigger sequence, which equals the post-session behaviour log, and by its later recording time.
- Traditional Cycling Group sub-08: the source holds the same file in the pre and the post folder. Its trigger sequence equals the post-session behaviour log, so it is written once as ses-post; the pre-session recording is not in the release.
- VR Cycling Group sub-01: the file in the post folder of the source has exactly the data rows of the post-session file of Traditional Cycling Group sub-12, with the same recording date and time in its header, and its trigger sequence does not equal the E-Prime log of VR Cycling Group sub-01. It is written once, as sub-traditional12 ses-post; the post-session recording of sub-vr01 is not in the release.
- Control Group sub-09 and VR Cycling Group sub-13 (both sessions): the trigger sequence of the fNIRS file does not equal the E-Prime log stored for the same participant and session. The session labels of the source folders are kept; users may wish to treat these recordings with care.
- Traditional Cycling Group sub-06 (pre): 31 of the 32 trial triggers are in the file.
- Control Group sub-03 (pre) and Traditional Cycling Group sub-07: no usable E-Prime log at the source to compare with; source folder labels kept.
## What the source states, and what it does not
- Device and probe (source README and paper): Shimadzu LABNIRS, wavelengths 780, 805 and 830 nm, 2 x 8 optode arrangement with
  8 emitters and 8 detectors, 22 channels, inter-optode distance 3.0 cm, cap placed according to the international 10-20 system
  with the lowest row approximately on the Fp1-Fp2 line, channels over the bilateral prefrontal cortex.
- Optode coordinates are not in the release (coordinates are n/a here, NaN in the SNIRF arrays). The source gives MNI coordinates
  and Brodmann areas per channel in `materials/channel_region_mapping.csv`; that table is not copied here.
- The unit of the haemoglobin values is not stated in the files; `channels.tsv` has `n/a`.
- Recording dates and the name/ID fields of the export headers are not copied.
## Not converted
E-Prime behaviour logs, heart-rate records, preprocessed and derived data, stimulus material and analysis code remain at the
source project. The first NEMAR copy of this dataset contained only an example file of the analysis toolbox in the source `code/`
folder; it is replaced by the study recordings.
## Ethics approval
> The study was approved by the Ethics Committee of Chengdu Sport University (Approval No. 53) and conducted in accordance with the Declaration of Helsinki. All participants provided written informed consent to participate in the study and to the public sharing of their anonymized data for research purposes.
(Quoted from the associated article, https://doi.org/10.1038/s41597-026-08608-y, section "Ethics statement".)
## License and citation
CC-BY-4.0. Please cite the source project (https://doi.org/10.17605/OSF.IO/DHQB3) and the associated article (https://doi.org/10.1038/s41597-026-08608-y).
