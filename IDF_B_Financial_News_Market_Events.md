# Invention Disclosure Format (IDF-B)

## 1. Title of the invention
Graph-Grounded Financial News Market Events NLP Intelligence System for Topic Discovery, Risk Surfacing, and Explainable Search

## 2. Field/Area of invention
Financial technology, natural language processing, and market intelligence analytics.

The invention focuses on processing financial news text with associated market metadata to extract topics, sentiment/risk signals, and interpretable retrieval outputs for analysts.

## 3. Prior patents/publications from literature (summary table)

| S. No | Patent/Publication Title | Year | Summary of Technique | Limitation Addressed by Proposed System |
|---|---|---:|---|---|
| 1 | FinGPT: Open-Source Financial Large Language Models (Liu et al.) | 2023 | Open-source finance LLM framework for financial NLP tasks | Encourages open, adaptable financial NLP stack without proprietary lock-in |
| 2 | A Survey of Large Language Models in Finance (Lee et al.) | 2024 | Survey of FinLLM capabilities and gaps | Supports need for domain-grounded, explainable pipelines |
| 3 | CausalStock: News-Driven Multi-Stock Prediction | 2024 | Temporal causal discovery from news signals | Motivates moving beyond plain sentiment to relation-aware reasoning |
| 4 | Quantifying Semantic Shift in Financial NLP (Sun et al.) | 2025 | Measures semantic drift across regimes | Motivates adaptive/robust treatment of evolving financial language |
| 5 | Financial Misinformation Detection Challenge (Liu et al.) | 2025 | Evaluates LLM reliability in financial misinformation tasks | Motivates source-grounding and traceability of generated insights |
| 6 | XFINBENCH: Financial reasoning benchmark (Zhihan et al.) | 2025 | Benchmarks temporal/numerical reasoning in financial LLM tasks | Motivates separation of qualitative text analysis and numeric market computation |

## 4. Summary and background of the invention (gap/novelty)
Conventional financial NLP pipelines often stop at sentiment or static keyword matching, which can miss contradictory signals and event-level context.

This system integrates:
1. Multi-stage text preprocessing and normalization (cleaning, stopword removal, stemming/lemmatization outputs).
2. Vector-based topic discovery pipeline (TF-IDF, dimensionality reduction, clustering outputs).
3. Event-enriched tabular representation that links headlines with market/context fields (event type, sector, index movement, trading volume, source URL).
4. Explainable interactive ranking/search layer that surfaces why a story was retrieved (token overlap, event/topic alignment, recency, and precision-style score).

## 5. Objective(s) of invention
1. Convert unstructured financial news into structured, analyzable representations for topic/event intelligence.
2. Enable transparent retrieval of market-relevant stories with interpretable ranking logic.
3. Combine text-derived features and available quantitative fields for analyst-friendly exploration.
4. Provide reproducible notebook-to-dashboard workflow using open-source tools.

## 6. Working principle of the invention (brief)
1. Financial headlines/articles are cleaned and normalized into processed text fields.
2. Text is transformed into feature space (TF-IDF/LSA artifacts from notebooks).
3. Clustering outputs are used to organize articles into topic groups.
4. Enriched records (including event, sector, impact, and market metadata) are loaded in the interface.
5. The UI applies filtering and lexical-concept matching, then computes a precision-style score for ranking surfaced stories and provides evidence fields for explainability.

## 7. Description of invention in detail
The repository implements a staged NLP analytics workflow using notebooks and a Streamlit interface layer:
1. Data preprocessing notebooks remove noise and create cleaned/stemmed variants.
2. Topic modeling/clustering notebooks generate artifacts such as cluster assignments and inertia curves for K selection analysis.
3. Enriched CSV datasets include market-event, sentiment, and risk-related columns used by the app for analysis and visualization.
4. The app loads available datasets, normalizes columns safely, builds searchable token fields, and supports:
   - Overview analytics (volume, sentiment mix, topic distribution, risk-related plots)
   - Search and ranking with explicit matching rationale
   - NLP flow walkthrough for interpretability of transformations
   - Reuse of stored visual artifacts from the project

## 8. Technical details of the invention
Implemented technical stack in repository:
1. Python-based notebooks and Streamlit application.
2. Libraries confirmed in project requirements: streamlit, plotly, pandas, numpy.
3. Stored project artifacts include CSV/NPY outputs for clusters, vectors, feature names, and inertia values.
4. Ranking logic in UI combines lexical overlap, topic/event/context matches, and recency into a normalized score.

Important non-hallucination note:
No verified repository evidence was found for a deployed NEFT fraud engine, blockchain transaction ledger, live Kafka stream, Neo4j graph database, or LSTM-based NEFT anomaly model in this codebase. Those should not be claimed as implemented in this IDF version unless separate code/artifacts are provided.

## 9. Operational flow
1. Load enriched financial news dataset and required derived fields.
2. Apply user filters (time/event/source/sentiment/risk, etc.).
3. If no query: surface strongest stories by recency/risk/impact-based scoring.
4. If query exists: normalize query tokens, match across headline/text/topic/event/meta fields, rank by precision-style scoring.
5. Present explainable article cards, charts, and topic/risk views for analyst interpretation.

## 10. Experimental validation results
Grounded statement suitable for filing draft:
1. The repository demonstrates an end-to-end working NLP analysis pipeline and interactive exploration interface over prepared financial-news datasets.
2. It includes saved modeling artifacts (for example inertia and clustering outputs), indicating completed offline experimentation workflow.
3. Precise benchmark metrics (accuracy, latency, false-positive percentages) are not formally documented in the visible repository files and should be inserted only from validated experiment logs.

## 11. Results of the invention
1. The system operationalizes financial-news topic and event analysis into an explainable analyst workflow.
2. It improves transparency of retrieval decisions by exposing token and context-level evidence in UI outputs.
3. It provides reusable artifacts and visual summaries that support market-event exploration and reporting.

## 12. What aspects of the invention need protection
1. End-to-end method for converting financial-news text plus market metadata into explainable topic/event intelligence outputs.
2. Ranking and evidence-generation mechanism for precision-style retrieval over normalized lexical and contextual financial fields.
3. Integration workflow linking notebook-produced NLP artifacts with interactive explainability and analytics interface.
4. Any proprietary taxonomy or mapping rules used for risk/event interpretation and topic labeling.

## Technology Readiness Level (TRL)
Recommended: TRL 4 to TRL 5.

Reason: Components are integrated and validated in a controlled development setting with working software artifacts; full production-grade operational deployment evidence is not shown in the repository artifacts used for this draft.
