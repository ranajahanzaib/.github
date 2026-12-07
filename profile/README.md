[![Hire me](https://img.shields.io/badge/Open%20to%20work-work%40withrana.com-brightgreen)](mailto:work@withrana.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-workwithrana-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/workwithrana)




### Senior Full-Stack Engineer | Rust • Go • Python • Node.js • React/Next.js

I build resilient backend systems, AI integrations, and high-performance tooling. My focus is on distributed architecture, zero-downtime database migrations, deterministic auditing, and shipping production-ready AI agents on edge networks like Cloudflare.

> **20+ Certifications** across AWS, Google Cloud, Meta, and Intel  
> **30+ Google Skill Badges** validating applied, hands-on expertise

---

### Stack

- **Languages:** Rust · Go · Python · TypeScript · JavaScript
- **Backend:** Node.js · FastAPI · NATS JetStream · OpenAPI · SCIM/OIDC
- **Frontend:** React · Next.js · Tailwind · D3 · ECharts · MapLibre GL · WebGL2
- **Databases:** PostgreSQL (PostGIS, pgvector, RLS) · SQLite · DuckDB · Cloudflare D1 · KV · Firestore
- **Cloud & Edge:** Cloudflare Workers/R2 · AWS · GCP · Docker
- **Observability:** OpenTelemetry · Tempo
- **AI & ML:** LangGraph · PyTorch · MLX · llama.cpp · LoRA fine-tuning · RAG · LightGBM
- **Testing & QA:** Deterministic replay · fault injection · LLM evaluation · contract testing

---

### Featured Engineering

I've published over **120+ open-source projects**.

- **[zero-downtime-db-migrations](https://github.com/ranajahanzaib/zero-downtime-db-migrations):** Production-grade zero-downtime PostgreSQL schema migrations in Go, with phased rollouts, backfills, and automated verification.
- **[background-job-recovery](https://github.com/ranajahanzaib/background-job-recovery):** Go reference architecture for crash-safe background job recovery using PostgreSQL fencing tokens, a transactional outbox, and NATS JetStream.
- **[usage-based-billing](https://github.com/ranajahanzaib/usage-based-billing):** Go billing engine with exact-decimal math, proration, graduated tiers, and a PostgreSQL schema.
- **[ai-agent-permission-enforcer](https://github.com/ranajahanzaib/ai-agent-permission-enforcer):** Rust-based trusted authorization gateway and Cedar policy engine for securing AI agent tool calls.
- **[WaiChat](https://github.com/ranajahanzaib/waichat):** Fully open-source AI chat platform running entirely on the edge using Cloudflare Workers, D1, and Workers AI.
- **[rico](https://github.com/ranajahanzaib/rico):** High-performance Rust CLI for bulk image conversion and background removal. Runs in CI, processing thousands of assets for production environments.

---

### Professional Experience

- **Independent Full-Stack Engineer** _(Dec 2023 - Present)_
  - Designed and shipped production backend systems including crash-safe background job recovery, usage-based billing engines, and SCIM/OIDC multi-tenant provisioning.
  - Shipped local LLM fine-tuning pipelines on Apple Silicon and built agent authorization architectures.
  - Delivered 60+ full-stack web applications and storefronts across client and self-initiated builds.
- **Lead Frontend Engineer @ Züs (0Chain)** _(Mar 2022 - Sep 2023)_
  - Set technical direction for 30+ engineers across 6 blockchain products.
  - Raised 1,500+ PRs (7x the next highest contributor) and coordinated cross-platform releases (Web, iOS, Android, macOS, Windows).
- **Lead Software Engineer @ LMS Company** _(Jun 2021 - Aug 2021)_
  - Led performance optimization on a legacy e-learning platform, optimizing SQL to cut latency.
- **Full Stack Engineer @ IoT Tracking Solutions** _(Apr 2021 - Jun 2021)_
  - Worked on real-time location tracking systems (Go, PostgreSQL, React) for construction sites handling live GPS and Link Labs hardware telemetry.

---

### Full Project Index

<details>
<summary><b>120+ Systems, Backend, & AI Projects (Open Source)</b></summary>
<br>

<details>
<summary><b>AI Agents & Business Automation</b> · 8</summary>
<br>

- **[business-operations-agent](https://github.com/ranajahanzaib/business-operations-agent):** Python, local-first AI business operations reference system with LangGraph, human approvals, and SQLite verification.
- **[ecommerce-support-automation](https://github.com/ranajahanzaib/ecommerce-support-automation):** Python, policy-grounded ecommerce support ticket investigation and human-in-the-loop refund automation.
- **[ai-agent-permission-enforcer](https://github.com/ranajahanzaib/ai-agent-permission-enforcer):** Rust, trusted authorization gateway and Cedar policy engine for AI agent tool calls.
- **[agent-egress-firewall](https://github.com/ranajahanzaib/agent-egress-firewall):** Go, self-hosted egress security proxy for AI agents and LLM applications. Intercepts outbound traffic to detect, redact, or block sensitive data and API credentials using local GLiNER ONNX inference.
- **[ai-workflow-cost-analyzer](https://github.com/ranajahanzaib/ai-workflow-cost-analyzer):** Python, local economics engine to measure the true cost of verified AI workflow outcomes, retries, and human labor.
- **[multi-tenant-rag](https://github.com/ranajahanzaib/multi-tenant-rag):** Python, production reference for multi-tenant, permission-aware RAG using PostgreSQL row-level security, FastAPI, and React.
- **[workers-aide](https://github.com/ranajahanzaib/workers-aide):** Open-source business AI agents powered by Cloudflare. Deploy to your own free Cloudflare account, configure your business, and automate customer interactions.
- **[WaiChat](https://github.com/ranajahanzaib/waichat):** Fully open-source AI chat platform running entirely on the edge using Cloudflare Workers, D1, and Workers AI.

</details>

<details>
<summary><b>Local LLM Fine-Tuning & Inference</b> · 3</summary>
<br>

- **[llm-finetuning-and-serving](https://github.com/ranajahanzaib/llm-finetuning-and-serving):** Python, local workbench for fine-tuning, evaluating, and serving LLMs on Apple Silicon with MLX-LM and FastAPI.
- **[llm-feedback-finetuning-pipeline](https://github.com/ranajahanzaib/llm-feedback-finetuning-pipeline):** Python, local-first pipeline that turns business feedback and corrections into specialized MLX models on Apple Silicon, with traceable datasets, LoRA fine-tuning, and regression gating.
- **[kv-cache-quality-benchmark](https://github.com/ranajahanzaib/kv-cache-quality-benchmark):** Python, local benchmark harness and dashboard for evaluating KV-cache compression in llama.cpp.

</details>

<details>
<summary><b>AI Agent & LLM Evaluation</b> · 9</summary>
<br>

- **[agent-tool-response-fault-tester](https://github.com/ranajahanzaib/agent-tool-response-fault-tester):** Python, local-first tool for testing how AI agents handle faulty tool responses through scripted and Ollama replays.
- **[agent-tool-selection-tester](https://github.com/ranajahanzaib/agent-tool-selection-tester):** Python, evaluates how reliably language models select and use tools as names, descriptions, schemas, and ordering change.
- **[finetuning-regression-tester](https://github.com/ranajahanzaib/finetuning-regression-tester):** Python, evaluates fine-tuned language models for task gains and behavioral regressions with paired tests.
- **[llm-chat-template-compatibility](https://github.com/ranajahanzaib/llm-chat-template-compatibility):** Python, investigates chat template, tokenization, and inference differences across local LLM runtimes.
- **[llm-fallback-compatibility-tester](https://github.com/ranajahanzaib/llm-fallback-compatibility-tester):** Rust, automated contract testing to ensure LLM provider failover preserves application behavior and safety.
- **[longcontext-eval](https://github.com/ranajahanzaib/longcontext-eval):** TypeScript, scientific benchmarking platform for evaluating how LLMs retain, track, and reason over long human-AI conversations beyond the context window, with 16 context strategies, interactive visual observatories, and prefix-boundary contamination controls.
- **[ai-refusal-map](https://github.com/ranajahanzaib/ai-refusal-map):** TypeScript, research instrument and interactive observatory for mapping AI assistant refusal, compliance, and boundary behaviors with a multi-dimensional taxonomy, FastAPI analytics, and WildChat ingestion.
- **[interaction-cost](https://github.com/ranajahanzaib/interaction-cost):** Python, transparent feature-extraction pipeline for predicting human-AI conversation length and follow-up likelihood from initial requests, with FastAPI, DuckDB, and Next.js.
- **[long-context-literature-eval](https://github.com/ranajahanzaib/long-context-literature-eval):** Rust, open research platform for measuring how language models retrieve, connect, and substantiate claims across long literary works (PG-19).

</details>

<details>
<summary><b>Machine Learning & Data Science</b> · 6</summary>
<br>

- **[retail-demand-forecasting](https://github.com/ranajahanzaib/retail-demand-forecasting):** Python, production-grade retail demand forecasting and model reliability laboratory with FastAPI and React. Covers LightGBM, time-series modeling, and backtesting.
- **[marketplace-learning-to-rank](https://github.com/ranajahanzaib/marketplace-learning-to-rank):** Python, local learning-to-rank lab comparing rules, semantic search, and LightGBM LambdaMART on two-sided marketplace discovery.
- **[industrial-visual-defect-detection](https://github.com/ranajahanzaib/industrial-visual-defect-detection):** Python, unsupervised visual defect detection and inspection workbench for industrial QA/QC, built with PyTorch and FastAPI.
- **[cross-runtime-inference-tester](https://github.com/ranajahanzaib/cross-runtime-inference-tester):** Python, verifies ML inference parity, numerical drift, and latency across Python and browser ONNX runtimes.
- **[grid-disturbance-analysis](https://github.com/ranajahanzaib/grid-disturbance-analysis):** Python, production-grade signal processing and machine-learning engine for synchrophasor disturbance analysis, forced oscillation discrimination, modal damping estimation, and grid disturbance diagnostics, built with PyTorch and SciPy.
- **[bikesharing-demand-forecast](https://github.com/ranajahanzaib/bikesharing-demand-forecast):** Python, high-performance bicycle demand forecasting engine with strict rolling-origin validation, Rust inference, and a geospatial Next.js research workbench.

</details>

<details>
<summary><b>Payments, Billing & Blockchain QA</b> · 8</summary>
<br>

- **[usage-based-billing](https://github.com/ranajahanzaib/usage-based-billing):** Go, exact-decimal usage-based billing engine with proration, graduated tiers, storage accrual, and a PostgreSQL schema.
- **[payment-reconciliation](https://github.com/ranajahanzaib/payment-reconciliation):** Go, account-scoped payment reconciliation with provider snapshot simulation, deterministic mismatch detection, and JSON/CSV/HTML reporting.
- **[invoice-discrepancy-detector](https://github.com/ranajahanzaib/invoice-discrepancy-detector):** Python, local-first invoice reconciliation and discrepancy detection tool with deterministic matching.
- **[bitcoin-rbf-settlement-qa](https://github.com/ranajahanzaib/bitcoin-rbf-settlement-qa):** Local Go QA framework for Bitcoin merchant settlement. Tests real RBF replacements, confirmations, and chain reorganizations on Bitcoin Core regtest.
- **[ledger-to-chain-reconciler](https://github.com/ranajahanzaib/ledger-to-chain-reconciler):** Read-only Go CLI that reconciles deposit ledgers with ERC-20 transfers, detects discrepancies, and generates evidence-backed audit reports.
- **[indexer-replay-oracle](https://github.com/ranajahanzaib/indexer-replay-oracle):** Deterministic replay testing for blockchain event consumers, covering duplicate delivery, crash recovery, and SQLite/PostgreSQL state comparison.
- **[event-abi-guard](https://github.com/ranajahanzaib/event-abi-guard):** Offline Rust CLI that checks smart contract event ABI changes against declared consumer expectations. Detects signature and indexed-layout breaks, with JSON, Markdown, and GitHub Actions reports.
- **[ethereum-mempool-fee-estimator](https://github.com/ranajahanzaib/ethereum-mempool-fee-estimator):** Python, Ethereum transaction inclusion research platform with Flashbots Mempool Dumpster ingestion, Polars/Parquet normalization, an exact EIP-1559 fee eligibility API in Rust, and a Next.js observatory.

</details>

<details>
<summary><b>Distributed Systems & SaaS Backend</b> · 10</summary>
<br>

- **[background-job-recovery](https://github.com/ranajahanzaib/background-job-recovery):** Go reference architecture for crash-safe background job recovery using PostgreSQL fencing tokens, a transactional outbox, and NATS JetStream.
- **[distributed-request-debugger](https://github.com/ranajahanzaib/distributed-request-debugger):** Go, distributed request debugging and latency root-cause analysis with OpenTelemetry and Tempo.
- **[enterprise-user-provisioning](https://github.com/ranajahanzaib/enterprise-user-provisioning):** Go, multi-tenant SCIM v2 user provisioning and OIDC authentication service built on PostgreSQL.
- **[customer-data-export](https://github.com/ranajahanzaib/customer-data-export):** Go, tenant-scoped customer data export service with PostgreSQL job queuing, S3 storage, and offline archive verification.
- **[server-uptime-checker](https://github.com/ranajahanzaib/server-uptime-checker):** Rust, service to monitor server uptime by periodically checking a list of servers, logging their status, and sending alerts when downtime is detected.
- **[global-network-latency](https://github.com/ranajahanzaib/global-network-latency):** Go, research observatory for global Internet latency, anomaly detection, and routing changes using Next.js, Go, Rust, and DuckDB.
- **[firebase-roles-cli](https://github.com/ranajahanzaib/firebase-roles-cli):** Go, standalone CLI tool to assign Firebase custom roles to users via service account key.
- **[firestore-push](https://github.com/ranajahanzaib/firestore-push):** JavaScript, bulk import of JSON into Cloud Firestore.
- **[firestore-sync](https://github.com/ranajahanzaib/firestore-sync):** JavaScript, Firebase Cloud Function for automatically importing data into Firestore based on Storage events.
- **[firestore-sync-articles](https://github.com/ranajahanzaib/firestore-sync-articles):** JavaScript, automatically imports articles into Cloud Firestore on file upload.

</details>

<details>
<summary><b>PostgreSQL & Database Reliability</b> · 4</summary>
<br>

- **[zero-downtime-db-migrations](https://github.com/ranajahanzaib/zero-downtime-db-migrations):** Go, production-grade zero-downtime PostgreSQL schema migrations with phased rollouts, backfills, and verification.
- **[postgres-performance-analyzer](https://github.com/ranajahanzaib/postgres-performance-analyzer):** Rust, evidence-backed PostgreSQL performance investigations. Inspects query statistics, diagnoses EXPLAIN plans, tracks lock contention, and compares workload regressions.
- **[postgres-concurrency-tester](https://github.com/ranajahanzaib/postgres-concurrency-tester):** Rust, controlled PostgreSQL concurrency experiments to detect contention, lock waits, and pool starvation before production.
- **[postgres-backup-restore-checker](https://github.com/ranajahanzaib/postgres-backup-restore-checker):** Rust CLI that tests and validates PostgreSQL logical dumps inside disposable Docker containers.

</details>

<details>
<summary><b>Cloudflare & Backend Reliability Tooling</b> · 6</summary>
<br>

- **[d1-preflight](https://github.com/ranajahanzaib/d1-preflight):** Offline Rust CLI that analyzes Cloudflare D1 migrations against disposable SQLite snapshots. Detects schema risks, data loss, integrity failures, and query plan regressions.
- **[cf-quota-lab](https://github.com/ranajahanzaib/cf-quota-lab):** Tests Cloudflare Workers resource budgets before production. Runs representative local workloads, measures D1 and KV usage, projects consumption, and tests dependency failures with deterministic fault injection. No Cloudflare credentials needed.
- **[tenant-fence](https://github.com/ranajahanzaib/tenant-fence):** Tests tenant isolation in multi-tenant APIs using verified fixtures, safe mutation checks, and reproducible reports.
- **[api-backward-compatibility-tester](https://github.com/ranajahanzaib/api-backward-compatibility-tester):** Rust, catches breaking API changes before production with OpenAPI contract diffing and scenario replay.
- **[firestore-listener-ledger](https://github.com/ranajahanzaib/firestore-listener-ledger):** Local-first Firestore listener profiler. Analyzes subscription behavior and estimates read usage with explicit assumptions.
- **[rico](https://github.com/ranajahanzaib/rico):** High-performance Rust CLI for bulk image conversion and background removal. Runs in CI, processing thousands of assets for production environments.

</details>

<details>
<summary><b>Security & Infrastructure Auditing</b> · 4</summary>
<br>

- **[security-assessment-coverage-reporter](https://github.com/ranajahanzaib/security-assessment-coverage-reporter):** Offline Rust CLI for auditing security assessment coverage from Nmap, OWASP ZAP, and Nuclei artifacts.
- **[webhook-security-tester](https://github.com/ranajahanzaib/webhook-security-tester):** Rust, local conformance testing for webhook signature validation, replay protection, and duplicate processing.
- **[network-exposure-policy-checker](https://github.com/ranajahanzaib/network-exposure-policy-checker):** Rust CLI that compares Docker Compose network exposure policies with configuration and TCP probe evidence.
- **[ai-media-provenance-checker](https://github.com/ranajahanzaib/ai-media-provenance-checker):** Rust CLI that checks whether embedded C2PA Content Credentials survive image processing. Runs the same JPEG/PNG pipeline as an unsigned raw branch and a provenance-aware reissue branch, then validates each output and its parent ingredient with the official C2PA SDK. Gives CI-ready evidence of where credentials get dropped.

</details>

<details>
<summary><b>Scientific Data & Simulation Audits</b> · 13</summary>
<br>

- **[conservation-ci](https://github.com/ranajahanzaib/conservation-ci):** Audits physics simulation trajectories against declared conservation laws. Local Rust CLI, API, and React dashboard with CI-ready reports.
- **[crater-seam](https://github.com/ranajahanzaib/crater-seam):** Audits and visualizes coordinate convention issues in planetary datasets. Rust CLI and local web app for Parquet/CSV, normalization, importer simulations, and regression checks.
- **[marsquake-mapcheck](https://github.com/ranajahanzaib/marsquake-mapcheck):** Provenance-aware audit of placeholder coordinates in NASA InSight's Marsquake catalog, with interactive maps comparing naive plotting to audited locations.
- **[transit-shortcut](https://github.com/ranajahanzaib/transit-shortcut):** Audits dataset shortcuts in exoplanet transit classification with reproducible metadata and raw-photometry baselines.
- **[reaction-variance](https://github.com/ranajahanzaib/reaction-variance):** Explores how reported yields vary across matched published C-N coupling experiments, with transparent comparisons of recorded conditions.
- **[particle-trace](https://github.com/ranajahanzaib/particle-trace):** Python, end-to-end investigation tool for tracing an individual particle through a simulated detector, built for high-energy physics and collider ML workflows.
- **[fireball-observatory](https://github.com/ranajahanzaib/fireball-observatory):** Rust, visual meteor observation analysis platform exploring 3.7M+ meteor trajectories and fireballs from the Global Meteor Network, running on Cloudflare Workers with ECharts.
- **[scientific-volume-viewer](https://github.com/ranajahanzaib/scientific-volume-viewer):** Python, inspects scientific Zarr datasets with an interactive WebGL2 3D viewer, chunk reads, slice previews, and access telemetry, backed by FastAPI.
- **[lunar-atlas](https://github.com/ranajahanzaib/lunar-atlas):** TypeScript, planetary geochemical exploration platform connecting Lunar Prospector orbital remote sensing with Apollo, Luna, and Chang'e returned sample petrology.
- **[lunar-geochem-lab](https://github.com/ranajahanzaib/lunar-geochem-lab):** Python, local-first lunar geochemistry workbench for exploring Astromat sample data with DuckDB, provenance-aware analysis, and interactive visualizations.
- **[plasma-flux-explorer](https://github.com/ranajahanzaib/plasma-flux-explorer):** Python, local-first scientific workstation for exploring tokamak equilibria, diagnostics, magnetic geometry, and model predictions.
- **[plasma-shot-inspector](https://github.com/ranajahanzaib/plasma-shot-inspector):** Python, transparent quality auditing and interactive inspection for public FAIR-MAST tokamak data.
- **[cross-machine-plasma-transfer](https://github.com/ranajahanzaib/cross-machine-plasma-transfer):** Python, scientific workbench for analyzing domain shift and transfer learning in magnetic equilibrium reconstruction between DIII-D and MAST tokamaks.

</details>

<details>
<summary><b>Genomics & Bioinformatics</b> · 6</summary>
<br>

- **[genomic-ai-benchmark](https://github.com/ranajahanzaib/genomic-ai-benchmark):** Python, reproducible research demo for evaluating genomic foundation models, sequence baselines, biological generalization, and potential data leakage.
- **[genome-quality-inspector](https://github.com/ranajahanzaib/genome-quality-inspector):** Python, fast, local-first nucleotide sequence quality auditing for FASTA and FASTQ datasets.
- **[genome-assembly-studio](https://github.com/ranajahanzaib/genome-assembly-studio):** Python & Rust, explore, evaluate, and benchmark genome assemblies with interactive Circos, dot plots, and quality metrics built on D3.
- **[comparative-genome-observatory](https://github.com/ranajahanzaib/comparative-genome-observatory):** Python, local comparative genomics workbench for exploring alignment evidence (PAF), inspecting genomic intervals, and visualizing chromosome-scale relationships.
- **[gene-content-atlas](https://github.com/ranajahanzaib/gene-content-atlas):** Python, local comparative genomics workspace for exploring gene family presence, strain similarity, and pangenome statistics, with optional RefSeq and Panaroo workflows.
- **[microbial-ecology-map](https://github.com/ranajahanzaib/microbial-ecology-map):** Python, map-first atlas for exploring public environmental microbiome records, with MGnify ingestion, provenance-aware analysis, and an interactive global map.

</details>

<details>
<summary><b>Geospatial & Earth Observation</b> · 20</summary>
<br>

- **[satellite-infrastructure-change-ledger](https://github.com/ranajahanzaib/satellite-infrastructure-change-ledger):** Go & Python, open-source geospatial platform for monitoring, detecting, documenting, and verifying physical infrastructure changes from multi-temporal satellite imagery, with PostGIS.
- **[flood-impact-assessment](https://github.com/ranajahanzaib/flood-impact-assessment):** Python, multi-sensor satellite Earth observation platform to reconstruct, measure, and document flood extent and infrastructure impact, using PyTorch, GDAL, and Copernicus data.
- **[urban-infrastructure-auditor](https://github.com/ranajahanzaib/urban-infrastructure-auditor):** Go & Python, street-level infrastructure intelligence platform combining computer vision embeddings (SigLIP 2 and DINOv2), PostGIS spatial analysis, pgvector similarity search, and human-in-the-loop verification.
- **[maritime-anomaly-detection](https://github.com/ranajahanzaib/maritime-anomaly-detection):** Python, trajectory intelligence and anomaly detection platform for AIS maritime data. Features kinematic feature extraction, temporal deep sequence models (PyTorch TCN), DuckDB analytics, and MapLibre GL.
- **[river-quality-atlas](https://github.com/ranajahanzaib/river-quality-atlas):** JavaScript, open-source research atlas for exploring river water quality alongside streamflow.
- **[hydro-event-lab](https://github.com/ranajahanzaib/hydro-event-lab):** TypeScript, comparative hydrological research engine for rainfall-runoff event segmentation, baseflow separation, and similarity discovery using Caravan datasets.
- **[la-mobility-atlas](https://github.com/ranajahanzaib/la-mobility-atlas):** TypeScript, scientific geospatial exploration platform for synthetic urban mobility and vehicle trajectory dynamics across metropolitan Los Angeles.
- **[railway-intel](https://github.com/ranajahanzaib/railway-intel):** TypeScript, historical railway reliability intelligence and analytics platform for Deutsche Bahn network performance, powered by DuckDB, dbt, FastAPI, and Next.js.
- **[traffic-conflicts](https://github.com/ranajahanzaib/traffic-conflicts):** Go, high-performance atlas and analytics platform for autonomous driving traffic conflicts, PET safety surrogate metrics, and trajectory interaction benchmarks.
- **[bike-network](https://github.com/ranajahanzaib/bike-network):** Python, spatiotemporal observatory and research platform for urban bike-sharing networks with DuckDB, FastAPI, deck.gl, and Next.js.
- **[bikesharing-infra-analysis](https://github.com/ranajahanzaib/bikesharing-infra-analysis):** Python, full-stack mobility research platform combining a Next.js interactive atlas, Go REST API, Rust topology engines, and Python data pipelines.
- **[citywatch](https://github.com/ranajahanzaib/citywatch):** TypeScript, real-time urban anomaly detection and geospatial event discovery using H3 and LISA statistics.
- **[parking-lot-heat-exposure](https://github.com/ranajahanzaib/parking-lot-heat-exposure):** JavaScript, geospatial research platform analyzing 140K+ mapped surface parking lots, Landsat 9 thermal heat exposure, USFS tree canopy deficits, and Sentinel-2 vegetation across 15 U.S. cities with FastAPI, DuckDB, and Next.js/MapLibre.
- **[satellite-parking-segmentation](https://github.com/ranajahanzaib/satellite-parking-segmentation):** Python, reproducible Earth observation benchmark for parking lot segmentation featuring a Next.js dashboard, FastAPI, PyTorch multispectral models, and georeferenced raster inference.
- **[coastal-port-weather-intel](https://github.com/ranajahanzaib/coastal-port-weather-intel):** TypeScript, historical coastal-environment research workspace evaluating daily ERA5 marine/weather and ECMWF forecast thresholds across 16 Sri Lankan fishing harbours.
- **[sri-lanka-harbour-wave-climatology](https://github.com/ranajahanzaib/sri-lanka-harbour-wave-climatology):** TypeScript, scientific wave atlas for Sri Lanka's coastal harbours, combining an interactive Next.js geospatial explorer, Python/Polars/DuckDB data pipeline, and read-only Rust/Axum Parquet API.
- **[wave-forecast-revision-tracker](https://github.com/ranajahanzaib/wave-forecast-revision-tracker):** TypeScript, marine forecast revision research workspace for reconstructing dated wave forecast snapshots, measuring revision stability, and exploring Sri Lankan harbour archives.
- **[satellite-ship-awake-detection](https://github.com/ranajahanzaib/satellite-ship-awake-detection):** TypeScript, local research workspace for inspecting Sentinel-1 SAR ship-wake annotations and evaluating vessel motion direction vs. wake geometry.
- **[fine-grained-ship-recognition](https://github.com/ranajahanzaib/fine-grained-ship-recognition):** Python, research platform for fine-grained vessel recognition from Gaofen-3 SAR imagery (FUSAR-Ship), combining leakage-aware splits, PyTorch/ONNX training, Rust inference, and a Next.js analysis interface.
- **[european-building-decarbonisation-map](https://github.com/ranajahanzaib/european-building-decarbonisation-map):** JavaScript, geospatial research atlas and high-performance API mapping European building stock energy demand and decarbonisation evidence across PLANtoACT pilot regions and JRC DBSM benchmarks.

</details>

<details>
<summary><b>Market Intelligence & Network Analytics</b> · 16</summary>
<br>

- **[steam-publisher-observatory](https://github.com/LaymanMax/steam-publisher-observatory):** Go, market intelligence and portfolio concentration analytics for video game publishers on Steam.
- **[steam-developer-graph](https://github.com/LaymanMax/steam-developer-graph):** Rust, interactive network intelligence and entity resolution platform mapping business relationships across Steam developers, publishers, and games.
- **[steam-cohort-bench](https://github.com/LaymanMax/steam-cohort-bench):** Go, distribution-based market intelligence and cohort benchmarking for Steam games using DuckDB, Parquet, Go, and React.
- **[steam-storefront-linter](https://github.com/LaymanMax/steam-storefront-linter):** Rust, deterministic Steam store listing completeness auditor and descriptive peer benchmarking tool for indie game developers.
- **[steam-localization-atlas](https://github.com/LaymanMax/steam-localization-atlas):** Go, research workstation analyzing text and voice audio localization gaps across Steam games using Go, DuckDB, and React.
- **[venture-graph](https://github.com/ranajahanzaib/venture-graph):** Rust, explore investor co-investment networks with interactive graph analysis, source-aware data, and a Rust API.
- **[hyperliquid-liquidation-history](https://github.com/ranajahanzaib/hyperliquid-liquidation-history):** TypeScript, local-first research workstation for investigating Hyperliquid and HIP-3 forced liquidations against 1m candles and sampled order-book depth, built with Next.js, Rust (Axum, Polars), and Python/DuckDB on Hydromancer Reservoir.
- **[hyperliquid-market-depth-analyzer](https://github.com/ranajahanzaib/hyperliquid-market-depth-analyzer):** TypeScript, historical order-book depth analyzer, liquidity heatmap, and deterministic slippage simulator for Hyperliquid perpetual markets (Rust, Axum, DuckDB, Next.js).
- **[crypto-liquidation-risk-model](https://github.com/ranajahanzaib/crypto-liquidation-risk-model):** TypeScript, historical liquidation-risk research pipeline and terminal for Hyperliquid perpetual markets, built with Rust, Python, DuckDB, and Next.js.
- **[hyperliquid-execution-performance](https://github.com/ranajahanzaib/hyperliquid-execution-performance):** Rust, historical transaction cost analysis (TCA) for Hyperliquid perpetual TWAP executions, built with Rust, DuckDB, Polars, Axum, and Next.js.
- **[hyperliquid-large-trade-price-impact](https://github.com/ranajahanzaib/hyperliquid-large-trade-price-impact):** TypeScript, read-only research platform for studying large Hyperliquid perpetual-market trade price impact using DuckDB event studies, a Rust/Axum coverage API, and a Next.js dashboard.
- **[hyperliquid-portfolio-stress-tester](https://github.com/ranajahanzaib/hyperliquid-portfolio-stress-tester):** TypeScript, local Hyperliquid perpetuals portfolio stress tester and historical exposure explorer powered by Rust, DuckDB, Parquet, and Next.js.
- **[hyperliquid-prediction-market-accuracy](https://github.com/ranajahanzaib/hyperliquid-prediction-market-accuracy):** TypeScript, auditable calibration research for Hyperliquid HIP-4 prediction markets, with a Python/DuckDB pipeline, read-only Rust/Axum API, and Next.js dashboard.
- **[hyperliquid-crash-event-reconstruction](https://github.com/ranajahanzaib/hyperliquid-crash-event-reconstruction):** Rust, offline forensic reconstruction of Hyperliquid perpetual markets during the October 10, 2025 crash, featuring a Rust/Polars/DuckDB pipeline, read-only Axum API, and interactive Next.js replay and liquidation dashboard.
- **[hyperliquid-market-volatility](https://github.com/ranajahanzaib/hyperliquid-market-volatility):** TypeScript, historical market volatility research workspace for Hyperliquid 1m candles, with a Python/Polars/DuckDB pipeline, Rust Axum API, and Next.js + D3 dashboard.
- **[hyperliquid-market-price-divergence](https://github.com/ranajahanzaib/hyperliquid-market-price-divergence):** TypeScript, historical market microstructure research platform comparing Hyperliquid spot and perpetual markets using Rust + Polars ingestion, a Go REST API, and a Next.js + ECharts dashboard.

</details>

<details>
<summary><b>Urban, Civic & Labour Market Intelligence</b> · 9</summary>
<br>

- **[informal-work-atlas](https://github.com/ranajahanzaib/informal-work-atlas):** TypeScript, independent international labour-market observatory exploring official ILOSTAT data, informal work, and global employment patterns with strict statistical provenance.
- **[job-risk-atlas](https://github.com/ranajahanzaib/job-risk-atlas):** TypeScript, evidence-led atlas for exploring official BLS occupational requirements and fatal work injury data, with source provenance and transparent data availability.
- **[career-transition-map](https://github.com/ranajahanzaib/career-transition-map):** TypeScript, open-source labor-market research platform mapping occupational profiles and observed career transitions with transparent data provenance and methodology.
- **[municipal-resolution-intel](https://github.com/ranajahanzaib/municipal-resolution-intel):** Python, systematic intelligence and text-analysis engine for civic 311 resolution descriptions. Uncovers municipal response patterns, boilerplate templates, and semantic clusters.
- **[property-level-maintenance-intel](https://github.com/ranajahanzaib/property-level-maintenance-intel):** Python, open-source NYC building maintenance intelligence platform linking 311 complaints, HPD violations, and parcel-level analytics.
- **[crime-data-revision-observatory](https://github.com/ranajahanzaib/crime-data-revision-observatory):** Rust, temporal data intelligence engine monitoring the evolution, reclassification, and disappearance of public records over time. Built with Rust, DuckDB, Apache Parquet, and Next.js.
- **[crime-taxonomy](https://github.com/ranajahanzaib/crime-taxonomy):** TypeScript, interactive atlas and taxonomy engine for municipal and federal crime classification systems.
- **[permit-data-quality-engine](https://github.com/ranajahanzaib/permit-data-quality-engine):** Go, operational data quality workbench for municipal building permits with Go ingestion, Rust validation/scoring, PostGIS, and Next.js.
- **[construction-scope-normalizer](https://github.com/ranajahanzaib/construction-scope-normalizer):** Python, normalizes municipal construction permit descriptions into a versioned taxonomy and evaluates cross-city model generalization.

</details>

<details>
<summary><b>Energy, Climate & Decarbonisation</b> · 3</summary>
<br>

- **[carbon-aware-data-center-workload-scheduler](https://github.com/ranajahanzaib/carbon-aware-data-center-workload-scheduler):** TypeScript, spatio-temporal workload scheduling for carbon and water footprint reduction in distributed data centers.
- **[hourly-renewable-energy-matcher](https://github.com/ranajahanzaib/hourly-renewable-energy-matcher):** Python, high-performance 24/7 carbon-free energy matching, battery dispatch simulation, and clean procurement optimization powered by Rust, Python/FastAPI, and Next.js.
- **[electricity-lifecycle-impact-observatory](https://github.com/ranajahanzaib/electricity-lifecycle-impact-observatory):** TypeScript, hourly life-cycle carbon intensity observatory and analytical engine for European electricity grids (AT, CH, DE, FR, IT).

</details>

<details>
<summary><b>Books, Literature & Research Intelligence</b> · 6</summary>
<br>

- **[evidence-graph](https://github.com/ranajahanzaib/evidence-graph):** TypeScript, scientific literature and citation graph explorer powered by OpenAlex, Next.js, Rust (Axum), and a reproducible metadata acquisition and Parquet pipeline.
- **[research-pulse](https://github.com/ranajahanzaib/research-pulse):** Python, exploratory research intelligence interface with OpenAlex pipeline with deck.gl, D3, ECharts, and verifiable data provenance.
- **[historical-book-search](https://github.com/ranajahanzaib/historical-book-search):** TypeScript, full-text search and source reader for PG-19 historical books, built with Next.js, SQLite FTS5, and Python.
- **[literary-word-evolution](https://github.com/ranajahanzaib/literary-word-evolution):** TypeScript, digital humanities research app for studying corpus-observed word frequency, semantic drift, and historical passage evidence across PG-19 literary texts. Built with Next.js, Go, Rust, and Python.
- **[book-interest-trend-monitor](https://github.com/ranajahanzaib/book-interest-trend-monitor):** Go, open-source research dashboard for exploring Open Library's monthly ratings and reading-log dumps, built with Go, Chi, DuckDB, and React.
- **[translated-edition-linker](https://github.com/ranajahanzaib/translated-edition-linker):** TypeScript, open research prototype for exploring bibliographic records, source-linked editions, translator-credit candidates, and translation lineage from Open Library.

</details>


</details>

<details>
<summary><b>65 Live Web Projects</b></summary>
<br>

React, Next.js, TypeScript, and Tailwind, deployed on Cloudflare Workers.

### Landing Pages & Brand Websites (51)

**Beauty, Cosmetics & Fragrance (17)**

- [Vesper Botanicals](https://vesper-botanicals-cosmetics.work.withrana.com)
- [Pigment Proof Lipsticks](https://pigment-proof-lipsticks.work.withrana.com)
- [Rouge Archive Lipsticks](https://rouge-archive-lipsticks.work.withrana.com)
- [Material Labs](https://material-laboratory-cosmetics.work.withrana.com)
- [Blue Otherwise](https://blue-otherwise-cosmetics.work.withrana.com)
- [Scent Atlas Perfume](https://scent-atlas-perfume.work.withrana.com)
- [Still Hour Perfume](https://still-hour-perfume.work.withrana.com)
- [Aurel Cosmetics](https://aurel-cosmetics.work.withrana.com)
- [SoftMatter Cosmetics](https://soft-matter-cosmetics.work.withrana.com)
- [Verdant Labs](https://verdant-laboratory-cosmetics.work.withrana.com)
- [Aqua Studies](https://aqua-studies-cosmetics.work.withrana.com)
- [Amesi Clare](https://amesi-clare-cosmetics.work.withrana.com)
- [Solace Cosmetics](https://solace-storefront-cosmetics.work.withrana.com)
- [Morrow Cosmetics](https://morrow-cosmetics.work.withrana.com)
- [Aure Foundation](https://aure-foundation-cosmetics.work.withrana.com)
- [The Impossible Fragrance](https://the-impossible-fragrance.work.withrana.com)
- [Solstice Sunscreen](https://solstice-sunscreen-brand.work.withrana.com)

**Fashion, Footwear & Accessories (6)**

- [Hoodies Sale](https://form-study-new-year-sale-2027-hoodies.work.withrana.com)
- [Hoodies Landing Page](https://form-objects-hoodies.work.withrana.com)
- [Footwear Brand](https://roam-landing-page.preview.withrana.com/)
- [Gravity Rewritten Heels](https://gravity-rewritten-heels.work.withrana.com)
- [Step 001 Heels](https://step-001-heels.work.withrana.com)
- [Veyra Luxury Watches](https://veyra-luxury-watches.work.withrana.com)

**Luxury, Travel & Hospitality (5)**

- [Serein Private Residence](https://serein-private-residence.work.withrana.com)
- [Aeren Private Flight](https://aeren-private-flight.work.withrana.com)
- [Serein Lofoten Resort](https://serein-lofoten-luxury-resort.work.withrana.com)
- [The World Unfolds](https://the-world-unfolds-luxury-travel-agency.work.withrana.com)
- [Beyond the Edge](https://beyond-the-edge-adventure-tourism-brand.work.withrana.com)

**Outdoor, Sports & Lifestyle (9)**

- [Ridgeline Mountain Bikes](https://ridgeline-terrain-machine-mountain-bikes.work.withrana.com)
- [Northline Camping Gear](https://northline-field-equipment-outdoor-camping-gear.work.withrana.com)
- [Vector Tennis Rackets](https://vector-tennis-rackets.work.withrana.com)
- [Orison Hiking Backpack](https://orison-field-equipment-hiking-backpack.work.withrana.com)
- [Afterimage Coffee](https://afterimage-coffee-brand.work.withrana.com)
- [Forme of Light Candles](https://forme-of-light-luxury-candles.work.withrana.com)
- [Vesper Kitchenware](https://vesper-kitchenware.work.withrana.com)
- [Book Sales](https://lucent-landing-page.preview.withrana.com/)
- [Concept Device](http://pixelmint-landing-page.preview.withrana.com/)

**Art, Culture & Creative Studios (7)**

- [The Lucid Between](https://the-lucid-between-digital-art-exhibition.work.withrana.com)
- [Aperture Fieldwork](https://aperture-fieldwork-architecture-studio.work.withrana.com)
- [The Tide Keeps Its Rooms](https://the-tide-keeps-its-rooms-film-premiere.work.withrana.com)
- [Nacre Museum](https://nacre-museum.work.withrana.com)
- [Still Here Photography](https://still-here-photography-studio.work.withrana.com)
- [Creative Agency](https://ember-studio-landing-page.preview.withrana.com/)
- [Design Agency](https://fernway-landing-page.preview.withrana.com/)

**Technology & Services (7)**

- [Morrow Image Studio](https://morrow-image-studio-ai-img-generation.work.withrana.com)
- [Forme No-Code Builder](https://forme-no-code-website-builder.work.withrana.com)
- [Kernel Developer API](https://kernel-field-developer-api-platform.work.withrana.com)
- [Form Field Packaging](https://form-field-sustainable-packaging-startup.work.withrana.com)
- [AI Workflow Automation](https://autoloom-landing-page.preview.withrana.com/)
- [Link in Bio Tool](https://perch-landing-page.preview.withrana.com/)
- [Dental Clinic](https://meridian-dental-landing-page.preview.withrana.com)

### Storefronts (10)

- [Footwear Shop](https://ferrous-footwear.work.withrana.com/)
- [Clothing Store](https://meridian-clothing-store.work.withrana.com)
- [Kidswear Shop](https://marlowe-n-finch-kidswear-store.work.withrana.com)
- [Sunglasses Store](https://sunspot.work.withrana.com)
- [Furniture Shop](https://atelier-grove.work.withrana.com)
- [Handbags Store](https://maison-ore.work.withrana.com)
- [Sana Clothing Shop](https://maison-sana.work.withrana.com)
- [Elemara Clothing Store](https://elemara.work.withrana.com)
- [LUME Cosmetics](https://lume.work.withrana.com)
- [Hair Oil & Serum Store](https://verre-or.work.withrana.com)

### Websites (4)

- [Seaside Luxury Hotel](https://marejada-seaside-hotel.work.withrana.com)
- [Y2K Editorial Fashion](https://y2k-editorial-fashion.work.withrana.com)
- [Art Gallery](https://solstice-gallery.work.withrana.com)
- [Therapy Practice](https://solace-collective-landing-page.preview.withrana.com/)

</details>
