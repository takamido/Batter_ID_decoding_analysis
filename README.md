# Overview
This repository provides the implementation for the paper titled 
“Who the batter was can be decoded from the pitcher's motion: a machine learning analysis." 

This study used machine learning to investigate (1) whether opposing batter IDs could be decoded from pitching motions and (2) whether information important for batter classification could be used to predict pitchers’ release parameters. In addition to these main analyses, the Supporting Information (SI) presents the same analyses using data detrended to remove trends associated with increasing pitch count.

The following sections describe the data and code included in this repository and provide instructions for their implementation. For details of the analysis results, please refer to the original paper [1].

# Repository Structure
Batter_ID_decoding_analysis

├─ Analysis1.ipynb &nbsp;&nbsp;&nbsp; Code for Analysis 1

├─ Analysis2.ipynb &nbsp;&nbsp;&nbsp; Code for Analysis 2

├─ dataset ─ mat &nbsp;&nbsp;&nbsp; Pitching motion data for each pitcher in .mat format. Each .mat file contains X, the time-series data of joint positions (Time points × Joints × Trials), and Y, the corresponding opposing batter IDs for each pitch.

├─ dataset ─ track &nbsp;&nbsp;&nbsp; TrackMan data for each pitch thrown by each pitcher. Columns 1–5 correspond to the release parameters analyzed in the paper: RelSpeed, VertRelAngle, HorzRelAngle, RelHeight, and RelSide, respectively.

├─ results ─ track &nbsp;&nbsp;&nbsp; Data for

├─ SI ─ track &nbsp;&nbsp;&nbsp; Data for

├─ README.md &nbsp;&nbsp;&nbsp; This file

# Installation
This project is designed to be run in xxx environment.

# Requirements
・numpy (1.26.4)

# Citation
[1] coming soon
