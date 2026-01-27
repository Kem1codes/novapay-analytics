================================================================================
NOVAPAY FRAUD DETECTION PROJECT
FINAL SUMMARY REPORT
================================================================================

DATASET OVERVIEW
----------------
Total Transactions        : 10,780
Fraud Cases               : 981 (9.10%)
Training Set              : 8624 rows (673 fraud)
Test Set                  : 2156 rows (308 fraud)
Features Engineered       : 28 total

MODEL PERFORMANCE (Test Set)
----------------------------
Model                 Precision   Recall   F1-Score   ROC-AUC
--------------------------------------------------------------
Logistic Regression      78%        94%      0.86       0.97
Random Forest           100%        92%      0.96       0.99
XGBoost                  93%        92%      0.93       0.97

BEST MODEL: RANDOM FOREST
------------------------
✔ 100% Precision – Zero false positives
✔ 92% Recall – Detected 283 out of 308 fraud cases
✔ No legitimate transactions blocked
✔ Strong balance between fraud prevention and customer experience

TOP 5 FRAUD INDICATORS (SHAP ANALYSIS)
-------------------------------------
1. account_age_days
   - Newer accounts show significantly higher fraud risk

2. ip_risk_score
   - High-risk IP addresses strongly predict fraudulent activity

3. txn_velocity_24h
   - Transaction bursts within a 24-hour window increase fraud likelihood

4. velocity_burst
   - Sudden spikes in activity (≥3 transactions per hour)

5. risk_score_internal
   - Existing internal risk scoring system remains a strong predictor

KEY BUSINESS INSIGHTS
---------------------
• New accounts (<90 days) show 36–46% fraud rate vs 1–2% for mature accounts
• Transactions with velocity ≥3/hour show 70–85% fraud rate
• High-value transactions ($25k–$50k) show 67–95% fraud rate
• Low device trust score (<0.5) indicates ~84% fraud probability
• Night-time transactions (12 AM–5 AM) show 1.92× higher fraud risk

DELIVERABLES COMPLETED
----------------------
✔ Data cleaning and quality assessment
✔ Feature engineering (8 new features created)
✔ Four ML models trained and evaluated
✔ SHAP explainability analysis implemented
✔ Model saved for deployment (fraud_model_rf.pkl)

PROJECT OUTCOMES
----------------
• Achieved 100% precision, eliminating customer friction from false blocks
• Identified clear fraud patterns for business rule design
• Demonstrated 8.4× lift using velocity-based behavioural features
• Model assessed as ready for production deployment

PROJECT STATUS
--------------
✔ PROJECT SUCCESSFULLY COMPLETED
==============================================================================# novapay-analytics
