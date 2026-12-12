# PhishURL (PhishFusion)

**An attention-driven, interpretable phishing URL detector with a browser extension**

PhishFusion classifies a URL as phishing or legitimate using only engineered lexical and structural features. Its model, **RefTABMNet** (Reference Tabular Attention Blocked Model Network), is a lightweight TabNet-style network. Sparse attention picks the most informative features at each decision step, so predictions stay accurate, explainable and cheap enough for real-time use. The trained model is served through a local API and a Chrome extension that warns you before you land on a risky page.

---

## Features

- **Attention-driven tabular learning**: stacked Feature Transformer and Attentive Transformer blocks with sparse masks.
- **Interpretable**: attention masks aggregate into a feature-importance map showing which URL traits drove a decision.
- **Lightweight**: compact layers and a small feature set keep inference fast.
- **Browser extension** ("Ref-TABMNet PhishShield"): flags suspicious URLs and shows an interstitial warning with *Return to safety* and *Continue anyway* options.
- **REST API**: a `/predict` endpoint returns a label, a score and the extracted features.
- **Local-first**: URLs are scored on your machine and not sent to third-party services.

## Demo

| Phishing URL blocked | Legitimate URL allowed |
|---|---|
| ![Extension blocking a phishing URL](assets/extension_phishing.png) | ![Extension allowing google.com](assets/extension_benign.png) |

The extension flags the phishing URL with a score of about 0.77 in the popup (the warning page shows it rounded up to 0.99) and shows `google.com` as benign with a score of about 0.21.

## Repository Structure

```
PhishURL/
├── data/              # Labeled URL dataset(s)
├── src/               # Model, training and evaluation code
├── extension/         # Browser extension
├── web/               # Web / API component
├── preprocessing.py   # URL feature extraction and scaling
├── requirements.txt   # Python dependencies
└── .gitignore
```

## How It Works

1. **Data**: 11,431 labeled URLs (phishing = 1, legitimate = 0), cleaned of duplicates, inactive links and malformed entries.
2. **Features** (extracted from the URL string alone):

   | Group | Features |
   |---|---|
   | Protocol / host | `https`, `has_ip`, `has_at`, `has_frag` |
   | Lengths | `len_url`, `len_host`, `len_path` |
   | Character counts | `num_dots_host`, `num_hyphen_host`, `num_digits_url`, `num_query_params` |
   | Structure | `path_depth` |
   | Reference-based | `ref_phish_hits`, `ref_benign_hits`, `ref_ratio` |

3. **Scaling**: `StandardScaler`, with a stratified train/validation/test split.
4. **Model**: Feature Transformer and Attentive Transformer blocks repeated over several decision steps, with residual connections. A dense layer with sigmoid output gives the phishing probability.
5. **Training**: binary cross-entropy, Adam, learning-rate scheduling, batch normalization, dropout and L2 regularization, with early stopping on validation AUC or F1.
6. **Serving**: the trained model sits behind a FastAPI/Uvicorn service. The extension sends the current URL to it and blocks the page when the score crosses the threshold (default 0.6).

### Pipeline and Architecture

![System flow diagram](assets/system_flow.png)

![RefTABMNet model design](assets/model_design.png)

### Feature Correlation

![Feature correlation heatmap](assets/correlation_matrix.png)

## Results

| Metric | Value |
|---|---|
| ROC-AUC | 0.912 |
| Average Precision | 0.924 |
| Precision | 0.876 |
| Recall | 0.794 |
| F1-score | 0.833 |

Confusion matrix on the evaluation split:

|  | Predicted legit | Predicted phish |
|---|---|---|
| **Actual legit** | 1014 | 129 |
| **Actual phish** | 235 | 908 |

Legitimate URLs concentrate at low phishing probability (about 0.0–0.2) and phishing URLs at high probability (about 0.9–1.0).

![Metrics output](assets/metrics.png)

| Confusion matrix | Prediction probability distribution |
|---|---|
| ![Confusion matrix](assets/confusion_matrix.png) | ![Prediction probability distribution](assets/probability_distribution.png) |

| ROC curve | Precision-Recall curve |
|---|---|
| ![ROC curve](assets/roc_curve.png) | ![Precision-recall curve](assets/pr_curve.png) |

## Getting Started

### Prerequisites

- Python 3.9+
- A Chromium-based browser (for the extension)

### Installation

```bash
git clone https://github.com/itz-Naziya/PhishURL.git
cd PhishURL
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Prepare the data

```bash
python preprocessing.py
```

### Run the API

```bash
# Replace <module> with the file that defines the FastAPI app
uvicorn <module>:app --host 127.0.0.1 --port 8000
```

Interactive docs are at `http://127.0.0.1:8000/docs`. Example request:

```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'
```

Example response:

```json
{
  "label": "benign",
  "score": 0.27,
  "details": {
    "https": 1, "has_ip": 0, "len_url": 19, "len_host": 11, "len_path": 0,
    "num_dots_host": 2, "num_hyphen_host": 0, "num_digits_url": 0,
    "num_query_params": 0, "has_at": 0, "has_frag": 0, "path_depth": 0,
    "ref_phish_hits": 0, "ref_benign_hits": 0, "ref_ratio": 0
  }
}
```

Testing the endpoint from the Swagger UI:

![API test in Swagger UI](assets/api_test.png)

### Load the browser extension

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select the `extension/` folder.
3. Keep the API running, then browse normally. Risky pages trigger a warning, and the toolbar popup lets you check any URL manually.

## Roadmap

- Test robustness against adversarial and obfuscated URLs
- Add page-content and visual signals alongside URL features
- Integrate with network intrusion detection and endpoint protection
- Add live threat-intelligence updates
- Extend the approach to other threat domains such as malware and fraud analytics

## License

No license specified yet. Consider adding one (for example MIT).
