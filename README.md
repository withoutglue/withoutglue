## Hi, I'm Simo 👋

Data scientist finishing an MSc in Data Science at the University of Helsinki (December 2026).
I build data pipelines and statistical / machine learning models, and it interests me about knowing
*why* a model works, not just that it scores well. My route to Data Science went from classical piano
through molecular biology and statistics.

### Featured project

**[Cyclist Maneuver Anticipation with V-JEPA 2](https://github.com/withoutglue/cycling-anticipation)** (MSc thesis)
Can a frozen video foundation model predict what a cyclist will do at an intersection?
- Pipeline from 17.5 h of self-recorded helmet-camera video and GPS to 6,285 clips, labelled
  automatically with OpenStreetMap
- Four probe architectures on frozen V-JEPA 2 features, trained on CSC's GPU cluster (PyTorch, SLURM)
- 51–56 % macro accuracy (chance 25 %), plus a seen vs. unseen intersection analysis showing
  how much of it comes from location familiarity

**[An end-to-end MLOps pipeline that maps floods from Sentinel-1 radar images, built on Databricks Free Edition.](https://github.com/withoutglue/sar-flood-mlops)** 
Radar sees through clouds and works at night, so it is the main tool for mapping floods while they happen. This project trains a small model that finds water in each pixel. Around it is a pipeline that keeps the model trustworthy in production:

- Versioned data: append-only Dataset versions, with a manifest logged in every MLflow run.
- Statistical promotion: a Challenger becomes Champion only if a paired bootstrap shows it beats both the current Champion and an Otsu baseline. Rollback is tested.
- Daily batch inference: new images are cut into tiles and predicted. Permanent water (JRC) is subtracted, and the job writes flood polygons with full lineage.
- Monitoring: input drift (PSI on pooled backscatter histograms), prediction drift, and performance on simulated label batches. A dashboard and SQL alerts sit on top.
- Retraining: monitoring writes retrain requests, and a retraining job fine-tunes the model, gates it and closes the requests.
- Raw satellite processing: raw Sentinel-1 downloads are turned into model-ready images, matched to the training data within 1 dB median difference. It runs on an HPC cluster (Slurm) or a laptop.

Results. The U-Net beats the baseline clearly on the official test split (IoU 0.66 vs 0.38). On a flood that no model saw during training, it is not shown to be better. So the gate kept the simple baseline in production. That was the gate doing its job: a
pipeline that refuses to promote a model without evidence.

Stack: Python · PyTorch · MLflow · Unity Catalog · Databricks Asset Bundles · Spatial SQL · sarsen · rasterio · GitHub Actions · Slurm


### Experience

**City of Helsinki** (2025–2026): Technical Intern ×2, Project Researcher
- Automated update pipelines for the city's PC-Axis/PxWeb statistical database (Python, command line),
  replacing monthly manual work
- Automated data quality tests for published time series (outliers, trends, year-over-year changes,
  missing values)
- Masking of regional data to prevent re-identification; statistical analysis (regression,
  mixed-effects models, multiple non parametric tests, trend and change-point tests)

### Tools

**Python** (pandas, NumPy, scikit-learn, PyTorch, PySpark, PyStan) · **R** (tidyverse, ggplot2) ·
**SQL** · Spark · Linux · HPC (SLURM) · Power BI · MATLAB

### Contact

[simo.liimatta@gmail.com](mailto:simo.liimatta@gmail.com) · [LinkedIn](https://www.linkedin.com/in/simo-liimatta)
