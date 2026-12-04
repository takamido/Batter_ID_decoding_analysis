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

├─ results ─ track &nbsp;&nbsp;&nbsp; Folder containing the analysis results. The figures in the main text were created based on the images stored in the figure subfolder.

├─ SI ─ track &nbsp;&nbsp;&nbsp; Code for the analyses in the SI file.

├─ README.md &nbsp;&nbsp;&nbsp; This file

# Installation
This project is designed to run in the Google Colaboratory environment.

1. Download this repository and upload it to your Google Drive.

2. Edit the file paths at the beginning of each .ipynb file to match your environment.

3. Run each notebook. No additional configuration is required.

# Requirements
A Google account with access to Google Colab and Google Drive.
All required Python libraries are pre-installed in the standard Google Colab environment. 

# Citation
[1] coming soon
