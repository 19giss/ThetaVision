# θVision (ThetaVision)
### Handwritten Mathematical Expression Recognition Using Deep Learning

**AAI-521 | Applied Computer Vision for AI**  
University of San Diego

**Researcher:** Noslinn Gisselle Tosta  
**Project Type:** Independent Final Project

---

## Project Overview
θVision investigates how computer vision models recognize handwritten mathematical expressions and convert them into machine-readable LaTeX notation.

The project examines recognition accuracy, mathematical notation complexity, and common transcription errors. It also evaluates whether additional supervised fine-tuning improves the performance of an existing mathematical handwriting recognition model.

The research is motivated by the potential use of computer vision in educational AI systems that help students interpret and review handwritten mathematical work.

## Research Objectives

1. Explore and assess the quality of handwritten mathematical expression images.
2. Investigate a vision encoder-decoder architecture for mathematical handwriting recognition.
3. Evaluate a pretrained TrOCR model using exact-expression accuracy and character error rate (CER).
4. Perform additional supervised fine-tuning using MathWriting training data.
5. Compare baseline and fine-tuned model performance.
6. Analyze recognition errors involving mathematical notation and spatial structure.
7. Discuss the implications of recognition reliability for future educational AI applications.

## Dataset
**Dataset:** Google Research — MathWriting (Human-Written Expressions)
**Hugging Face:** https://huggingface.co/datasets/deepcopy/MathWriting-human

The dataset contains images of handwritten mathematical expressions paired with ground-truth LaTeX transcriptions.

For this project:
- 500 training examples were examined during exploratory data analysis.
- 500 training examples were used for additional fine-tuning.
- 50 validation examples were used for baseline and fine-tuned model comparisons.
- 150 held-out test examples were used for final evaluation.

These subsets were selected from the beginning of their respective data streams rather than randomly sampled from the full dataset.

## Model Architecture

The project uses a pretrained TrOCR-based vision encoder-decoder model.

- **Vision Encoder:** Vision Transformer (ViT), used to extract visual representations from handwritten images.
- **Text Decoder:** TrOCR decoder, used to generate LaTeX transcription tokens.

**Starting checkpoint:** https://huggingface.co/tjoab/latex_finetuned

The starting checkpoint was already fine-tuned for mathematical recognition.

During the additional fine-tuning experiment, the vision encoder was frozen while the decoder parameters remained trainable.

### Fine-Tuning Configuration
| Parameter | Configuration |
|---|---|
| Training examples | 500 |
| Epochs | 1 |
| Batch size | 1 |
| Learning rate | 1e-5 |
| Optimizer | AdamW |
| Training strategy | Decoder-only fine-tuning |
| Mixed precision | FP16 |
| Hardware | NVIDIA Tesla T4 |
| Maximum target length | 128 tokens |

## Repository Structure
```text
ThetaVision/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   ├── 01_MathWriting_EDA.ipynb
│   ├── 02_Baseline_Model.ipynb
│   ├── 03_Model_FineTuning.ipynb
│   └── 04_Final_Evaluation.ipynb
└── results/
    ├── README.md
    ├── baseline_metrics.csv
    ├── baseline_predictions.csv
    ├── training_loss.csv
    ├── fine_tuning_loss.png
    ├── model_comparison.csv
    ├── paired_model_predictions.csv
    ├── final_baseline_predictions.csv
    ├── final_finetuned_predictions.csv
    ├── final_test_metrics.csv
    ├── final_paired_predictions.csv
    ├── final_category_accuracy.csv
    ├── confidence_intervals.csv
    ├── final_model_comparison.png
    └── accuracy_by_structure.png
```

## Experimental Workflow
The project is organized into four Google Colab notebooks.

### Notebook 01 — Exploratory Data Analysis
`notebooks/01_MathWriting_EDA.ipynb`

- Load and visualize MathWriting samples.
- Analyze image dimensions and aspect ratios.
- Examine LaTeX transcription lengths.
- Perform a focused data-quality assessment.
- Inspect images flagged for unusual dimensions.

### Notebook 02 — Baseline Model Evaluation
`notebooks/02_Baseline_Model.ipynb`

- Load the pretrained mathematical TrOCR model.
- Perform inference on 50 validation expressions.
- Calculate exact-expression accuracy and CER.
- Visually inspect recognition errors.
- Export baseline predictions and evaluation metrics.

### Notebook 03 — Model Fine-Tuning
`notebooks/03_Model_FineTuning.ipynb`

- Prepare image tensors and tokenized LaTeX labels.
- Freeze the vision encoder.
- Fine-tune the decoder on 500 training examples.
- Monitor training loss.
- Evaluate the adapted model on validation data.
- Perform a paired comparison against the baseline.

### Notebook 04 — Final Evaluation
`notebooks/04_Final_Evaluation.ipynb`

- Evaluate both models on 150 held-out test expressions.
- Calculate final exact-expression accuracy and CER.
- Perform paired prediction analysis.
- Analyze recognition accuracy by mathematical structure.
- Visually inspect selected recognition failures.
- Calculate paired bootstrap confidence intervals.
- Generate final comparison visualizations.

## Results

### Validation Performance (50 Expressions)

| Metric | Original TrOCR | Fine-Tuned TrOCR |
|---|---:|---:|
| Exact-expression accuracy | 56.00% | 34.00% |
| Character error rate | 0.1218 | 0.1906 |

### Final Test Performance (150 Expressions)

