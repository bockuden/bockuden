**English** | [Русский](https://github.com/bockuden/bockuden/blob/main/README.ru.md)

# Hi, I'm Yehor Maksymov 👋

**Senior Software Engineer | Python & C# | Browser Automation | Distributed Systems | Applied ML**

I have over 15 years of professional software development experience, including designing client software for distributed automation systems serving tens of thousands of clients and processing millions of tasks daily.

My primary interests are software reliability, browser automation, data engineering, algorithm development, and applied mathematics.

I currently work as a Software Engineer at [Marked as Fraud](https://markedasfraud.pro).

Open to international remote contracts, part-time consulting, and project-based work.

📧 [bockuden@gmail.com](mailto:bockuden@gmail.com) · 💬 [Telegram](https://t.me/bockuden) · 🌐 [Marked as Fraud](https://markedasfraud.pro)

## Featured open-source projects

### [Resilient Automation Test Stand](https://github.com/bockuden/resilient-automation-test-stand)

**Python · FastAPI · Docker · PyPI · pytest**

A testing environment for reproducing real-world failures in browser automation and HTTP-based data collection.

I built this project to answer a practical engineering question.

> How do you prove that an automation system can recover from failures before deploying it to production?

The test stand provides reproducible scenarios involving HTTP failures, timeouts, authentication, pagination, duplicate records, DOM changes, cancellation, and checkpoint recovery.

Each run is isolated, allowing identical failure sequences to be reproduced locally and in CI.

The project ships as a Python package and Docker image, with an OpenAPI contract, automated compatibility checks, and runnable examples.

[Repository](https://github.com/bockuden/resilient-automation-test-stand) · [PyPI](https://pypi.org/project/resilient-automation-test-stand/) · [Container](https://github.com/bockuden/resilient-automation-test-stand/pkgs/container/resilient-automation-test-stand) · [Resilience Challenge](https://github.com/bockuden/resilient-automation-test-stand/blob/main/CHALLENGE.md)

### Resilient Browser Automation

Two implementations of a browser automation worker designed to handle interrupted jobs, transient failures, changing web pages, and duplicate records.

Both projects share a common testing environment, allowing me to compare concurrency models, resource management, and recovery strategies across Python and C#.

#### [C# implementation](https://github.com/bockuden/resilient-browser-automation)

**.NET 10 · Playwright · SQLite · OpenTelemetry**

- Persistent checkpoints and interrupted job recovery.
- Idempotent processing, bounded retries, and rate limiting.
- Structured logging, operational metrics, and diagnostic traces.
- Unit, integration, and browser-based E2E tests.

[Repository](https://github.com/bockuden/resilient-browser-automation) · [Architecture](https://github.com/bockuden/resilient-browser-automation/blob/main/docs/architecture.md) · [Releases](https://github.com/bockuden/resilient-browser-automation/releases)

#### [Python implementation](https://github.com/bockuden/resilient-browser-automation-python)

**Python · asyncio · Playwright · SQLite · pytest**

*Currently in development.*

- Asynchronous browser lifecycle management.
- Concurrent job execution and transactional persistence.
- Browser failure classification and restart policies.
- Cancellation, graceful shutdown, and recovery strategies.

[Repository](https://github.com/bockuden/resilient-browser-automation-python) · [Roadmap](https://github.com/bockuden/resilient-browser-automation-python#roadmap) · [Issues](https://github.com/bockuden/resilient-browser-automation-python/issues)

### [Macro Event Telegram Alerts](https://github.com/bockuden/macro-event-telegram-alerts)

**Python · Telegram API · SQLite · Docker**

A self-hosted notification service that collects macroeconomic event schedules from official U.S. government sources and delivers reminders through Telegram.

Includes persistent delivery tracking, duplicate prevention, diagnostic logging, automated testing, and Docker deployment without paid calendar APIs.

[Repository](https://github.com/bockuden/macro-event-telegram-alerts) · [Releases](https://github.com/bockuden/macro-event-telegram-alerts/releases) · [Deployment guide](https://github.com/bockuden/macro-event-telegram-alerts#deploy-on-a-linux-server-with-docker)

## Machine learning & data engineering

### [FlowSentinel — Network Intrusion Detection](https://github.com/bockuden/pcap-intrusion-detection)

**Python · Machine Learning · Network Traffic Analysis · Anomaly Detection**

A machine learning pipeline for processing multi-gigabyte network captures and evaluating intrusion detection models.

The project includes resource-efficient feature extraction, resumable processing, leakage-aware validation, and comparisons between traditional ML algorithms, neural networks, and unsupervised models.

I examine how much of the measured performance reflects genuine generalization and how much comes from dataset-specific artifacts.

[Repository](https://github.com/bockuden/pcap-intrusion-detection) · [Benchmark results](https://github.com/bockuden/pcap-intrusion-detection/blob/main/docs/RESULTS_V0.1.0.md) · [Data card](https://github.com/bockuden/pcap-intrusion-detection/blob/main/docs/DATA_CARD.md)

## Applied mathematics & independent research

My academic background in physics, mathematics, and astronomy influences how I approach algorithm design, statistical analysis, and experimental validation.

I use programming and mathematical methods to investigate questions involving financial markets, economic relationships, and infrastructure capacity.

| Research project | Research question | Methods |
|---|---|---|
| [Crypto Cointegration](https://github.com/bockuden/crypto-cointegration-research) | Do highly correlated cryptocurrency pairs remain economically useful out of sample? | Cointegration, rolling statistics, walk-forward validation, transaction costs |
| [OpenAI 30 GW Grid Exposure](https://github.com/bockuden/openai-30gw-grid-exposure) | How could large-scale computing infrastructure affect regional electricity demand? | Scenario modeling, EIA data, sensitivity analysis |
| [US Fertility, Housing & Income](https://github.com/bockuden/us-fertility-housing-income) | How are housing affordability, income, and fertility related? | Panel data, fixed-effects models, econometrics |

I publish negative and inconclusive findings alongside positive results, documenting assumptions, methodological limitations, and reproducibility instructions.

## Technical expertise

| Area | Technologies & experience |
|---|---|
| Languages | Python, C#, C++, SQL |
| Browser automation | Playwright, Selenium, web scraping |
| Backend | FastAPI, asyncio, HTTP APIs, Telegram bots |
| Data storage | SQLite, Redis, ClickHouse |
| Architecture | Distributed workers, concurrency, fault tolerance, idempotency |
| Testing | pytest, integration testing, E2E, failure simulation |
| Infrastructure | Docker, Docker Compose, Ansible, GitHub Actions |
| Machine learning | TensorFlow, scikit-learn, OpenCV |
| Mathematics | Statistics, time-series analysis, econometrics, optimization |

## Code review & engineering quality

I am particularly interested in software correctness and the evaluation of AI-generated code.

I focus on the following areas.

- Asynchronous execution, cancellation, and race conditions.
- Resource management, retry policies, and idempotency.
- Error handling and recovery strategies.
- Missing edge cases and regression testing.
- Data leakage and statistical validity in ML pipelines.

My preferred approach is to reproduce a suspected issue with a minimal test case, explain its impact, implement a correction, and verify the result with regression tests.

## Work with me

Available for international remote contracts, part-time consulting, and project-based work.

- Python and C# software development.
- Browser automation and web data extraction.
- AI-generated code evaluation and technical code review.
- Developer tooling and testing infrastructure.
- Data engineering, applied ML, and algorithm development.

**Availability** · 10–20 hours per week  
**Location** · Ukraine · Remote  
**Time zone** · Kyiv (UTC+2 / UTC+3)

📧 [bockuden@gmail.com](mailto:bockuden@gmail.com)  
💬 [Telegram — @bockuden](https://t.me/bockuden)
