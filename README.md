# Xingjian Sun (孙行健)

Master of Information Technology student at the University of Melbourne (WAM 78/100; expected Jul 2027). I build applied ML retrieval systems and production-oriented full-stack services, with interests in multimodal search, LLM agent workflows, and robust ML.

- 📍 Melbourne, Australia · open to 2027 graduate roles in Australia and China
- 📬 [cdex1200000@gmail.com](mailto:cdex1200000@gmail.com)
- 🎓 University of Melbourne — Master of Information Technology, AI focus (2025–2027)
- 🎓 Beijing University of Technology — B.Eng. Building Environment & Energy (2020–2024; top 5% in major)

## Experience

**Xiaomi · Full-Stack & AI Agent Software Engineering Intern, Supply Chain Systems**  
*13 Jul 2026 – Present*

- Develop and debug supply-chain traceability features across Next.js/React front ends and NestJS APIs, covering company, order, and analytics workflows.
- Assist with API-based Agent integration, data exchange, testing, defect fixes, and release documentation for supply-chain decision workflows.
- Maintain implementation, interface, and Agent-adaptation documentation to support traceability and engineering handoff.

## Selected Projects

| Project | What I built / evaluated | Evidence |
| --- | --- | --- |
| **[Amazon Multimodal Product Retrieval](https://github.com/Sunxj2891/amazon-multimodal-retrieval)** | *10-member course project; I independently implemented the end-to-end prototype.* Multimodal e-commerce retrieval prototype with BGE-M3, SigLIP 2, Qdrant, FastAPI, and Gradio. The reproducible ESCI test run improved NDCG@10 from **0.1364** (BM25) to **0.3921** (dense retrieval) across 100 test queries; development-set RRF tuning is documented separately from test results. | [README](https://github.com/Sunxj2891/amazon-multimodal-retrieval#核心评测结果) |
| **[Robust Cross-Domain NLP](https://github.com/Sunxj2891/Robust-CrossDomain-NLP)** | Evaluated GoEmotions → IMDb domain shift using KS/JSD/FDR feature analysis and out-of-fold residual fusion. Achieved target F1 **0.741** and corrected **18.7%** of high-confidence false positives in the reported evaluation. | [Demo](https://sunxj2891.github.io/Robust-CrossDomain-NLP/) · [Report](https://github.com/Sunxj2891/Robust-CrossDomain-NLP/blob/main/docs/NLP4Health_assignment3.pdf) |
| **[Imbalanced Signal Anomaly Detection](https://github.com/Sunxj2891/Imbalanced-TimeSeries-Anomaly-Detection)** | *3-member group project.* Benchmarked seven classifiers on HTRU2 under 1:10 imbalance, including feature engineering and cost-sensitive / SMOTE trade-off analysis. The reported MLP result reached PR-AUC **0.9240** and F1 **0.8966**. | [Report](https://github.com/Sunxj2891/Imbalanced-TimeSeries-Anomaly-Detection/blob/main/docs/group4_iml_project2_report.pdf) |

## Technical Toolkit

**Machine Learning:** Python, PyTorch, scikit-learn, Transformers, retrieval evaluation  
**Backend & Data:** TypeScript/JavaScript, Node.js, NestJS, Next.js, React, SQL, FastAPI  
**ML Systems:** Qdrant, Docker, vector search, multimodal retrieval, API integration

## Currently Building

- Reliable retrieval evaluation: separating development tuning from held-out test reporting.
- Production-minded AI integrations: tool-calling workflows, API contracts, tests, and operational documentation.

> I value reproducible experiments, transparent evaluation protocols, and claims that can be traced back to code or reports.
