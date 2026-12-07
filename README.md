# Decoding Cognitive States from fMRI Using Classical Machine Learning and Temporal Dynamics Analysis

This repository contains the data and code associated with the study:

**Decoding Cognitive States from fMRI Using Classical Machine Learning and Temporal Dynamics Analysis: An Interpretable Approach Using the Human Connectome Project.**

Preprint: [bioRxiv](https://doi.org/10.64898/2026.05.29.728756)

The repository provides regional fMRI time series, their temporally averaged representations, brain region rankings based on classifier weights, and Jupyter notebooks implementing the analyses described in the manuscript.

## 1. Repository Structure

| Directory | Description |
|---|---|
| `obtained_data/` | Data obtained in the course of the study, including regional fMRI time series, averaged representations, and brain region rankings. |
| `code/` | Jupyter notebooks implementing data preparation, classification, brain region importance analysis, and subsequent experiments. |

## 2. Obtained Data

The `obtained_data/` directory contains data used to investigate the contribution of individual brain regions and their temporal activity to the classification of task-induced brain states.

### 2.1. Directory Structure

| Directory | Description |
|---|---|
| `data_Significant_regions` | Time series of brain regions identified as important for the classification of individual brain states. |
| `data_Significant_regions_averaged` | Temporally averaged values of the time series corresponding to the selected important brain regions. |
| `data_Regions_with_low_weights` | Time series of brain regions with the lowest absolute classifier weights, selected for comparative analysis. |
| `regions_data` | Brain region rankings, classifier weights, and lists of selected low-weight regions. |

### 2.2. Significant Brain Regions

The `obtained_data/data_Significant_regions/` directory contains fMRI time series corresponding to the brain regions identified as most important for the classification of each brain state.

The data are organized into seven subdirectories corresponding to the seven HCP task-fMRI paradigms:

- `EMOTION` — emotion processing;
- `GAMBLING` — gambling task;
- `LANGUAGE` — language processing;
- `MOTOR` — motor task;
- `RELATIONAL` — relational processing;
- `SOCIAL` — social cognition;
- `WM` — working memory.

Each subdirectory contains CSV files corresponding to individual subjects and task-induced brain states.

For each data sample, only the time series associated with the brain regions selected as important for the classification of the corresponding brain state are retained.

#### File Naming Convention

Each CSV file follows the naming convention:

`SubjectID_EncodingDirection_BrainState.csv`

For example:

`100206_RL_fear.csv`

where:

- `100206` — the HCP subject identifier;
- `RL` — right-to-left phase-encoding direction;
- `fear` — the brain state (class label) associated with the corresponding task condition.

Another example is `100206_RL_neut.csv`, which corresponds to the neutral condition of the emotion task for the same subject.

The data provided here were obtained from acquisitions with the right-to-left (`RL`) phase-encoding direction.

### 2.3. Temporally Averaged Significant Brain Regions

The `obtained_data/data_Significant_regions_averaged/` directory contains temporally averaged representations of the data stored in `data_Significant_regions`.

The directory structure follows the same organization into seven HCP task-fMRI paradigms.

For each data sample, the time series of each selected brain region is averaged over its temporal dimension. Consequently, each regional time series is represented by a single mean value.

This representation allows the contribution of mean regional activity to be investigated separately from the temporal dynamics of the original fMRI signals.

### 2.4. Brain Regions with Low Classifier Weights

The `obtained_data/data_Regions_with_low_weights/` directory contains fMRI time series associated with brain regions assigned the lowest absolute weights by the classifier.

The analysis was conducted for six brain states characterized by high classification accuracy and associated with three HCP task-fMRI paradigms:

| Task paradigm | Brain states |
|---|---|
| `LANGUAGE` | `math`, `story` |
| `MOTOR` | `l`, `r` |
| `SOCIAL` | `mental`, `rnd` |

For each of these brain states, the number of selected low-weight regions is equal to the number of regions previously identified as important for the classification of the corresponding brain state.

Thus, for each brain state, two equally sized sets of brain regions were constructed:

- brain regions with the highest absolute classifier weights;
- brain regions with the lowest absolute classifier weights.

The corresponding regional time series were extracted to enable a comparative analysis of their temporal properties.

### 2.5. Brain Region Rankings and Classifier Weights

The `obtained_data/regions_data/` directory contains information about brain region importance for the classification of individual brain states.

It consists of two subdirectories.

#### Regions Ranked by Importance

The `Regions_ranked_by_importance/` subdirectory contains CSV files providing rankings of brain regions based on classifier weights for individual brain states.

Each file corresponds to a particular brain state, for example:

- `RL_0bk.csv`
- `RL_2bk.csv`
- `RL_fear.csv`
- `RL_loss.csv`

Each CSV file contains the following columns:

| Column | Description |
|---|---|
| `ID` | Numerical identifier of the brain region. |
| `weight` | Signed classifier weight associated with the corresponding brain region for the given brain state. |

Brain region importance is determined by the absolute magnitude of the corresponding classifier weight. The original signed weight values are preserved in the CSV files.

The rankings provide the basis for selecting brain regions with the highest and lowest absolute classifier weights.

#### Regions with Low Weights

The `Regions_with_low_weights/` subdirectory contains lists of brain regions with the lowest absolute classifier weights for the six selected brain states:

- `RL_l.csv`
- `RL_r.csv`
- `RL_math.csv`
- `RL_story.csv`
- `RL_mental.csv`
- `RL_rnd.csv`

For each brain state, the number of selected low-weight regions matches the number of selected important regions.

These lists define the sets of brain regions whose time series are stored in the `data_Regions_with_low_weights` directory.

## 3. Code Notebooks

The `code/` directory contains Jupyter notebooks implementing the analysis steps described in the associated manuscript.

### 3.1. Notebook Organization and Execution Order

The notebooks are numbered according to the analysis workflow. The zero-level notebooks (`0.x`) correspond to the data preparation stage, while the subsequent notebooks (`2.x`, `3.x`, etc.) follow the structure of the manuscript.

### 3.2. Data Preparation

| Notebook | Description |
|---|---|
| `0.0 Extract archive.ipynb` | Extract the original dataset. |
| `0.1 Create data.ipynb` | Convert data from pickle to CSV format. |
| `0.2 Create RL data.ipynb` | Select data acquired with right-to-left (RL) phase encoding. |
| `0.3 Create Averaged data.ipynb` | Compute averaged data representations. |

These notebooks should be executed first to prepare the data for subsequent analyses.

### 3.3. Main Analysis

The numbering of the main notebooks corresponds to the sections of the manuscript.

Examples include:

| Notebook | Analysis |
|---|---|
| `2.4 Classification linear models.ipynb` | Brain state classification using linear machine learning models. |
| `2.4 Regional importance ranking.ipynb` | Brain region ranking based on classifier weights. |
| `2.5 Significant Brain Regions Identification.ipynb` | Identification of brain regions important for brain state classification. |

The remaining notebooks follow the same numbering convention and implement the subsequent stages of the analysis.

The numbering reflects the structure of the manuscript and is intended to facilitate navigation through the code and reproduction of the computational workflow.

## 4. Purpose and Reproducibility

The provided data and code support the reproducibility of the analyses presented in the associated manuscript, including:

- classification of task-induced brain states using classical machine learning methods;
- identification of brain regions important for brain state classification;
- investigation of brain-state-specific regional activity;
- analysis of the temporal dynamics of selected brain regions;
- comparison of temporal signals with their averaged representations;
- comparative analysis of brain regions with high and low absolute classifier weights.

The provided data can also be used independently of the original classification workflow for further investigations of regional fMRI activity and temporal dynamics.
