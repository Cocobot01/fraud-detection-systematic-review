# Machine Learning and Deep Learning Approaches for Real-Time Fraud Detection in Banking

**A Systematic Review of Model Performance, Explainability, and Operational Constraints**

📄 **[Read the full review (PDF)](systematic_review.pdf)**

COMP616 Research Methods in Computer Science, University of Liverpool (2025/26), Group 8. Supervisor: Dr. Blaine Keetch.

## Summary

We screened studies using PRISMA 2020 and ended up with 19 peer-reviewed papers (2019–2025) plus two industry case studies (Danske Bank, Mastercard UK). The review answers three research questions:

- **RQ1, model performance:** Hybrid ensembles that combine supervised and unsupervised layers did best across the conditions we reviewed. Gradient boosting gave the best balance between detection and false positives.
- **RQ2, operational constraints:** Models that score 97–99% on benchmarks usually reach 75–88% once deployed. We trace the gap to four causes: concept drift, artificial class balancing, temporal data leakage and inference latency.
- **RQ3, explainability:** For regulated banking (GDPR Article 22, EU AI Act), SHAP with tree-based models such as XGBoost is the most practical option. It costs roughly 2–5% in accuracy.

## Authors

Saflan Ali, Shayoba Naz Shaik, Fellah Imthiaz Kader, Vaibhav Lalwani, Amal Alharthi, Harmeetsingh Kalda, Shashidhar Kumar

Department of Computer Science, University of Liverpool

**My contribution (Shashidhar Kumar):** research gaps, future directions (federated learning, GAN-based synthetic data, quantum analytics), the review's limitations, and the discussion section.
