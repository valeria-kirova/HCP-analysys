# Code Notebooks for Brain State Classification Project

In the **0`code/code`** folder, you will find Jupyter notebooks that implement the analysis steps described in the paper:  
**"Classifying Task-Induced Brain States with Classical Machine Learning Methods: Insights from the Human Connectome Project"**.  

## Structure and Execution Order

All notebooks are numbered according to their execution order.  
- **Zero-level files (0.x)** — data preparation stage:  
  - **0.0 Extract archive.ipynb** — extract the original dataset;  
  - **0.1 Create data.ipynb** — convert data from pickle to CSV;  
  - **0.2 Create RL data.ipynb** — select only data with RL (Right-to-Left) phase encoding;  
  - **0.3 Create Averaged data.ipynb** — compute average values across regions.  

- **Main files (2.x, 3.x, etc.)** correspond to sections of the paper:  
  For example:  
  - **2.4 Classification linear models.ipynb** → section *2.4 Classification Model*;  
  - **2.4 Regional importance ranking.ipynb** → section *2.4 Regional Importance Ranking*;  
  - **2.5 Significant Brain Regions Identification.ipynb** → section *2.5 Significant Brain Regions Identification*;  
  - and so on.  

Thus, the numbering of the files reflects the structure of the paper and allows the notebooks to be run in the correct order to reproduce all computations.  
