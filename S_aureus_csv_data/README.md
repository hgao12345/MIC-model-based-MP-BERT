# MIC Training Data for *Staphylococcus aureus* (*S. aureus*)

[Back to the main repository](../README.md)

## Dataset Description

This directory contains data for training the MP-BERT-based MIC regression model for *Staphylococcus aureus* (*S. aureus*).

## Label Definition

> [!IMPORTANT]
> The `label` column contains log10-transformed minimum inhibitory concentration (MIC) values, not original MIC values or binary class labels.

$$
\mathrm{label} = \log_{10}(\mathrm{MIC})
$$

**The labels have already been transformed and should not be log-transformed again before training.**

## Conversion to the Original MIC Scale

To recover the original MIC values or convert log10-scale model predictions back to the original concentration scale, use:

$$
\mathrm{MIC} = 10^{\mathrm{label}}
$$

```python
MIC = 10 ** label
MIC_predicted = 10 ** predicted_label
```

For example, a label of 1.0 corresponds to an MIC of 10 in the original concentration unit. The inverse transformation preserves the original concentration unit.

For additional model and prediction instructions, see the [main README](../README.md).
