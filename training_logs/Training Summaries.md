# Training Loss Summaries

## FT-A (Dataset A)

| Metric | Initial | Final |
|---|---:|---:|
| Training loss | 2.5111 (Step 10) | 1.4839 (Step 100) |
| Validation loss | 1.5594 (Step 20) | 1.3177 (Step 100) |
| Validation token accuracy | 61.78% | 66.89% |

- Validation loss reduction: **15.5%**
- Overall training loss: **1.5262**
- Lowest recorded validation loss: **1.3177**

## FT-B (Dataset B)

| Metric | Initial | Final |
|---|---:|---:|
| Training loss | 1.7269 (Step 16) | 1.0742 (Step 96) |
| Validation loss | 1.2093 (Step 32) | 1.0193 (Step 96) |
| Validation token accuracy | 68.41% | 72.69% |

- Validation loss reduction: **15.7%**
- Lowest recorded validation loss: **1.0193**
- Log ends at Step 96 (Epoch 0.779).

## Comparison

| Metric | FT-A | FT-B |
|---|---:|---:|
| Final training loss | 1.4839 | 1.0742 |
| Final validation loss | 1.3177 | 1.0193 |
| Final validation accuracy | 66.89% | 72.69% |
| Validation loss reduction | 15.5% | 15.7% |

*Note: Training steps and evaluation intervals differ. FT-B figures represent the final available log entries, not necessarily the completed training run.*


## WORDED IN DEPTH - Fine-Tuning Experiment A (FT-A)

Dataset A training was recorded across 100 optimizer steps. The logged training loss decreased from 2.5111 at step 10 to 1.4839 at step 100. The overall training loss reported at the end of the log was 1.5262.

Validation loss decreased from 1.5594 at step 20 to 1.3177 at step 100, representing an approximately 15.5% reduction. Validation mean token accuracy increased from 61.78% to 66.89%.

Although training loss fluctuated at several points, the overall trend was downward. Validation loss also decreased across the recorded evaluations, with the lowest recorded value occurring at the final evaluation. These results suggest that Dataset A fine-tuning improved the model's performance on the training and validation data.

## Fine-Tuning Experiment B (FT-B)

Dataset B training logs contain recorded progress through step 96 (epoch 0.779). Training loss decreased from 1.7269 at step 16 to 1.0742 at step 96.

Validation loss decreased from 1.2093 at step 32 to 1.0193 at step 96, representing an approximately 15.7% reduction. Validation mean token accuracy increased from 68.41% to 72.69%.

The recorded training loss showed an overall downward trend, while validation loss decreased at each recorded evaluation. These results suggest that Dataset B improved the model's performance on the training and validation data during the recorded portion of training.

**Note:** The available FT-B loss log ends at step 96. Therefore, these results describe the recorded progress and should not be interpreted as confirmation of a completed training run.

## Overall Comparison

Both fine-tuning experiments demonstrated decreasing training and validation loss. FT-A's validation loss decreased by approximately 15.5%, while FT-B's decreased by approximately 15.7% over their respective recorded evaluation periods.

FT-B also reached a lower final recorded validation loss (1.0193) than FT-A (1.3177). However, the experiments used different datasets and their logs cover different numbers of steps, so loss values alone do not establish which model performed better on the final evaluation benchmark.

Final model performance should therefore be assessed using the shared evaluation benchmark and the recorded accuracy results.