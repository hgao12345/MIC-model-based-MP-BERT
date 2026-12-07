# MIC Prediction Models Based on MP-BERT

## 1. Overview

This repository provides MP-BERT-based regression models for predicting the minimum inhibitory concentration (MIC) of antimicrobial peptides against *Escherichia coli* (*E. coli*) and *Staphylococcus aureus* (*S. aureus*). Separate models are provided for the two bacterial species.

## 2. Repository Structure

| File or directory | Description |
| --- | --- |
| [`E_coli_train_data/`](./E_coli_train_data/) | *E. coli* training data with log10-transformed MIC labels. |
| [`S_aureus_csv_data/`](./S_aureus_csv_data/) | *S. aureus* training data with log10-transformed MIC labels. |
| [`saved_models/`](./saved_models/) | Model checkpoints. |
| [`scripts/`](./scripts/) | Supporting scripts. |
| [`src/`](./src/) | Source code. |
| [`mpbert_regress.py`](./mpbert_regress.py) | Regression model entry point. |
| [`config_1024.yaml`](./config_1024.yaml) | Model configuration. |
| [`vocab_v2.txt`](./vocab_v2.txt) | Sequence vocabulary. |
| [`pred_code.sh`](./pred_code.sh) | Example prediction script. |

## 3. MIC Label Transformation

> [!IMPORTANT]
> The `label` column in [`E_coli_train_data/`](./E_coli_train_data/) and [`S_aureus_csv_data/`](./S_aureus_csv_data/) contains base-10 logarithm-transformed MIC values, rather than original MIC values.

$$
\mathrm{label} = \log_{10}(\mathrm{MIC})
$$

The regression target is continuous, not a binary classification label. **Do not apply another logarithmic transformation to these labels.**

### Conversion to the Original MIC Scale

To recover MIC values on the original concentration scale from log10-scale model predictions, apply the inverse transformation:

$$
\mathrm{MIC}_{\mathrm{predicted}} = 10^{\mathrm{predicted\_label}}
$$

| Predicted label (log10 scale) | MIC (original scale) |
| ---: | ---: |
| 0.0 | 1 |
| 1.0 | 10 |
| 2.0 | 100 |

The inverse transformation preserves the original concentration unit.

### Python Example

```python
import numpy as np

mic_predicted = np.power(10.0, predicted_labels)
```

Apply this conversion only to outputs that remain on the log10 scale. Do not apply it twice if post-processing has already restored the original scale.

## 4. Prediction

Select the checkpoint corresponding to the target bacterial species from [`saved_models/`](./saved_models/). Refer to [`pred_code.sh`](./pred_code.sh) for the prediction command.

Configure `Best_Model`, `device_id`, `data_url`, and `output_path` according to the local environment, checkpoint, and input/output paths. Ensure that the `logs` directory exists before running the script.

```bash
bash pred_code.sh
```

The prediction script uses [`mpbert_regress.py`](./mpbert_regress.py), [`config_1024.yaml`](./config_1024.yaml), and [`vocab_v2.txt`](./vocab_v2.txt) and requests CSV output. Check the output scale before interpreting the predicted MIC values.
