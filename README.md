# Jessie Cortes

**AI Systems & Research Engineering | Founder, Goodness Technology | University of Toronto Undergraduate**

Toronto, Canada · [Research & demonstrations](https://goodness-tech.com/) · [Friends Z](https://friendszn.com/) · [Contact](mailto:jessie.cortes@mail.utoronto.ca)

## About

I build and research reliable AI systems, with a focus on machine learning, predictive analytics and time-series forecasting, robotics, and autonomous decision-making. As founder of Goodness Technology and an undergraduate at the University of Toronto, I investigate how intelligent systems can use evidence to forecast outcomes, validate actions and operate within verifiable constraints.

## Selected work — Goodness Technology

| Project | Technical focus | Public material |
| --- | --- | --- |
| **Goodness Memory Engine** | AI memory infrastructure, temporal provenance, inspectability and attribution | [Interactive memory demo](https://goodness-tech.com/demos/memory-engine/) |
| **V-BAM** | Robotics research, belief correction, simulation and ROS 2 map auditing | [Interactive V-BAM simulator](https://goodness-tech.com/demos/vbam/) |
| **Ultra Autonomous Roboto** | Autonomous navigation, reactive pathfinding and kinematic simulation | [Robotics demos & benchmarks](https://goodness-tech.com/demos/robotics/) |
| **CreativeMagic** | Context-driven creative intelligence and AI prototyping | [Interactive CreativeMagic demo](https://cmagic.goodness-tech.com/) |
| **Friends Z** | Human-centered product engineering, privacy-conscious local discovery and community coordination | [System case study](https://goodness-tech.com/case-studies/friends-zone/) · [Product & beta](https://friendszn.com/) |

Research prototypes and simulations are presented as research, not certified production safety systems. Some source repositories are private; the links above lead to public project materials.

## Predictive analytics & forecasting

I develop forecasting and market-intelligence tools that turn temporal signals into interpretable projections. This work spans consumer search interest, social discussion signals and hospitality analytics, with a focus on comparing forecasts against simple baselines rather than treating model outputs as certainty.

| Project | Technical contribution | Repository |
| --- | --- | --- |
| **Google Trends NeuralProphet** | Product-interest forecasting with autoregressive lags and yearly seasonality; 4-, 8- and 13-week horizons, historical holdout MAE, last-observation baseline, CSV ingestion and a FastAPI dashboard. | [Source & demo](https://github.com/jessiecortes/google-trends-neuralprophet) |
| **Reddit Market Forecasting** | Discussion-volume and keyword intelligence, DistilBERT sentiment scoring in optional live mode, evidence-linked topic analysis, and NeuralProphet search-interest forecasts with 8-, 13- and 26-week horizons. | [Source & demo](https://github.com/jessiecortes/reddit-market-forecasting) |
| **Villa Sueño Analytics** | Earlier hospitality analytics prototype exploring NeuralProphet forecasting, exponential smoothing fallback, package performance and Streamlit dashboards. The current uploaded application source is incomplete. | [Project archive](https://github.com/jessiecortes/villa-forecasting-NeuralProphet) |

### Recorded forecasting example

The [bundled Google Trends example](https://github.com/jessiecortes/google-trends-neuralprophet/blob/main/data.json) contains weekly relative search-interest data for **Nike running shoes**, ending in December 2024. Its saved runs compare NeuralProphet's historical holdout against a flat forecast that repeats the last known score.

| Forecast horizon | NeuralProphet MAE | Flat baseline MAE |
| --- | ---: | ---: |
| 4 weeks | 7.2 | 12.0 |
| 8 weeks | 9.0 | 16.2 |
| 13 weeks | 7.8 | 8.7 |

MAE is measured in relative search-interest index points (lower is better); the figures are recorded results for a single historical example, not independently rerun benchmarks, sales forecasts, or evidence of general market-demand prediction. The Reddit synthetic demo validates signal aggregation over 64 fictional posts across two communities; it does not establish live sentiment or forecast accuracy.

## Applied AI coursework — University of Toronto (2024-2025)

[Artificial Intelligence Certificate](https://learn.utoronto.ca/programs-courses/certificates/artificial-intelligence) · School of Continuing Studies

| Selected project | Technical contribution and evidence |
| --- | --- |
| **Breast-cancer classification** | Four-layer LSTM; 96.49% accuracy and 0.958 F1 in the original coursework evaluation (validation data reused). |
| **Breast-cancer reproducibility benchmark** | Later independent baseline: 97.08% held-out accuracy and 0.9975 ROC-AUC using logistic regression, selected by training-fold CV. Educational ML experiment, not clinical validation. |
| **Flower classification** | VGG16 transfer-learning model comparisons; 87.36% highest recorded test accuracy during iterative coursework experiments (test set repeatedly evaluated). |
| **Hotel review intelligence** | BERT/RoBERTa experimentation, random forest regression, topic modeling and a LangChain chatbot; sentiment evaluation limitations documented. |
| **Variational autoencoder & intelligent agents** | Convolutional image reconstruction, 2D latent spaces, probabilistic grid-world agents and a lecture-assistant capstone. |

[Explore the engineering and research portfolio](portfolio/README.md#university-of-toronto-artificial-intelligence-coursework-2024) for more context.

## Technical focus

| Area | Technical capabilities |
| --- | --- |
| **Intelligent systems architecture** | Autonomous agent design, decision validation, modular AI architectures, systems integration and debugging |
| **Algorithm design & computational reasoning** | Hypothesis representation, uncertainty, belief revision, probabilistic reasoning and experimental algorithm development |
| **AI safety, assurance & governance** | Runtime action validation, policy enforcement, independent verification, evidence-grounded decisions, audit trails and safety evaluation |
| **Machine learning & deep learning** | Python, NumPy, scikit-learn, TensorFlow/Keras; classification, regression, CNNs, LSTMs, variational autoencoders, transfer learning and model evaluation |
| **Predictive analytics & time-series forecasting** | NeuralProphet, autoregressive lags, seasonality, multi-horizon forecasting, temporal holdouts, MAE and persistence baselines, search-interest and social-signal analysis |
| **LLM systems & multimodal AI** | Agent orchestration, retrieval, embeddings, NLP, transformer-model integration, speech recognition and computer vision |
| **Autonomous systems & robotics** | ROS 2, navigation, pathfinding, kinematic simulation, belief-state reasoning and risk-aware control |
| **AI memory & data infrastructure** | PostgreSQL, SQL, Supabase, structured and neural memory research, temporal provenance, row-level security and auditability |
| **Software & product engineering** | JavaScript/TypeScript, React, React Native/Expo, APIs, full-stack architecture, deployment and automated testing |
| **Research engineering** | Hypothesis-driven experimentation, prospective protocols, strong baseline comparisons, ablations, negative controls, cross-validation, leakage checks and reproducible benchmarks |

### Interdisciplinary research

I draw on the **humanities, social sciences and natural sciences** — including history and philosophy of science, political theory, digital humanities and scientific methodology — to develop computational hypotheses and investigate questions about knowledge, agency, authority, coordination and technological change.

Current research directions include autonomous scientific discovery, computational epistemology, paradigm change, and verifiable decision architectures. These are experimental research programmes, not claims of established algorithmic novelty or production readiness.

## Research direction

**Validate before acting.**

I am interested in independent verification and evidence-grounded decision-making for autonomous systems. My goal is to translate insights from the humanities, social sciences and natural sciences into testable computational architectures, measure their limitations, and build technology that supports people rather than replacing their agency.

I value reproducible experiments, explicit assumptions, honest reporting of negative results, and clear distinctions between prototypes and validated capabilities.

## Collaboration

I welcome conversations with researchers, engineers, and teams working on AI reliability, machine learning, autonomous systems, and human-centered technology.

[Goodness Technology](https://goodness-tech.com/) · [University email](mailto:jessie.cortes@mail.utoronto.ca)
