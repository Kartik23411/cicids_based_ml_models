# CICIDS-Based Anomaly Detector Model

A machine learning-based network intrusion detection system using the CICIDS dataset. This project implements Random Forest classifiers to detect various types of attacks like PortScan, DDoS and Denial of Service (DoS) attacks including DoS GoldenEye, DoS Slowloris, and DoS Slowhttptest.


### Implemented Detectors

1. **DoS GoldenEye Detector** - Detects GoldenEye DDoS attacks
2. **DoS Slowloris Detector** - Detects Slowloris application layer attacks
3. **DoS Slowhttptest Detector** - Detects Slowhttptest HTTP-based attacks
4. **DoS Hulk Detector** - Detects HULK DDoS attacks
5. **PortScan Detector** - Detects port scanning activities

### Machine Learning Model

- **Algorithm**: Random Forest Classifier
- **Framework**: scikit-learn
- **Training Approach**: Binary classification (BENIGN vs Attack Type)
- **Data Split**: 80% training, 20% testing
- **Feature Scaling**: StandardScaler normalization

## Dataset

This project uses the **CICIDS2017/2018 Dataset** provided by the Canadian Institute for Cybersecurity.

### Citation

If you use this dataset in your research, please cite:

```
Iman Sharafaldin, Arash Habibi Lashkari, and Ali A. Ghorbani, 
"Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization", 
4th International Conference on Information Systems Security and Privacy (ICISSP), 
Portugal, January 2018.
```

**Dataset Source**: [Canadian Institute for Cybersecurity - CICIDS](https://www.unb.ca/cic/datasets/)

### Requirements

- Python 3.8+
- Jupyter Notebook
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- joblib

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd cicids-based-anamoly-detector-model
```

2. Create and activate virtual environment:
```bash
python -m venv myenv
source myenv/bin/activate  # On Windows: myenv\Scripts\activate
```

3. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter joblib
```

### Training Models

Open Jupyter and run the notebooks:

```bash
jupyter notebook notebooks/
```

Each detector notebook (`dos_*_detector.ipynb`) contains:
- Data loading and preprocessing
- Feature selection and visualization
- Model training with hyperparameters
- Model evaluation and metrics
- Model persistence (saving .pkl files)

### Using Trained Models

```python
import joblib
import pandas as pd
from sklearn.preprocessing import StandardScaler

# Load model and scaler
model = joblib.load('models/dos_slowloris_detector.pkl')
scaler = joblib.load('models/dos_slowloris_scaler.pkl')

# Load your data
data = pd.read_csv('your_data.csv')

# Scale features
X_scaled = scaler.transform(data[selected_features])

# Make predictions
predictions = model.predict(X_scaled)
probabilities = model.predict_proba(X_scaled)
```

## Model Performance

Each detector includes:
- **Classification Report** (Precision, Recall, F1-Score)
- **Confusion Matrix** visualization
- **ROC Curve** and AUC score
- **Feature Importance** analysis

Detailed metrics are saved in `models/*_metadata.json` for each detector.

## Results

Model outputs are saved in:
- `models/` - Serialized models, scalers, and metadata
- `results/` - Visualizations (confusion matrices, ROC curves, feature comparisons)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.