| Metric | Original TrOCR | Fine-Tuned TrOCR |
|---|---:|---:|
| Exact-expression accuracy | 41.33% | 26.67% |
| Character error rate | 0.1445 | 0.3220 |
| Correct expressions | 62 | 40 |

Additional fine-tuning reduced test exact-expression accuracy by 14.67 percentage points.

Paired analysis identified:

- 33 expressions correctly recognized by both models.
- 81 expressions incorrectly recognized by both.
- 7 expressions improved after fine-tuning.
- 29 expressions regressed after fine-tuning.

A paired bootstrap analysis using 5,000 resamples estimated a 95% confidence interval of -22.67 to -7.33 percentage points for the accuracy difference.

These intervals describe uncertainty within the selected test subset and should not be interpreted as population-level guarantees.

### Error Analysis
Exploratory analysis examined expressions containing:

- Fractions
- Superscripts
- Subscripts
- Greek symbols

The results suggested recognition difficulties involving visually similar characters, mathematical notation, and spatial relationships.

The original model performed better across all four examined categories.

These categories overlap, and category-level accuracy measures complete-expression correctness rather than isolated symbol recognition.

## Technologies
- Python
- Google Colab
- PyTorch
- Hugging Face Transformers and Datasets
- Vision Transformer (ViT)
- TrOCR
- NumPy and Pandas
- Matplotlib
- JiWER

## Setup and Reproducibility

The θVision experiments were developed in Python on Google Colab using an NVIDIA Tesla T4 GPU.

### Running the Notebooks

1. Open the notebooks in Google Colab.
2. Select a GPU runtime, preferably an NVIDIA Tesla T4.
3. Install the required packages using `requirements.txt` or the installation commands provided in each notebook.
4. Execute the notebooks in numerical order:
   - `01_MathWriting_EDA.ipynb` — Dataset exploration and quality assessment.
   - `02_Baseline_Model.ipynb` — Baseline recognition and evaluation.
   - `03_Model_FineTuning.ipynb` — Supervised model fine-tuning.
   - `04_Final_Evaluation.ipynb` — Held-out testing and structured error analysis.
5. Load the MathWriting dataset from [Hugging Face](https://huggingface.co/datasets/deepcopy/MathWriting-human).
6. Download the [original pretrained TrOCR checkpoint](https://huggingface.co/tjoab/latex_finetuned) when prompted by the notebooks.
7. For the final comparison, provide the fine-tuned checkpoint generated in Notebook 03.

### Fine-Tuned Model Checkpoint

The fine-tuned TrOCR model is stored separately in Google Drive because its weights are too large for standard GitHub repository storage.

**[Access the fine-tuned θVision model checkpoint (Google Drive)](https://drive.google.com/drive/folders/19PUpiDYdHASpKII0m5UYL96qRM_lqy-J?usp=sharing)**

To reproduce the final evaluation:

1. Open the Google Drive link above.
2. Download the complete `fine_tuned_trocr` folder, including the model weights, tokenizer files, and configuration files.
3. Upload the folder to your own Google Drive or another directory accessible from Google Colab.
4. Open `04_Final_Evaluation.ipynb`.
5. Update the `FINE_TUNED_PATH` variable to point to the location of the downloaded checkpoint.
6. Run the notebook using a GPU runtime to reproduce the evaluation procedure.

The original notebook uses the following checkpoint location:

`/content/drive/MyDrive/ThetaVision/fine_tuned_trocr`

This path may need to be modified depending on the user's Google Drive organization.

### Saved Experimental Results

The `results/` directory contains the saved model predictions, evaluation metrics, training history, structured error analysis, confidence intervals, and visualizations.

These files allow the experimental findings to be reviewed without downloading or rerunning the trained models.

See [`results/README.md`] for a detailed description of each output file.

### Reproducibility Notes

- The experiments use fixed random seeds where applicable.
- The training, validation, and test subsets were selected from the beginning of their respective MathWriting data streams.
- Both model configurations were evaluated on identical test samples using the same inference settings.
- GPU availability, library versions, and computational differences may affect exact reproduction.
- The fine-tuned checkpoint must be accessible to reproduce the final model inference.

## Limitations

- Experiments used limited, nonrandom subsets of MathWriting.
- The original model had already been fine-tuned for mathematical handwriting recognition.
- Additional training was limited to one epoch and 500 examples.
- Exact LaTeX matching does not account for all mathematically equivalent transcriptions.
- The analysis does not establish the cause of individual recognition errors.
- The system recognizes individual expressions rather than complete handwritten student solutions.
- The current implementation does not evaluate mathematical reasoning or provide instructional feedback.

## Future Development

The long-term goal is to develop a student-facing AI tutor capable of recognizing handwritten mathematical steps and providing guided, supportive feedback.

Potential extensions include:

- Recognition of complete multi-step mathematical solutions.
- Analysis of handwritten work organization and spatial layout.
- Real-time camera-based recognition.
- Recognition uncertainty and clarification requests.
- Student-facing feedback that avoids treating transcription errors as student mistakes.

An interactive image-upload demonstration may also be developed as a future extension.

## AI Assistance and Attribution
ChatGPT (OpenAI) was used as an AI-assisted development resource for explaining computer vision concepts, suggesting code structures, assisting with debugging, and supporting the organization and documentation of experiments.
The researcher, Noslinn Gisselle Tosta, executed the experiments, reviewed model outputs, interpreted the findings, and is responsible for verifying the accuracy and academic integrity of the submitted work.
