# SafeScan
### An LLM-Assisted Multimodal Framework for Fine-Grained Grocery Product Recognition, Allergen Conflict Detection, and Nutri-Score Grading
 
**Developed by Prasanna Gayathri T S**  
School of Computer Science Engineering and Information Systems, Vellore Institute of Technology (VIT), Vellore
 
SafeScan is an LLM-assisted multimodal grocery product analysis framework that scans the front and back images of packaged grocery products to classify product categories, detect potential allergen conflicts, highlight flagged ingredients directly on product labels, and compute standardized Nutri-Score nutrition grades.
 
The framework combines computer vision, OCR, machine learning, Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), and conformal prediction to provide an integrated grocery product analysis experience.
 
The complete system runs using free-tier resources and provides an interactive Streamlit web interface.
 
> **Disclaimer:** SafeScan is a research prototype and decision-support tool. It is not medical advice and must not be relied upon as the sole safeguard for severe food allergies. Always verify the physical product label.
 
---
 
## Table of Contents
 
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Dataset and Preparation](#dataset-and-preparation)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Screenshots](#screenshots)
- [Experimental Results](#experimental-results)
  - [Product Classification](#1-product-classification-and-modality-ablation)
  - [Conformal Prediction](#2-mondrian-conformal-prediction)
  - [Allergen Detection](#3-allergen-detection)
  - [Nutri-Score Validation](#4-nutri-score-validation)
- [Installation and Usage](#installation-and-usage)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)
- [References](#references)
- [Author](#author)
- [Acknowledgements](#acknowledgements)
 
---
 
## Project Overview
 
SafeScan allows shoppers to select their allergy profile and upload two photographs of a packaged grocery product:
 
1. **Front-of-pack image:** Used for product category classification and product-name extraction.
2. **Back-of-pack image:** Used for ingredient analysis, allergen detection, and nutritional information extraction.
 
The system performs four major operations:
 
### 1. Fine-Grained Product Classification
 
- Extracts 2048-dimensional visual embeddings using a frozen ResNet50 model.
- Extracts 500-dimensional TF-IDF text features from OCR output.
- Combines both modalities into a 2548-dimensional feature vector.
- Uses a Dense Neural Network for product classification across 21 broad food categories.
 
### 2. Calibrated Prediction Uncertainty
 
- Implements Mondrian Conformal Prediction.
- Uses a target coverage level of 90%.
- Returns a calibrated set of plausible product categories rather than relying exclusively on a single prediction.
- Helps communicate uncertainty in product classification.
 
### 3. Allergen Conflict Detection
 
A hybrid allergen detection pipeline combines:
 
- A deterministic allergen ontology (96 terms) covering nine major allergen groups.
- Indian ingredient terminology and regional food synonyms.
- Open Food Facts retrieval for product-level cross-checking.
- Gemini-based text-only reasoning to recover OCR misspellings.
- EasyOCR word coordinates to highlight detected allergens directly on the product label.
 
The final verdict is one of:
 
- **Conflict Found:** The ontology or Gemini found one of the selected allergens.
- **Safe:** Neither found a conflict and Gemini returned Safe.
- **Uncertain:** Any other case.
 
The deployed prototype does not separately check whether the label text is complete, or use the Open Food Facts record to lower confidence. **Safe never guarantees that a product is allergen-free.**
 
### 4. Nutri-Score Grading
 
- Extracts structured nutritional values per 100 g using Gemini.
- Applies the deterministic Nutri-Score 2017 general-foods calculation.
- Produces a nutrition grade from A to E.
- **Web prototype:** counts a missing value as zero, lists the missing fields and marks the grade as a rough guide.
- **Evaluation code:** gives no grade when energy, sugars, saturated fat or sodium is missing.
 
---
 
## Key Features
 
| Feature | Description |
|---|---|
| Multimodal Classification | ResNet50 visual features fused with TF-IDF OCR features |
| 21 Food Categories | Broad grocery product classification |
| Conformal Prediction | Mondrian calibration with 90% target coverage |
| Nine Allergen Groups | 96-term allergen ontology with Indian ingredient terms |
| RAG Grounding | Open Food Facts product-level cross-checking |
| LLM-Assisted OCR Recovery | Gemini-based correction of OCR misspellings |
| Visual Allergen Highlighting | Bounding boxes drawn around flagged ingredients |
| Nutri-Score | Deterministic A–E nutrition grading |
| Interactive Interface | Streamlit-based grocery product analysis |
| Free-Tier Deployment | Google Colab backend with Cloudflare Quick Tunnel |
 
---
 
## Dataset and Preparation
 
### Primary Dataset
 
**IIT Patna Grocery_Items Dataset**
 
- Format: COCO
- Source: [Roboflow Universe – IIT Patna Grocery Items](https://universe.roboflow.com/iit-patna-qg1jh/grocery_items-7i2em)
- Workspace: `iit-patna-qg1jh`
- Project: `grocery_items-7i2em`
 
### Dataset Statistics
 
| Description | Count |
|---|---:|
| Original shelf and package photographs | 6,695 |
| Original brand-level classes | 4,400+ |
| Original cropped images | 11,936 |
| Leakage-audited cropped images | 11,724 |
| Final broad food categories | 21 |
| Source photographs in audited crop set | 1,523 |
 
### Data Preparation Pipeline
 
1. Downloaded the IIT Patna Grocery_Items dataset.
2. Extracted product bounding boxes from COCO annotations.
3. Cropped individual grocery products from shelf photographs.
4. Collapsed more than 4,400 brand-level classes into 21 broad food categories using keyword mapping.
5. Limited the number of crops to a maximum of 800 per category.
6. Performed OCR using EasyOCR.
7. Regenerated the dataset with source-photograph IDs retained to prevent train-test leakage.
 
The final leakage-audited dataset contains **11,724 cropped images**.
 
### Reference and Proxy Benchmark Data
 
[Open Food Facts](https://world.openfoodfacts.org/) is used for:
 
- Product-name-based retrieval.
- Ingredient and allergen cross-checking.
- Nutritional information reference.
- A 150-product proxy evaluation benchmark.
 
---
 
## System Architecture
 
### Product Classification Pipeline
 
```text
             FRONT-OF-PACK IMAGE
                      |
             +--------+--------+
             |                 |
             v                 v
          EasyOCR           ResNet50
             |                 |
             v                 v
          TF-IDF          Visual Features
          (500-d)           (2048-d)
             |                 |
             +--------+--------+
                      |
                      v
             Feature Standardisation
                      |
                      v
             Concatenation (2548-d)
                      |
                      v
               Dense Neural Network
                 (512-256-128)
                      |
             +--------+--------+
             |                 |
             v                 v
       Top-1 Category     Mondrian
        + Probability   Conformal Prediction
                              |
                              v
                    Calibrated Category Set
```
 
### Allergen Detection Pipeline
 
```text
             BACK-OF-PACK IMAGE
                      |
                      v
                   EasyOCR
                 (Text + Boxes)
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Allergen     Open Food    Gemini
       Ontology     Facts RAG    Reasoning
          |           |           |
          +-----------+-----------+
                      |
                      v
              Allergen Conflict
                  Detection
                      |
                      v
             Safe / Conflict /
                 Uncertain
                      |
                      v
           Visual Allergen Highlighting
```
 
### Nutrition Analysis Pipeline
 
```text
             BACK-OF-PACK IMAGE
                      |
                      v
                   EasyOCR
                      |
                      v
                 Gemini API
                      |
                      v
           Structured Nutrient Extraction
                      |
                      v
             Missing Field Flagging
                      |
                      v
          Nutri-Score 2017 Formula
                      |
                      v
                 Grade A-E
```
 
---
 
## Technology Stack
 
| Component | Technology |
|---|---|
| Image Feature Extraction | ResNet50 |
| Text Feature Extraction | TF-IDF Vectorizer |
| Classification Model | TensorFlow / Keras |
| Baseline Models | Logistic Regression, k-NN, Random Forest |
| OCR Engine | EasyOCR |
| Prediction Calibration | Mondrian Conformal Prediction |
| LLM Reasoning | Google Gemini API |
| LLM SDK | google-genai |
| Retrieval Grounding | Open Food Facts API |
| Nutrition Scoring | Nutri-Score 2017 |
| Backend API | FastAPI |
| API Server | Uvicorn |
| Temporary Tunnelling | Cloudflare Quick Tunnel |
| Frontend | Streamlit |
| Development Environment | Google Colab |
 
### Classifier Configuration
 
- ResNet50: Frozen ImageNet weights.
- Visual embedding: 2048 dimensions.
- TF-IDF: 500 features using unigrams and bigrams.
- Fused representation: 2548 dimensions.
- Dense layers: 512 → 256 → 128.
- Regularisation: Batch Normalisation, Dropout, and L2.
- Conformal prediction significance level: α = 0.1.
 
---
 
## Repository Structure
 
```text
grocery-recognition/
├── 01_dataset_preparation_ocr.py         # Cropping, category mapping, OCR
├── 02_train_fusion_classifier.py         # Features, fusion, dense network
├── 02b_quick_baselines.ipynb             # Quick baseline experiments
├── 03_llm_layer.py                       # First LLM-assisted pipeline
├── 04_conformal_rag_nutriscore.py        # Conformal, Open Food Facts, Nutri-Score
├── 05_ontology_highlighting.ipynb        # Allergen ontology and highlighting
├── 06_web_api_backend.ipynb              # FastAPI backend and tunnel
├── 07_proxy_benchmark_experiments.ipynb  # Allergen and nutrition evaluation
├── app.py                                # Streamlit frontend
└── README.md
```
 
---
 
## Screenshots
 
<img width="1895" height="997" alt="chocolate_result" src="https://github.com/user-attachments/assets/5a0e4ae7-e6f2-43bf-8a6a-ae27fcaa0de6" />
<img width="1917" height="1026" alt="chocolate_result_2" src="https://github.com/user-attachments/assets/19b92f60-661b-4b69-98f6-7d22db5aeafc" />
<img width="1917" height="1077" alt="chocolate_result_3" src="https://github.com/user-attachments/assets/faa90c85-5c51-4956-9d45-d0da3fd2754f" />
<img width="1882" height="1057" alt="chocolate_result_4" src="https://github.com/user-attachments/assets/0f4ccf81-f50a-4d33-99f9-ac0d32c2e7c8" />
<img width="1625" height="620" alt="image" src="https://github.com/user-attachments/assets/765822c8-2955-4b03-b941-242f16b0dce6" />
 
---
 
## Experimental Results
 
Classification results use the revised, leakage-audited protocol. Allergen and nutrition results use a proxy benchmark.
 
> The code for the grouped split and independent conformal calibration, and the corresponding model files, are available from the corresponding author on request.
 
Evaluation setup:
 
- Source-photograph-grouped train-test splits.
- Five random seeds.
- 11,724 cropped images.
- Open Food Facts proxy benchmark.
- 150 test products.
- 6% simulated OCR character error for the primary proxy evaluation.
 
### 1. Product Classification and Modality Ablation
 
**Grouped Split Results (5 Seeds)**
 
| Model | Random Split Accuracy | Grouped Split Accuracy | Grouped Macro-F1 |
|---|---:|---:|---:|
| Image Only (ResNet50) | 89.57 ± 0.20% | 79.71 ± 0.91% | 0.782 ± 0.013 |
| Text Only (TF-IDF) | 20.21 ± 0.29% | 16.11 ± 0.22% | 0.218 ± 0.009 |
| Fused Dense NN | 89.77 ± 0.35% | **81.11 ± 0.96%** | **0.805 ± 0.012** |
| Logistic Regression | — | 80.60% | 0.796 |
| k-NN (k=5) | — | 74.66% | 0.718 |
| Random Forest | — | 71.56% | 0.696 |
 
**Multimodal Analysis**
 
Although feature fusion achieved the highest grouped accuracy, its overall improvement over image-only classification was not statistically significant:
 
- McNemar test: p = 0.156.
- Paired t-test: p = 0.071.
- 55.1% of shelf crops contained no usable OCR text.
 
An exploratory stratified analysis on images containing at least six OCR tokens (n = 299) showed:
 
- Accuracy improvement: +6.69 percentage points.
- 95% cluster-bootstrap CI: +1.34 to +13.51.
- p < 0.001.
 
This suggests that OCR-derived text features can provide additional classification value when sufficient readable text is available.
 
### 2. Mondrian Conformal Prediction
 
**Target Coverage: 90%**
 
| Configuration | Coverage | Mean Set Size | Singletons | Empty Sets |
|---|---:|---:|---:|---:|
| Mondrian (Independent Calibration) | 92.65% | 3.62 | 43.2% | 0.0% |
| Marginal Split Conformal | 94.18% | 3.30 | 57.5% | 0.0% |
| Prototype (20/class) | 58.1% | 0.60 | 60.4% | 39.6% |
 
The independently calibrated Mondrian configuration achieved 92.65% empirical coverage against the 90% target.
 
### 3. Allergen Detection
 
**Open Food Facts Proxy Benchmark**
 
- 150 products.
- 237 positive product-allergen pairs.
- 1,113 negative product-allergen pairs.
- 6% simulated OCR character error.
 
| Configuration | Conflict Recall | False-Safe Rate | Uncertain on Negatives |
|---|---:|---:|---:|
| Ontology Only | 62.9% | 27.4% | 4.0% |
| Ontology + Conservative Fallback | 62.9% | 0.0% | 97.1% |
| Ontology + Gemini | **84.4%** | 13.1% (95% CI: 9.1–18.0) | 4.0% |
 
The benchmark uses an extended 124-term ontology, its own Gemini prompt and a rule-based verdict combiner. These differ from the deployed prototype.
 
**Product-Level Analysis**
 
For the default allergy profile (gluten, milk, and peanut):
 
- Ontology + Gemini: 2.3% false-Safe rate (2/86; 95% CI: 0.3–8.1%).
- Ontology only: 15.1% false-Safe rate.
 
The LLM-assisted approach improved conflict recall and reduced product-level false-Safe outcomes in this benchmark. However, false-Safe errors remain possible.
 
### 4. Nutri-Score Validation
 
**Formula Agreement with Open Food Facts**
 
| Metric | Result |
|---|---:|
| Products evaluated | 145 |
| Exact grade agreement | 73.1% |
| Agreement within one grade | 96.6% |
| Weighted Cohen's kappa | 0.745 |
 
Differences primarily arise because Open Food Facts uses the updated Nutri-Score algorithm, whereas SafeScan implements the 2017 general-foods algorithm.
 
**Gemini Nutrient Extraction**
 
| Metric | Result |
|---|---:|
| Products graded | 96.0% |
| Exact agreement among graded items | 82.6% |
| Agreement within one grade among graded items | 97.2% |
| Weighted Cohen's kappa | 0.847 |
| Exact agreement overall | 79.3% |
 
By comparison, an LLM-free regex parser graded only 20.7% of products at 6% simulated OCR noise.
 
**Missing Nutrient Handling**
 
The evaluation code withholds the grade when energy, sugars, saturated fat or sodium is missing. The web prototype does not yet do this: it counts missing values as zero and marks the grade as a rough guide, which can make a product look healthier than it is.
 
---
 
## Installation and Usage
 
SafeScan provides two primary execution options.
 
### Option A: Interactive Web Application
 
The application uses Google Colab for the backend and a locally running Streamlit frontend.
 
#### Step 1: Start the Colab Backend
 
1. Open `06_web_api_backend.ipynb` in Google Colab.
2. Select a T4 GPU runtime if available.
3. Execute all notebook cells from top to bottom.
4. Download the model weights, preprocessing objects, and calibration scores automatically using the provided setup.
5. Enter your Google Gemini API key when prompted.
 
The required model artifacts include:
 
- `safescan_classifier.h5`
- `preprocessors.pkl`
- `per_class_scores.pkl`
 
#### Step 2: Start the Backend Server
 
The final notebook cell starts:
 
- FastAPI.
- Uvicorn.
- Cloudflare Quick Tunnel.
 
It generates:
 
- A temporary public API URL.
- A session-specific API access key.
 
Keep the Google Colab session running while using the application.
 
#### Step 3: Launch the Streamlit Frontend
 
Clone the repository:
 
```bash
git clone https://github.com/Prasanna-Gayathri/grocery-recognition.git
cd grocery-recognition
```
 
Install the frontend dependencies:
 
```bash
pip install streamlit requests pillow
```
 
Run the application:
 
```bash
streamlit run app.py
```
 
#### Step 4: Analyse a Grocery Product
 
1. Open the Streamlit application in your browser.
2. Enter the temporary backend API URL in the sidebar.
3. Enter the API access key.
4. Select the relevant allergy profile.
5. Upload the front-of-pack photograph.
6. Upload the back-of-pack photograph.
7. Click **Analyse**.
 
The application displays:
 
- Predicted product category.
- Classification probability.
- Calibrated conformal prediction set.
- Allergen conflict verdict.
- Visually highlighted allergen matches.
- Extracted nutritional information.
- Nutri-Score grade and breakdown.
 
An offline sample report is also available through the interface.
 
### Option B: Run Proxy Benchmark Experiments
 
1. Open `07_proxy_benchmark_experiments.ipynb` in Google Colab.
2. Set `DRYRUN = True` for an offline smoke test.
3. Set `DRYRUN = False` to fetch the Open Food Facts benchmark and reproduce the evaluation results.
4. Run the notebook to generate the evaluation outputs and `safescan_results.zip`.
 
To evaluate real photographed back-of-pack labels:
 
1. Prepare `real_labels.csv` following Section 9 of the notebook.
2. Set `RUN_REAL = True`.
3. Execute the evaluation pipeline.
 
---
 
## Known Limitations
 
### 1. Proxy Benchmark for Allergen Evaluation
 
Allergen and nutrition performance metrics currently rely on an Open Food Facts proxy benchmark with simulated OCR noise.
 
A manually transcribed dataset of real photographed back-of-pack labels has not yet been used for the reported primary evaluation.
 
Direct OCR Character Error Rate (CER), Word Error Rate (WER), and real-photo pack-level validation remain future work.
 
### 2. Category and Language Scope
 
- The classifier supports 21 broad grocery product categories.
- The deployed pipeline primarily processes English text.
- The allergen ontology covers nine major allergen groups.
- Mustard, celery and sulphites are not covered.
- "May contain" and "traces of" statements are not distinguished from declared ingredients.
- Hindi OCR has been experimentally implemented in `05_ontology_highlighting.ipynb`, but the deployed deterministic ontology and visual highlighting currently match English spellings only.
 
### 3. Nutri-Score Scope
 
The implementation uses the 2017 Nutri-Score algorithm for general foods.
 
Beverages, fats and cheeses need separate scoring rules, which are not implemented.
 
The implemented algorithm should not be interpreted as an official Indian FSSAI front-of-pack nutrition grade.
 
### 4. Temporary Backend Hosting
 
The API runs within a Google Colab session and is exposed through a temporary Cloudflare Quick Tunnel.
 
The public URL changes when the runtime restarts.
 
### 5. Free-Tier API Limitations
 
Gemini free-tier quotas restrict the number of daily scans.
 
When the API quota is exhausted or the service is unavailable, the system degrades gracefully to the available OCR and deterministic allergen detection components.
 
### 6. Allergy Safety
 
OCR errors, incomplete ingredient information, unrecognised ingredient synonyms, and limitations in the allergen ontology can cause missed conflicts.
 
SafeScan must not replace physical label verification or professional medical advice.
 
---
 
## Future Improvements
 
Potential directions for further development include:
 
- Expanding the grocery dataset and supported product categories.
- Improving OCR accuracy for multilingual Indian food labels.
- Extending the allergen ontology to cover additional allergens and cross-contamination warnings.
- Building a manually labelled real-world back-of-pack evaluation dataset.
- Evaluating OCR performance using CER and WER.
- Integrating updated Nutri-Score algorithms and region-specific nutritional standards.
- Exploring improved multimodal feature fusion strategies.
- Deploying a persistent backend instead of temporary Colab hosting.
- Improving calibration and uncertainty communication for real-world product images.
 
---
 
## References
 
### Base Research Paper
 
Pettersson, T., Riveiro, M., & Löfström, T. (2024).
 
*Multimodal fine-grained grocery product recognition using image and OCR text.*
 
Machine Vision and Applications, 35(3), 79.
 
https://doi.org/10.1007/s00138-024-01549-9
 
### Dataset
 
IIT Patna Grocery_Items Dataset.
 
Roboflow Universe.
 
https://universe.roboflow.com/iit-patna-qg1jh/grocery_items-7i2em
 
### Reference Database
 
Open Food Facts.
 
https://world.openfoodfacts.org/
 
### Nutrition Scoring
 
Nutri-Score, Santé publique France (2017), general-foods calculation methodology.
 
---
 
## Author
 
**Prasanna Gayathri T S**, developer of SafeScan and first author of the accompanying manuscript.  
GitHub: [@Prasanna-Gayathri](https://github.com/Prasanna-Gayathri)  
LinkedIn: [Prasanna Gayathri](https://www.linkedin.com/in/prasanna-gayathri-518b702a1/)
 
Manuscript co-authors: Padmakumari P. (corresponding author), Suganya D. and Ramkumar T.
 
---
 
## Acknowledgements
 
- **Dataset:** IIT Patna Grocery_Items Dataset via Roboflow Universe.
- **Reference Database:** Open Food Facts.
- **Research Foundation:** Pettersson, Riveiro & Löfström (2024).
- **Nutrition Standard:** Nutri-Score, Santé publique France (2017).
- **AI Reasoning:** Google Gemini API.
 
---
 
**SafeScan — Making Grocery Product Information More Accessible Through Multimodal AI.**
 
