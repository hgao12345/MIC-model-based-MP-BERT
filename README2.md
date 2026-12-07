MIC Prediction Models Based on MP-BERT
=====================================

1. Overview
This repository provides MP-BERT-based regression models for predicting the minimum inhibitory concentration (MIC) of antimicrobial peptides against Escherichia coli (E. coli) and Staphylococcus aureus (S. aureus). Separate models are provided for the two bacterial species.

2. Repository structure
E_coli_train_data/   : E. coli training data with log10-transformed MIC labels.
S_aureus_csv_data/   : S. aureus training data with log10-transformed MIC labels.
saved_models/       : Model checkpoints.
scripts/            : Supporting scripts.
src/                : Source code.
mpbert_regress.py   : Regression model entry point.
config_1024.yaml    : Model configuration.
vocab_v2.txt        : Sequence vocabulary.
pred_code.sh        : Example prediction script.

3. MIC label transformation (IMPORTANT)
The label column in E_coli_train_data/ and S_aureus_csv_data/ contains base-10 logarithm-transformed MIC values, rather than original MIC values:

    label = log10(MIC)

The regression target is continuous, not a binary classification label. Do not apply another logarithmic transformation to these labels.

To recover MIC values on the original concentration scale from the log10-scale model predictions, apply the inverse transformation:

    MIC_predicted = 10 ** predicted_label

For example, a predicted label of 1.0 corresponds to an MIC of 10, and a predicted label of 2.0 corresponds to an MIC of 100, in the original concentration unit. The inverse transformation does not change the concentration unit.

Python example:
    import numpy as np
    mic_predicted = np.power(10.0, predicted_labels)

Apply this conversion only to outputs that remain on the log10 scale. Do not apply it twice if post-processing has already restored the original scale.

4. Prediction
Select the checkpoint corresponding to the target bacterial species. Refer to pred_code.sh for the prediction command. Configure Best_Model, device_id, data_url and output_path according to the local environment, checkpoint and input/output paths. Ensure that the logs directory exists before running the script.

    bash pred_code.sh

The prediction script uses mpbert_regress.py, config_1024.yaml and vocab_v2.txt and requests CSV output. Check the output scale before interpreting the predicted MIC values.
