# UPI Fraud Detection Dashboard - User Guide

## Overview

This is a **Streamlit web application** that demonstrates a real-time UPI fraud detection system. It uses a hybrid AI approach combining **LSTM** (deep learning) and **XGBoost** (machine learning) models to detect fraudulent transactions.

---

## How to Run the App

```bash
# From project root directory
streamlit run 06_dashboard/app.py
```

The app will open in your browser at `http://localhost:8501`

---

## Navigation

The app has **4 main pages** accessible from the left sidebar:

| Page | What You'll See |
|------|-----------------|
| **Dashboard** | Overview of transaction data with charts |
| **Real-Time Prediction** | Test the AI with sample transactions |
| **Model Performance** | View accuracy metrics of trained models |
| **Admin Panel** | Manage devices and configure risk rules |

---

## Page-by-Page Guide

### 1. Dashboard (Main Page)

**Purpose:** Shows an overview of all transactions in the dataset.

**What to show your teacher:**
- Total number of transactions
- How many were detected as fraud
- Total money involved
- Visual charts showing fraud vs normal transactions

**Key Features:**
- KPI cards at the top (Total Transactions, Fraud Cases, Volume)
- Recent transactions table
- Bar chart: Fraud vs Normal transactions
- Histogram: Transaction amount distribution

---

### 2. Real-Time Prediction (Most Important!)

**Purpose:** This is where you **demo the AI** by entering a transaction and seeing if it's flagged as fraud.

**How to use:**
1. Fill in transaction details:
   - **Sender UPI ID** - e.g., `user@upi`
   - **Receiver UPI ID** - e.g., `merchant@upi`
   - **Amount** - Transaction amount in rupees
   - **Device ID** - MAC address of the device
   - **Hour/Day** - When the transaction happened
   - **Location** - Latitude/Longitude

2. Click **"Analyze Transaction"**

3. View results:
   - **LSTM Risk Score** - Deep learning model's prediction
   - **XGBoost Risk Score** - ML model's prediction
   - **Final Risk Score** - Combined score
   - **Verdict** - ALLOW (safe) / FLAG (suspicious) / BLOCK (fraud)

4. Scroll down to see **SHAP Explainability** - explains WHY the AI made its decision

**Demo Scenarios for Teacher:**

| Scenario | What to Enter | Expected Result |
|----------|---------------|-----------------|
| Normal Transaction | Amount: 500, Known Device: `82:4e:8e:2a:9e:28` | ALLOW |
| High Amount Fraud | Amount: 50000, Unknown Device | BLOCK |
| Suspicious Timing | Amount: 15000, Hour: 3 AM (unusual hour) | FLAG |
| Unknown Device | Any amount, Device: `00:00:00:00:00:00` | BLOCK or FLAG |

**Tip:** The known safe device is configured in `config.yaml`:
```yaml
security:
  known_safe_devices:
    - "82:4e:8e:2a:9e:28"
```

---

### 3. Model Performance

**Purpose:** Shows how accurate the AI models are.

**What it displays:**
- LSTM model metrics (if available)
- XGBoost model metrics
- Precision, Recall, F1-Score, AUC-ROC

**What to tell teacher:** "This shows our models achieve XX% accuracy in detecting fraud."

---

### 4. Admin Panel

**Purpose:** Configure the fraud detection rules (for demonstration of system capabilities).

**Three tabs:**

1. **Device Management**
   - View whitelisted (trusted) devices
   - Add/remove devices
   - See device usage history

2. **Risk Configuration**
   - Set thresholds for ALLOW/FLAG/BLOCK decisions
   - Configure amount limits (high/critical)
   - Set unusual hours (e.g., 12 AM - 5 AM)

3. **Audit Logs**
   - View flagged/blocked transactions
   - Search and filter by transaction ID or verdict
   - Export logs to CSV

---

## How to Explain to Your Teacher

### Quick Pitch (30 seconds):
> "This is a real-time UPI fraud detection system. It uses two AI models - LSTM (deep learning) and XGBoost (machine learning) - working together to detect fraudulent transactions. I can show you by entering a transaction and the system will tell you if it's safe or fraudulent."

### Demo Script (2 minutes):

1. **Start with Real-Time Prediction page**
   - Enter a normal transaction (known device, reasonable amount)
   - Show: "ALLOW - Transaction appears Safe"

2. **Show the AI explanation**
   - Scroll down to SHAP chart
   - Explain: "The AI shows which factors influenced its decision"

3. **Show fraud detection**
   - Enter high amount (₹50,000) or unknown device
   - Show: "BLOCK - High Fraud Risk Detected"

4. **Show the Dashboard**
   - Navigate to Dashboard page
   - Explain: "This is historical data showing transaction patterns"

5. **Show Admin Panel** (optional)
   - Navigate to Admin Panel
   - Explain: "These are the rules that determine when to block/flag transactions"

---

## Key Technical Points to Mention

| Feature | What to Say |
|---------|-------------|
| **Hybrid AI** | "We combine two models for better accuracy" |
| **XAI (Explainability)** | "SHAP shows WHY the AI made each decision - important for trust" |
| **Domain Rules** | "We also have rule-based checks for unknown devices and unusual hours" |
| **Real-time** | "Transactions are analyzed instantly when entered" |

---

## Troubleshooting

**App won't start?**
```bash
# Make sure you're in the right directory
cd /home/akarsh/vmshared/college-final-yr-projects/UPI_FRAUD_DETECTION
streamlit run 06_dashboard/app.py
```

**Get "Artifacts not found" error?**
- Run the training script first: `python 03_training/train.py`

**Port already in use?**
- Streamlit will use next available port (8502, 8503, etc.)
- Or kill existing process: `pkill streamlit`

---

## Files Structure

```
UPI_FRAUD_DETECTION/
├── 06_dashboard/
│   └── app.py              # Main Streamlit app
├── 04_inference/
│   └── service.py          # AI prediction logic
├── 02_models/
│   └── artifacts/          # Trained models
├── 07_configs/
│   └── config.yaml         # Configuration
└── docs/
    └── user-guide.md       # This file
```
