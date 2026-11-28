# Persian V32-FA — Final Experimental Summary


## Cross-Scale Evaluation of Whisper Models

Two model families, Whisper-medium and Whisper-large-v3, were
evaluated for Persian V32-FA automatic speech recognition.
For both model families, the selected transfer-learning
configuration was LoRA and LoRA,
respectively.

The experiments used the same held-out test group and identical
test samples and reference transcripts. Furthermore, the saved
validation predictions from corresponding GroupKFold folds were
re-evaluated using a common metric implementation based on the
Whisper-medium evaluation protocol. This ensured consistent
calculation of WER, CER, Digit Error Rate (DER), aligned number
group accuracy, and exact numeric sequence accuracy.

### Cross-Validation Results

Whisper-medium achieved a mean DER of
10.03 ±
3.76% across
3 folds, whereas Whisper-large-v3
achieved 10.70 ±
3.71%.

The mean aligned number group accuracy was
47.60%
for Whisper-medium and
45.56%
for Whisper-large-v3.

The exact numeric sequence accuracy, CER, and WER are reported
in the accompanying cross-scale comparison table.

### Independent Test Results

On the held-out test group containing 21
samples, Whisper-medium achieved a DER of
6.01%, compared with
8.58% for Whisper-large-v3.

The corresponding aligned number group accuracies were
70.21%
and 60.64%,
respectively.

The exact numeric sequence accuracy, CER, and WER are also
reported in the final comparison table.

### Baseline Comparison

Relative to their respective pretrained baselines, the selected
fine-tuned Whisper-medium and Whisper-large-v3 configurations
achieved DER reductions of 93.47%
and 90.34%, respectively.

### Model Selection

The recommended model was selected using the predefined
Development GroupKFold metric priority. DER was treated as the
primary criterion, followed by aligned number group accuracy,
exact numeric sequence accuracy, CER, and WER.

The selected configuration for subsequent V32-FA data collection
is **Whisper-medium**, using **LoRA**.

The independent test comparison is reported separately and was
not used to select the recommended configuration.

### Hardware Limitation

Full Fine-Tuning of Whisper-large-v3 was attempted but could not
complete its first cross-validation fold because of CUDA
out-of-memory errors on a GPU with 14.56 GiB of total memory.
Consequently, this configuration was classified as not evaluated
and excluded from the performance ranking. No performance
metrics are attributed to this unsuccessful experiment.

Full Fine-Tuning results for Whisper-medium are retained because
its three cross-validation folds were completed successfully.


## Table 1. Cross-Scale Model Comparison

| Model            | Selected strategy   | CV DER (%)   | CV Group Accuracy (%)   | CV Exact Accuracy (%)   | CV CER (%)    | CV WER (%)    | Test DER (%)   | Test Group Accuracy (%)   | Test Exact Accuracy (%)   | Test CER (%)   | Test WER (%)   |
|:-----------------|:--------------------|:-------------|:------------------------|:------------------------|:--------------|:--------------|:---------------|:--------------------------|:--------------------------|:---------------|:---------------|
| Whisper-medium   | LoRA                | 10.03 ± 3.76 | 47.60 ± 34.00           | 19.20 ± 14.23           | 16.58 ± 11.17 | 53.37 ± 34.47 | 6.01%          | 70.21%                    | 14.29%                    | 7.04%          | 28.87%         |
| Whisper-large-v3 | LoRA                | 10.70 ± 3.71 | 45.56 ± 34.93           | 18.05 ± 11.43           | 18.23 ± 12.81 | 58.90 ± 39.13 | 8.58%          | 60.64%                    | 14.29%                    | 10.65%         | 38.14%         |

## Table 2. Baseline Versus Fine-Tuned Models

| Model            | Configuration             | DER (%)   | Group Accuracy (%)   | Exact Numeric Accuracy (%)   | CER (%)   | WER (%)   |
|:-----------------|:--------------------------|:----------|:---------------------|:-----------------------------|:----------|:----------|
| Whisper-medium   | Pretrained Baseline       | 92.06%    | 0.00%                | 0.00%                        | 431.59%   | 631.96%   |
| Whisper-medium   | Selected Fine-Tuned Model | 6.01%     | 70.21%               | 14.29%                       | 7.04%     | 28.87%    |
| Whisper-large-v3 | Pretrained Baseline       | 88.84%    | 0.00%                | 0.00%                        | 242.96%   | 385.57%   |
| Whisper-large-v3 | Selected Fine-Tuned Model | 8.58%     | 60.64%               | 14.29%                       | 10.65%    | 38.14%    |

## Table 3. Transfer-Learning Strategy Results

| model_family     | strategy                           | execution_status                    |   folds_completed |   DER_percent_mean |   DER_percent_std |   aligned_number_group_accuracy_percent_mean |   aligned_number_group_accuracy_percent_std |   exact_numeric_sequence_accuracy_percent_mean |   exact_numeric_sequence_accuracy_percent_std |   CER_percent_mean |   CER_percent_std |   WER_percent_mean |   WER_percent_std |
|:-----------------|:-----------------------------------|:------------------------------------|------------------:|-------------------:|------------------:|---------------------------------------------:|--------------------------------------------:|-----------------------------------------------:|----------------------------------------------:|-------------------:|------------------:|-------------------:|------------------:|
| Whisper-medium   | LoRA                               | completed                           |                 3 |            10.0269 |           3.76352 |                                      47.5964 |                                     33.9999 |                                       19.2048  |                                      14.2287  |            16.5802 |           11.1683 |            53.373  |           34.4704 |
| Whisper-medium   | Full Fine-Tuning                   | completed                           |                 3 |            10.0612 |           3.25057 |                                      45.6717 |                                     33.2707 |                                       20.4347  |                                      14.7218  |            16.9979 |           11.2633 |            56.3179 |           36.4371 |
| Whisper-medium   | Partial Encoder Fine-Tuning        | completed                           |                 3 |            19.8418 |          12.7882  |                                      36.3846 |                                     27.2482 |                                       14.3132  |                                      11.7168  |            40.9996 |           46.6563 |            85.6192 |           65.2677 |
| Whisper-medium   | Frozen Encoder + Trainable Decoder | completed                           |                 3 |            25.6599 |          14.2728  |                                      28.2493 |                                     21.036  |                                        6.6256  |                                       6.07713 |            44.6346 |           42.3896 |            90.6198 |           53.5812 |
| Whisper-large-v3 | LoRA                               | completed                           |                 3 |            10.6992 |           3.71412 |                                      45.5555 |                                     34.9276 |                                       18.0518  |                                      11.434   |            18.231  |           12.8074 |            58.8988 |           39.1273 |
| Whisper-large-v3 | Partial Encoder Fine-Tuning        | completed                           |                 3 |            19.1546 |           9.97482 |                                      35.6738 |                                     27.9481 |                                       11.4191  |                                      11.9344  |            35.0262 |           22.1454 |            78.5325 |           34.7385 |
| Whisper-large-v3 | Frozen Encoder + Trainable Decoder | completed                           |                 3 |            71.5809 |          50.5168  |                                      18.3688 |                                     16.8612 |                                        4.13804 |                                       3.97914 |           124.213  |          102.936  |           176.652  |          115.092  |
| Whisper-large-v3 | Full Fine-Tuning                   | not_evaluated_due_to_hardware_limit |                 0 |           nan      |         nan       |                                     nan      |                                    nan      |                                      nan       |                                     nan       |           nan      |          nan      |           nan      |          nan      |
