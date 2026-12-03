# Concrete Spalling

**[Português](README.md)**

Web application for predicting the occurrence of concrete spalling, assessing pointwise prediction reliability using the DCAL method, and providing local explanations based on SHAP values.

**[Access the application](https://spalling-confiabilidade.streamlit.app/)**

The XGBoost model uses eight features and was trained on 904 samples from 47 bibliographic references. The model and decision criteria remain fixed during use.

## Usage

1. Fill in the eight fields using the specified units and click **Avaliar** (Evaluate).
2. Review the predicted class, the estimated probability, and the CL and AL indicators.
3. In the sections below the result, review the SHAP contributions and information on the ten nearest neighbors.

**Carregar exemplo** (Load example) fills in the fields with a sample from the training dataset. **Limpar campos** (Clear fields) clears the input fields and the current result while preserving the evaluation history.

Each valid evaluation adds a row to the history. Use **Baixar histórico de avaliações (.xlsx)** (Download evaluation history) to save the results. The history is temporary and is cleared when the page is reloaded.

| Feature | Input unit |
|---|---|
| Water-to-binder ratio | Ratio, e.g., 0.30 |
| Silica fume-to-binder ratio | Ratio, e.g., 0.10 |
| Maximum aggregate size | mm |
| Polypropylene fiber content | kg/m³ |
| Heating rate | °C/min |
| Maximum exposure temperature | °C |
| Characteristic length | mm |
| Moisture content | %, e.g., 3 for 3% |

The characteristic length is the shortest vapor escape distance between the centroid and the surface of the specimen. The moisture content entered as a percentage is converted to a fraction before calculation.

## Pointwise prediction reliability using DCAL

DCAL assesses the reliability of individual predictions. Applied after prediction, it combines a density filter with two indicators: **Local Agreement (CL, from the Portuguese *Concordância Local*)** and **Local Fit (AL, from the Portuguese *Ajuste Local*)**.

CL assesses the agreement between the predicted class and the actual classes of neighboring samples. AL considers the classifier's historical performance on these samples, based on out-of-fold predictions. In both indicators, closer neighbors receive greater weight.

<p align="center">
  <img src="docs/figuras/dcal-fluxo.png" width="640" alt="DCAL workflow: density filtering, neighbor selection, CL and AL calculation, and reliability classification.">
</p>

*Workflow for pointwise prediction reliability assessment using a density filter, Local Agreement, and Local Fit. Source: [Amaral and Real (2026)](https://doi.org/10.1590/s1678-86212026000101027).*

In this application, a prediction is classified as reliable when CL ≥ 0.80 and AL ≥ 0.75. These thresholds are operational choices for the dataset under study. The indicators do not represent probabilities of correct prediction, and classification as reliable does not guarantee that a prediction is correct.

The DCAL formulas, parameters, and illustrative example are presented in [Methodology (in Portuguese)](docs/METODOLOGIA.md).

## Limits of applicability

Spalling occurrence is predicted when the estimated probability is greater than or equal to 0.50.

The dataset represents small-scale concrete specimens without external mechanical loading or imposed restraint against deformation. The results do not directly represent loaded or restrained structural elements. The extrapolation warning identifies values outside the individual observed ranges; being within these ranges does not guarantee empirical support for a particular combination of features.

## Running locally

Tested environment: Python 3.12. In the repository directory, create a virtual environment and install the dependencies:

```bash
python -m venv .venv
```

Activate the environment in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Then run:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The required model and operational dataset files are included in the repository. No model training is required to run the application.

## Tests

```bash
python -m unittest discover -s tests -v
```

The tests check numerical reference results, invalid inputs, form workflow, and history export. They verify the implementation and do not replace experimental validation of the model.

## Data and references

The [Fire-Induced Concrete Spalling Dataset](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset) contains the 904 records and the [mapping of the 47 bibliographic references](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset/blob/main/reference_mapping.csv).

The operational dataset `assets/reference.csv` contains the eight features used by the application, record and reference identifiers, observed classes, and correctness indicators for out-of-fold predictions obtained through leave-one-reference-out cross-validation (LOROCV). This dataset is required to calculate CL and AL.

Related scientific publication:

Amaral, M. M. do; Real, M. de V. **Podemos confiar na predição de spalling do concreto sob incêndio por aprendizado de máquina?** Ambiente Construído, v. 26, e155274, 2026. [DOI](https://doi.org/10.1590/s1678-86212026000101027). The article describes an earlier stage of the research, with 855 samples; its results should not be attributed directly to the current version of the application.

## Reference version and citation

Reference version: [v1.0.0](https://github.com/MarceloAmaral28/spalling-confiabilidade/releases/tag/v1.0.0).

Suggested software citation:

> AMARAL, Marcelo Mesquita do. Spalling do concreto: aplicativo de predição e confiabilidade pontual. 2026. Version 1.0.0. Available at: https://github.com/MarceloAmaral28/spalling-confiabilidade.

## License

The source code and documentation authored by Marcelo Mesquita do Amaral are licensed under the [MIT License](LICENSE). The trained model and data files are not covered by this license. See [Scope of the license (in Portuguese)](docs/LICENCA.md).
