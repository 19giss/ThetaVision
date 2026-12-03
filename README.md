
# ThetaVision
### Handwritten Mathematical Expression Recognition Using Deep Learning

**AAI-521 | Applied Computer Vision for AI**  
University of San Diego

## Project Overview

ThetaVision investigates how computer vision models recognize
handwritten mathematical expressions and convert them into
machine-readable LaTeX notation.

The project focuses on recognition accuracy, mathematical
notation complexity, and common model errors.

## Research Objectives

- Explore and preprocess handwritten mathematical images.
- Evaluate deep learning methods for mathematical recognition.
- Investigate model adaptation and fine-tuning.
- Analyze recognition performance and common errors.
- Examine how recognition reliability affects future
  educational AI applications.

## Dataset

Google Research — MathWriting (Human-Written Expressions)

https://huggingface.co/datasets/deepcopy/MathWriting-human

## Technologies

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- OpenCV
- Matplotlib


## Project Status

Current phase: Baseline model evaluation completed.

### Completed
- Explored 500 MathWriting training samples.
- Analyzed image dimensions, aspect ratios, and LaTeX lengths.
- Conducted a focused data-quality assessment.
- Loaded a pretrained TrOCR mathematical recognition model.
- Evaluated 50 MathWriting validation expressions.

### Preliminary Baseline Results
- Model: `tjoab/latex_finetuned`
- Exact-expression accuracy: 56.00%
- Character error rate (CER): 0.1218
- Evaluation subset: 50 validation images

These results are preliminary and do not represent
performance across the full dataset.

### Next Steps
- Conduct model comparison or fine-tuning experiments.
- Evaluate recognition improvements.
- Complete validation and error analysis.
- Prepare the final technical report and presentation.

## Future Development

The long-term goal is to develop a student-facing AI tutor
capable of recognizing handwritten mathematical steps and
providing guided feedback.

An interactive image-upload demonstration may be developed
as an optional project extension.

## Author

Noslinn Gisselle Tosta

*AAI-521 Independent Final Project*
