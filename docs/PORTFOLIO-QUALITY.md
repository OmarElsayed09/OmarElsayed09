# Portfolio verification and engineering evidence

This page distinguishes **verified automated checks** from untested production claims for the six public AI/ML project repositories.

| Repository | Evidence | Limits |
| --- | --- | --- |
| [ResearchMind AI](https://github.com/OmarElsayed09/ResearchMind-AI) | [Document-scoped retrieval results](https://github.com/OmarElsayed09/ResearchMind-AI/blob/main/benchmarks/lecture-ranking-results.json); [full-library results](https://github.com/OmarElsayed09/ResearchMind-AI/blob/main/benchmarks/lecture-library-results.json); local two-PDF walkthrough documented in README | Small mixed-language lecture fixture, not QASPER or real-paper answer-quality validation; full-library hybrid hit count 10/15 |
| [Omar's Library](https://github.com/OmarElsayed09/omars-library) | [Bilingual lecture evaluation](https://github.com/OmarElsayed09/omars-library/blob/main/evaluation/RESULTS.md); documented scope and citation integration tests | Small corpus, local model errors and incomplete answers remain; qualitative labels are not independent human evaluation |
| [LLM-RAG-Chatbot](https://github.com/OmarElsayed09/LLM-RAG-Chatbot) | [Real-embedding retrieval evaluation](https://github.com/OmarElsayed09/LLM-RAG-Chatbot/actions/runs/45061756395); [real Gradio home-screen capture](https://github.com/OmarElsayed09/LLM-RAG-Chatbot/actions/runs/45061756415); [unit/contract checks](https://github.com/OmarElsayed09/LLM-RAG-Chatbot/actions) | Four synthetic labeled questions reached 100% Hit@1 and 100% Recall@1; **not** a real-document benchmark or generated-answer evaluation |
| [Hotel Booking Prediction](https://github.com/OmarElsayed09/Hotel-Booking-Cancellation-ADR-Prediction) | [FastAPI HTTP smoke tests](https://github.com/OmarElsayed09/Hotel-Booking-Cancellation-ADR-Prediction/actions/runs/45062125372); [model validation tests](https://github.com/OmarElsayed09/Hotel-Booking-Cancellation-ADR-Prediction/actions/runs/45062125378); [actual static UI preview](https://github.com/OmarElsayed09/Hotel-Booking-Cancellation-ADR-Prediction/actions/runs/45061958829) | Historical stored model metrics not independently reproduced here; static UI screenshot is not evidence of working inference |
| [MediRAG](https://github.com/OmarElsayed09/medirag-clinical-assistant) | [Clinical calculator/security-rule tests](https://github.com/OmarElsayed09/medirag-clinical-assistant/actions/runs/45062075967); [actual static frontend preview](https://github.com/OmarElsayed09/medirag-clinical-assistant/actions/runs/45061900543) | No clinician-reviewed validation or real patient-care safety claim; UI no longer preloads unverified metrics |
| [Emergency Response](https://github.com/OmarElsayed09/smart-emergency-incident-response) | [LangGraph fan-out/fan-in integration](https://github.com/OmarElsayed09/smart-emergency-incident-response/actions/runs/45062322296); [structure/simulation checks](https://github.com/OmarElsayed09/smart-emergency-incident-response/actions/runs/45062322305); [real Streamlit home-screen capture](https://github.com/OmarElsayed09/smart-emergency-incident-response/actions/runs/45062008293) | Mock agents confirm graph structure only; no real dispatch, procedure corpus, or end-to-end external-provider validation |

**Important:** A GitHub Actions badge or a screenshot proves only the specific check it records. It does not establish application availability, cloud deployment, security certification, clinical validity, or generalization to new data.

## Review standard

1. Record a commit SHA and dependency versions for every metric.
2. Keep benchmarks tied to labeled data and disclose whether samples are synthetic.
3. Run unit, integration, API, and deployment smoke tests separately.
4. Show real UI captures without fictional outputs.
5. Validate model scores on unseen, appropriate real-world data before presenting them as performance claims.
6. Never publish API keys, patient records, or confidential business documents.

Artifacts attached to GitHub Actions may expire according to repository retention settings. Source test code and evaluation scripts remain in the repositories.
