# AI Support Lab

An open-source AI-powered customer support platform and hands-on ML engineering project covering NLP, machine learning, LLM agents, fine-tuning, model evaluation, and MLOps.

**Status:** Product discovery; no application or trained models yet.

## Problem
Support teams face repetitive requests, fragmented knowledge, inconsistent answers and slow onboarding. The fictional product explores how AI can assist support staff and enable customer self-service while keeping humans responsible for uncertain cases.

## Agreed user journeys
1. **Agent assistance:** An operator opens a ticket. The system proposes its category, priority and a draft response grounded in knowledge-base sources. The operator reviews, edits and sends the response. The system records the final response and relevant metrics.
2. **Customer self-service:** A customer asks a question in chat. The system retrieves relevant articles and provides a grounded answer; if evidence is insufficient or escalation rules apply, it transfers the request to a human operator.

## Initial product modules
| Module | Responsibility |
|---|---|
| Ticket intake | Receive and manage support requests |
| AI processing | Classify requests, estimate priority, retrieve evidence and draft answers |
| Knowledge base | Store and retrieve support articles |
| Support interface | Operator workspace and customer chat with escalation |

Later extensions: ML experiment laboratory, model training and evaluation, and educational support with rubric-based homework feedback and human review. These are not part of the initial implementation scope.

## Learning by building
The project targets practical skills relevant to ML Engineer, AI Engineer, LLM Engineer and AI Product Engineer roles. Each lesson adds a product increment, tests, learning notes and interview questions; use one issue and a reviewable pull request per lesson. The learner must understand and verify AI-assisted code.

| Module | Lessons | Planned technologies |
|---|---:|---|
| Python engineering | 5 | Python, uv, typing, Pydantic, pytest, FastAPI |
| Data engineering | 5 | pandas, NumPy, dataset preparation |
| Mathematics and statistics | 5 | Linear algebra, probability, hypothesis testing |
| Classical ML and NLP | 6 | scikit-learn, TF-IDF, classification and error analysis |
| LLM engineering | 5 | Embeddings, RAG, LangChain, LangGraph |
| Model adaptation | 6 | PyTorch, Transformers, fine-tuning, LoRA, PEFT |
| Experiments and evaluation | 4 | MLflow, held-out evaluation, rubric-based feedback |
| MLOps | 4 | FastAPI serving, Docker, CI/CD, monitoring |

Total: 40 practical lessons plus Lesson 00 (discovery). Detailed sequencing and dependencies remain to be defined.

## Current checkpoint
- [x] Agree on the fictional problem and two initial user journeys.
- [x] Agree on four initial product modules.
- [ ] Finalize architecture, detailed curriculum and evaluation protocol.
- [ ] Validate prototype tooling (OpenAI Sites) and compute resources.
- [ ] Implement the Python project foundation.

- [Lesson 00 — Product discovery](https://github.com/yvakolov/ai-support-lab/issues/1)
- [Lesson 01 — Python project foundation and basic service](https://github.com/yvakolov/ai-support-lab/issues/2)

## Evaluation and data policy
Planned support metrics: FRT, AHT, FCR, CSAT, automation rate and escalation rate. ML experiments will use reproducible dataset splits, baselines, quality metrics and error analysis. Clearly distinguish simulated results from real production outcomes. Use synthetic or appropriately licensed data only; never commit secrets, private infrastructure details or real customer/student data. Review model and dataset licenses separately.

## License
MIT for repository code; third-party assets retain their respective licenses.
