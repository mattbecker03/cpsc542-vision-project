# CPSC 542 Project 2 Submission

## Student Information
**Names:** Matthew Becker, Lewis Campbell, Matthew Tonks  
**Student IDs:** Becker (2392377), Campbell (2409680), Tonks (2289793)

## Project Summary
This project studies **PPE compliance classification** using 3 similar PPE related datasets. The overall project performs two tasks, first **YOLOv8n** is used for person detection, and a downstream classifier predicts one of **five PPE classes** for each detected person crop: `helmet`, `safety_vest`, `full_ppe`, `partial_ppe`, and `no_ppe`. 

Second, For the classification task, detection annotations are converted into person centered crops. Our experiments compare multiple model settings, including a custom lightweight CNN (**PPENetFast**), a standard pretrained model used as a frozen feature extractor, and a fine tuned ViT based model.

## Repository Contents
This repository is organized around the main notebooks and supporting files used for Project 2:

- `PPE_Detection_Runnable.ipynb`  
  Main runnable notebook for preprocessing, model training, transfer learning, evaluation, and plots.

- `PPE_Detection_Narrative.ipynb`  
  Narrative notebook explaining the project framing, preprocessing choices, model comparisons, and interpretation.

- `project2_report.pdf`  
  Final project write-up submitted to Canvas.

- `requirements.txt`  
  Python package requirements.

- `results/plots/`  
  Exported plots and figures used in the report.

## Data Access
https://github.com/MinhNKB/helmet-safety-vest-detection
https://github.com/jomarkow/Safety-Helmet-Detection
https://www.kaggle.com/datasets/jcoral02/inriaperson


If rerunning the notebooks:
1. Download or copy the PPE datasets to your local machine.
2. Update dataset paths in the notebook if your folder structure differs.
3. Make sure any required cache directories exist or rerun the preprocessing cells to regenerate them.

## How to Run
1. Install the required Python packages from `requirements.txt`.
2. Open `PPE_Detection_Runnable.ipynb`.
3. Update local dataset paths if needed.
4. Run the notebook cells in order to reproduce preprocessing, training, evaluation, and plots.

Project guidance also lists these related commands for the broader repo:
- `python setup_datasets.py`
- `python src/ppe_production_train.py --epochs 100 --batch-size 256 --max-per-class 600`
- `python src/ppe_combined_pipeline.py`
- `python src/ppe_full_evaluation_report.py` :contentReference[oaicite:4]{index=4}

## Resources Used
- Course materials and assigned readings
- `project2instructions.md`
- PPE-related datasets used in the final project
- PyTorch / torchvision / YOLO / supporting Python libraries used in the notebooks
- Tonks had a GPU at home we used to run all the models

## Contribution Breakdown
- **BECKER** — Organized the GitHub repository and contributed to writing and assembling the final report.
- **CAMPBELL** — Contributed to writing the report and helped interpret and summarize the model results.
- **TONKS** — Developed and trained the models and ran the experiments using a personal GPU.

## GitHub Repository
**GitHub link:** 

