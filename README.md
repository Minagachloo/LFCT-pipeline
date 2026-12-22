# LFCT-Pipeline: A Pipeline for the Low-Frame-Rate Cell Tracking Benchmark Dataset

This repository accompanies the paper **LFCT: A Benchmark Dataset for Low-Frame-Rate Cell Tracking in Long-Term Live-Cell Microscopy**.

## Overview

LFCT (Low-Frame-Rate Cell Tracking) is a benchmark dataset for cell tracking under low-frame-rate imaging. The dataset covers four cell lines:

- MCF10A
- MDA-MB-231
- HEK293T
- U87

Each cell line is imaged at 20× magnification under healthy and unhealthy conditions, using two channels:

- Phase contrast
- Nuclear fluorescence

All sequences are annotated in TrackMate (Fiji) and provided at four GAP factors (1, 2, 4, and 8) to simulate progressively lower temporal resolutions.

This repository contains the pipeline that prepares the dataset from the raw TrackMate XML annotations and the microscopy frames.

## Dataset Access

- **Zenodo (v2, current):** https://doi.org/10.5281/zenodo.25428119 — the 20× sequences described in our paper.
- **Zenodo (v1):** https://doi.org/10.5281/zenodo.20186357 — the earlier version, which also includes 10× sequences.
- **Project website:** https://davislab.github.io/LFCT-dataset — browse each cell line and download individual sequences.

## Directory Structure

```
LFCT-pipeline/
├── Code/
│   ├── 01_xml_to_csv.py
│   ├── 02_sparsify.py
│   ├── 03_lineage.py
│   └── 04_video.py
├── Input/
│   ├── FLD_3.xml
│   ├── FLD_3_pc/
│   └── FLD_3_rfp/
├── Output/
├── run_all.sh
├── requirements.txt
└── README.md
```

- `Code/`: Python scripts for each step of the pipeline.
- `Input/`: Example data — TrackMate XML and microscopy frames for FLD_3 (MDA-MB-231, 20×). The XML covers all 385 frames of the sequence, but only the first 61 image frames are included here to keep the repository small. The full sequences are available on Zenodo.
- `Output/`: Generated CSV files and lineage tree PNGs. Videos are produced locally when the pipeline is run.
- `run_all.sh`: Runs all four scripts in order.
- `requirements.txt`: Python dependencies.

## Frame Numbering

Image files are numbered from 1, while TrackMate XML frames are numbered from 0. The image `pc_001.tif` corresponds to `FRAME=0`, `pc_002.tif` to `FRAME=1`, and so on. The phase-contrast (`pc_`) and fluorescence (`rfp_`) images follow the same numbering.

## Pipeline

### Annotation Extraction

The TrackMate XML annotations are converted into a CSV table. Each row represents one cell detection at one frame.

- Input: TrackMate XML file (`FLD_3.xml`)
- Output: CSV file with one row per spot
- Columns: spot ID, frame, track ID, parent spot ID, position (x, y), and all remaining spot attributes from TrackMate

Script: `01_xml_to_csv.py`

### Sparsification

The annotations are sparsified by retaining one out of every N frames to simulate low-frame-rate conditions. When a parent cell falls in a dropped frame, the child is reconnected to its nearest retained ancestor.

- Input: CSV from the previous step
- Output: One CSV file per GAP factor (GAP = 2, 4, 8)
- Each row includes the nearest retained ancestor, the ancestor's frame, and the displacement to it in pixels

Script: `02_sparsify.py`

### Lineage Tree Visualization

The lineage relationships are drawn as tree diagrams for each GAP factor. The horizontal axis shows frames, and each tree represents one cell lineage. Division events and daughter cells are highlighted with different colors.

- Input: CSV files from the previous steps
- Output: One PNG file per GAP factor (GAP = 1, 2, 4, 8)
- Color coding: blue for normal cells, brown for division parents, gold for daughter cells

Script: `03_lineage.py`

### Channel-Merged Video

The phase contrast and nuclear fluorescence frames are merged into a single video for each GAP factor so cell morphology and nuclear signal can be viewed together.

- Input: Phase contrast and nuclear fluorescence TIFF frames
- Output: One MP4 video per GAP factor (GAP = 1, 2, 4, 8)
- Frame rate: 5 fps

Script: `04_video.py`

## Citation

If you use this code or the LFCT dataset in your research, please cite:

```
@article{gachloo2026lfct,
  title   = {{LFCT}: A Benchmark Dataset for Low-Frame-Rate Cell Tracking in Long-Term Live-Cell Microscopy},
  author  = {Gachloo, Mina and Biswas, Tirthankar and Lu, Xiaoming and Greene, Caroline M. and Hargett, Chandler K. and Simancik, Katelyn R. and Birtwistle, Marc R. and Iuricich, Federico},
  journal = {bioRxiv},
  year    = {2026},
  doi     = {10.64898/2026.05.30.728955}
}
```

If you build on our work on low-frame-rate cell tracking, please also cite:

```
@inproceedings{gachloo2025lowframerate,
  title     = {Low-Frame-Rate Cell Tracking: Unmet Needs and Future Directions},
  author    = {Gachloo, Mina and Nangineedi, Akhila and Partovi, Mahsa and Alam, Fardifa Fathmiul and Chu, Tzu-Yu and Schvaneveldt, James and Lu, Xiaoming and Biswas, Tirthankar and Birtwistle, Marc R. and Iuricich, Federico},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
  pages     = {4729--4738},
  year      = {2025}
}
```
