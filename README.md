<!-- Profile README adapted from the default output of rahuldkjain/github-profile-readme-generator (https://github.com/rahuldkjain/github-profile-readme-generator) -->

<h1 align="center">Shahil Kadia</h1>

<p align="center"><img src="https://shahilkadia.me/typing.svg" alt="AI System Architect: privacy-first tools and multi-agent systems" /></p>

<p align="center">
  <a href="https://shahilkadia.me"><img src="https://img.shields.io/badge/shahilkadia.me-e0a458?style=flat-square&logo=safari&logoColor=1f2328&fontColor=1f2328" alt="shahilkadia.me" /></a>&nbsp;
  <a href="https://www.linkedin.com/in/shahil-kadia"><img src="https://img.shields.io/badge/LinkedIn-e0a458?style=flat-square&logo=linkedin&logoColor=1f2328&fontColor=1f2328" alt="LinkedIn" /></a>
  <a href="mailto:shahilkadia@gmail.com?subject=[portfolio]%20"><img src="https://img.shields.io/badge/Email-e0a458?style=flat-square&logo=gmail&logoColor=1f2328&fontColor=1f2328" alt="Email" /></a>&nbsp;
  <a href="https://github.com/nexiouscaliver/dotfiles"><img src="https://img.shields.io/badge/dotfiles-e0a458?style=flat-square&logo=git&logoColor=1f2328&fontColor=1f2328" alt="dotfiles" /></a>
</p>

Consulting since August 2026, before that an AI developer intern from January 2025 to July 2026. The work splits two ways: software that runs entirely on your machine, and multi-agent systems that plan the work, check the result against reality instead of trusting it, and keep what they&nbsp;learned.

## Featured projects

All 33 are written up at&nbsp;[shahilkadia.me/projects](https://shahilkadia.me/projects/).

### Flagship

- **[VoxBar](https://github.com/nexiouscaliver/voxbar)** `Rust` `Tauri`. Privacy-first dictation for macOS: on-device speech recognition, a local LLM that cleans up the transcript, and a phone companion. 27 releases, latest v1.6.9. Forked from&nbsp;[Handy](https://github.com/cjpais/Handy).
- **[mission-control](https://github.com/nexiouscaliver/mission-control)** `Python`. The master session that plans multi-session programs, forges red-teamed prompts for the sessions that run them, verifies results against reality, and distills&nbsp;knowledge.
- **[OmniForge](https://github.com/nexiouscaliver/OmniForge)** `Python`. A merge-request lifecycle plugin: adversarial review agents tear apart code in isolated worktrees, auto-fix the findings, and forge merge requests with real&nbsp;descriptions.

### Products

- **[DevTrack](https://github.com/nexiouscaliver/DevTrack)** `React` `Node.js` `Docker`. Local-first developer time tracker: native git integration, work estimation from commits, analytics, and styled Excel exports. No cloud, no&nbsp;accounts.
- **[AgenticOS](https://github.com/nexiouscaliver/AgenticOS)** `Python` `FastAPI` `Docker` `PostgreSQL`. Self-hosted multi-agent research platform on the Agno framework: eight specialized agents, team workflows, RAG knowledge bases, and a PostgreSQL vector&nbsp;store.
- **[Prism-DB](https://github.com/nexiouscaliver/Prism-DB)** `Python` `Flask` `Next.js` `PostgreSQL`. Natural-language analytics layer for SQL databases: plain-English questions become SQL, charts, and&nbsp;reports.
- **[doctor-appointment-system](https://github.com/nexiouscaliver/doctor-appointment-system)** `Python` `Flask` `SQLite`. Self-hostable booking for doctors and patients, with hashed logins and an offline database. Runs on Windows, Linux, and Raspberry&nbsp;Pi.
- **[spacify-backend](https://github.com/nexiouscaliver/spacify-backend)** `Python` `Flask` `SQLite`. API gateway and data layer for a warehouse inventory system: product, warehouse, and transaction endpoints plus report&nbsp;generation.
- **[parentapp-api](https://github.com/nexiouscaliver/parentapp-api)** `Python` `Firebase` `React`. Backend gateway for a parents community app: Firebase auth, storage, and realtime database, with JWT sessions and a bundled React&nbsp;client.

### Tools and libraries

- **[tugline](https://github.com/nexiouscaliver/tugline)** `Python` `ntfy`. Push notifications and phone replies for coding-agent sessions: a zero-dependency daemon with a loopback web console, spooling, retry, and approve or deny&nbsp;buttons.
- **[architect-orchestrator](https://github.com/nexiouscaliver/architect-orchestrator)** `Python`. Coding-agent plugin that triages tasks by complexity, gates plans by risk, and dispatches specialist subagents with model routing. Keeps project state across&nbsp;sessions.
- **[secret-text](https://github.com/nexiouscaliver/secret-text)** `Python`. Multi-layer text cipher library: substitution, position shuffle, serial key remapping, and Fernet AES, with file vaults and SHA-256 integrity&nbsp;checks.
- **[password-cracker-automation](https://github.com/nexiouscaliver/password-cracker-automation)** `Python` `Flask` `Celery` `Next.js`. Password hash analysis platform running ten cracking techniques with async progress tracking, behind a Flask and Celery&nbsp;backend.
- **[dotfiles](https://github.com/nexiouscaliver/dotfiles)** `Shell` `zsh`. Terminal setup for zsh, git, and vim behind one idempotent POSIX sh installer that symlinks configs and backs up existing&nbsp;files.
- **[dbscript](https://github.com/nexiouscaliver/dbscript)** `Python` `SQLite`. SQLite user management scripts: table creation, hashed user creation and lookup, with SQL&nbsp;logging.

### Experiments

- **[Digital-Gov-Drishti](https://github.com/nexiouscaliver/Digital-Gov-Drishti)** `Python` `Flask` `MongoDB` `Next.js`. Civic complaint platform where citizens report local issues with photo evidence, OTP verification, and LLM-assisted&nbsp;triage.
- **[pavement-condition-prediction](https://github.com/nexiouscaliver/pavement-condition-prediction)** `TensorFlow` `Keras` `Flask`. Regression project predicting Pavement Condition Index from distress, traffic, and weather data. Keras, CatBoost, and XGBoost compared, with a Flask API serving&nbsp;predictions.
- **[spam-sms-classifier](https://github.com/nexiouscaliver/spam-sms-classifier)** `Python` `Streamlit` `NLTK`. Naive Bayes spam classifier trained on the UCI SMS Spam Collection, with TF-IDF text cleaning and a Streamlit&nbsp;demo.
- **[cat-dog-image-classifier](https://github.com/nexiouscaliver/cat-dog-image-classifier)** `TensorFlow` `Keras` `Jupyter`. CNN image classifier separating cats from dogs, trained on the Kaggle dataset in a Colab&nbsp;notebook.

## Open source

Fixes I sent to other projects when the fix belonged upstream. Titles are the pull request&nbsp;titles.

### Merged upstream

- **[pyWhat #266](https://github.com/bee-san/pyWhat/pull/266)** fix: update IPv6 regex to support hexadecimal characters. *Merged&nbsp;Oct&nbsp;2026*
- **[mem0 #7300](https://github.com/mem0ai/mem0/pull/7300)** fix(examples): migrate OSS Memory search/get_all calls to v3 filters API. *Merged&nbsp;Sep&nbsp;2026*
- **[camel #4117](https://github.com/camel-ai/camel/pull/4117)** fix(toolkits): MCPToolkit connects once when max_retries=0. *Merged&nbsp;Jun&nbsp;2026*
- **[zimfarm #1956](https://github.com/openzim/zimfarm/pull/1956)** Fix worker dashboard boxes inconsistent sizing. *Merged&nbsp;Jun&nbsp;2026*
- **[dify #37417](https://github.com/langgenius/dify/pull/37417)** refactor: accept db.session explicitly in RecommendedAppService. *Merged&nbsp;Jun&nbsp;2026*

### Proposed upstream

- **[cognee #3427](https://github.com/topoteretes/cognee/pull/3427)** fix(cli): log full traceback on delegated API command failure. *Opened&nbsp;Sep&nbsp;2026*
- **[camel #4165](https://github.com/camel-ai/camel/pull/4165)** feat(toolkits): make AgentToolkit sub-agent tool inheritance policy explicit. *Opened&nbsp;Sep&nbsp;2026*
- **[agentscope #1905](https://github.com/agentscope-ai/agentscope/pull/1905)** fix(agent): prevent orphan tool_calls from bricking sessions. *Opened&nbsp;Aug&nbsp;2026*
- **[agno #6239](https://github.com/agno-agi/agno/pull/6239)** \[fix\] Non-blocking telemetry submission. *Opened&nbsp;Jun&nbsp;2026*
- **[zimfarm #1957](https://github.com/openzim/zimfarm/pull/1957)** Display tags on recipes list page. *Opened&nbsp;Jun&nbsp;2026*
