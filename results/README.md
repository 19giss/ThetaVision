
# ThetaVision — Evaluation Results

This folder contains the experimental outputs generated during
the ThetaVision handwritten mathematical expression recognition
project.

The files document baseline evaluation, supervised fine-tuning,
final held-out testing, statistical analysis, and recognition errors.

## 1. Baseline Evaluation

**Notebook:** `02_Baseline_Model.ipynb`

- `baseline_predictions.csv` — Ground-truth and predicted LaTeX
  expressions for 50 validation samples.
- `baseline_metrics.csv` — Baseline accuracy, CER, model details,
  and generation settings.

**Validation results:**

- Exact-expression accuracy: 56.00%
- Character error rate: 0.1218

## 2. Fine-Tuning Experiment

**Notebook:** `03_Model_FineTuning.ipynb`

- `training_loss.csv` — Training loss recorded across 500
  optimization steps.
- `fine_tuning_loss.png` — Training loss and 20-step moving average.
- `model_comparison.csv` — Validation performance before and
  after fine-tuning.
- `paired_model_predictions.csv` — Matched validation
  predictions and recognition outcomes.

**Fine-tuned validation results:**

- Exact-expression accuracy: 34.00%
- Character error rate: 0.1906

Additional fine-tuning reduced validation accuracy by
22 percentage points.

## 3. Final Test Evaluation

**Notebook:** `04_Final_Evaluation.ipynb`

- `final_baseline_predictions.csv` — Original model predictions
  for 150 held-out test expressions.
- `final_finetuned_predictions.csv` — Fine-tuned model predictions
  for the same test expressions.
- `final_test_metrics.csv` — Final accuracy and CER comparison.
- `final_paired_predictions.csv` — Matched predictions,
  recognition outcomes, and mathematical structure indicators.
- `final_model_comparison.png` — Overall test performance
  comparison.

### Final Test Results

| Metric | Original TrOCR | Fine-Tuned TrOCR |
|---|---:|---:|
| Exact accuracy | 41.33% | 26.67% |
| CER | 0.1445 | 0.3220 |
| Correct expressions | 62/150 | 40/150 |

## 4. Structured Error Analysis

- `final_category_accuracy.csv` — Recognition accuracy for
  expressions containing fractions, superscripts, subscripts,
  and Greek symbols.
- `accuracy_by_structure.png` — Visualization of performance
  across these mathematical structure categories.

### Paired Test Outcomes

| Outcome | Expressions |
|---|---:|
| Both correct | 33 |
| Both incorrect | 81 |
| Improved | 7 |
| Regressed | 29 |

The mathematical categories are nonexclusive and were
identified using LaTeX-based patterns.

These findings are exploratory and do not directly measure
isolated symbol-recognition accuracy.

## 5. Statistical Analysis

- `confidence_intervals.csv` — Accuracy estimates and paired
  bootstrap confidence intervals.

A paired bootstrap analysis was performed using 5,000 resamples.

The estimated accuracy difference was -14.67 percentage
points, with a 95% bootstrap confidence interval of
-22.67 to -7.33 percentage points.

Because the first 150 streamed test examples were selected
rather than randomly sampled from the full dataset,
these intervals should not be interpreted as
population-wide guarantees.

## 6. Interpretation and Limitations

The original TrOCR checkpoint outperformed the additionally
fine-tuned model on the selected validation and test subsets.

The observed decline suggests that the additional fine-tuning
configuration did not improve recognition performance.

Potential contributing factors include the limited training
subset and the selected optimization configuration, but
the experiment does not establish a specific cause.

Exact-expression accuracy measures string-level agreement
with reference LaTeX, not mathematical equivalence.

The project evaluates individual handwritten mathematical
expressions and does not yet assess student reasoning or
generate instructional feedback.

## Model and Dataset Sources

**Dataset:** Google Research MathWriting  
https://huggingface.co/datasets/deepcopy/MathWriting-human

**Pretrained model:** tjoab/latex_finetuned  
https://huggingface.co/tjoab/latex_finetuned

**Project repository:**  
https://github.com/19giss/ThetaVision
