# LLM-OVERVIEW — atlas-voice
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Voice (`atlas-voice`) is a privacy-first Python application and service designed to extract personal linguistic and stylistic profiles from user-provided writing corpora (emails, personal letters, notes, documents) and synthesize tailored system prompts for LLMs (such as Claude, ChatGPT, and Gemini). The system guarantees that raw user texts are discarded immediately after analysis, persisting only abstract statistical and linguistic pattern models. The repository also maintains an offline pipeline for synthetic instruction-dataset generation via OpenRouter (`google/gemini-2.5-flash-lite`), local 4-bit QLoRA fine-tuning of Llama 3.1 8B using Unsloth, and automated authenticity scoring harnesses. Legacy ARCHON and strategic consulting frameworks have been retired and archived in `_archive_old_project/`.

## Machine & Host Ownership
No multi-host information is available; configuration in `homelab.yaml` designates the production host and manager as unknown with monitoring on standby.

## What is actually built
- **Core Package (`atlas_voice`)**:
  - `atlas_voice.models`: Data structures defining voice representations, primarily `VoicePattern` (capturing vocabulary distributions, tone traits, sentence complexity, and stylistic attributes without persisting source text) and `VoicePrompt` (context-tailored system instructions).
  - `atlas_voice.services`:
    - `AnalyzerService`: Ingests raw text samples or CSV corpora, computes linguistic and stylistic metrics, instantiates `VoicePattern` records, and purges raw input text.
    - `GeneratorService`: Evaluates `VoicePattern` instances and renders prompt templates via Jinja2 configured for target communication contexts (e.g., professional, personal).
  - `atlas_voice.storage`: Persistence layer managing SQLite databases (`data/enhanced_analysis.db`, `data/nuclear_safe_room.db`), file caches (`data/format_cache.json`, `data/comprehensive_linguistic_analysis.json`), and intake directories (`data/airlock/`).
  - `atlas_voice.api`: FastAPI backend (`fastapi>=0.109.0`, `uvicorn[standard]>=0.27.0`, `python-multipart>=0.0.6`) providing endpoints for file ingestion, pattern extraction triggers, prompt generation, profile management, and privacy compliance reporting.
  - `atlas_voice.cli`: Command-line interface (`atlas_voice.cli.main:cli` using `click>=8.1.0`) exposing commands: `import` (corpus ingestion and pattern creation), `generate` (prompt rendering from stored pattern IDs with `--context` and `--output`), and `serve` (boots the local API and web server).
- **Web Interface (`web/`)**:
  - Vanilla SPA frontend consisting of `index.html`, `style.css`, and `app.js`.
  - Communicates with the FastAPI backend for corpus file uploads (`#import-form`), pattern viewing and prompt generation (`#generate-form`), prompt clipboard copying/downloading, and privacy audit viewing (`#view-privacy`).
- **LoRA Fine-Tuning & Evaluation Pipeline**:
  - `prep_training_data.py`: CLI utility that parses email corpora, queries OpenRouter (`https://openrouter.ai/api/v1/chat/completions`) using `google/gemini-2.5-flash-lite`, and compiles synthetic instruction-output pairs into JSONL datasets.
  - `train_lora_local.py`: Local QLoRA fine-tuning script targeting Llama 3.1 8B using Unsloth (`FastLanguageModel`) and PyTorch (`--data`, `--output`, `--epochs`, `--batch-size`).
  - `test_omar_model.py`: CLI inference test script loading 4-bit quantized LoRA adapters with Unsloth fast inference (`FastLanguageModel.for_inference`) to test synthetic prompt execution.
  - `start_lora_training.sh`: Shell script orchestrating the dataset preparation and training run.
- **Verification & Authenticity Harness (`tests/`)**:
  - Pytest unit tests in `tests/test_analyzer.py` and `tests/test_generator.py` testing analyzer extraction and generator template rendering against sample corpora.
  - Benchmarking scripts `authenticity_testing_system.py` and `iterative_improvement_system.py` assessing generated output against ground-truth corpora, writing test results across JSON artifacts (`tests/authenticity_test_*.json`, `tests/business_email_test_*.json`, `tests/full_corpus_test_*.json`, `tests/improvement_history.json`).
- **Configuration & Dependencies (`pyproject.toml`, `homelab.yaml`)**:
  - Setuptools build backend supporting Python `>=3.9`.
  - Core dependencies: `click>=8.1.0`, `fastapi>=0.109.0`, `uvicorn[standard]>=0.27.0`, `pyyaml>=6.0`, `pandas>=2.0.0`, `numpy>=1.24.0`, `jinja2>=3.1.0`, `python-multipart>=0.0.6`.
  - Dev dependencies: `pytest>=7.4.0`, `pytest-cov>=4.1.0`, `pytest-asyncio>=0.21.0`, `black>=23.0.0` (100 char line limit, py310 target), `ruff>=0.1.0`.
  - Registered Homelab project schema `homelab.project/v1` under ID `atlas-voice`.

## Canonical entry points
- **CLI (`atlas-voice`)**:
  - Ingest text/corpus: `atlas-voice import <path> --type <type> --name "<name>"`
  - Generate system prompt: `atlas-voice generate <pattern-id> --context <context> --output <path>`
  - Run web & API server: `atlas-voice serve`
- **Web & API Backend**:
  - Run server via CLI: `atlas-voice serve` or directly via Uvicorn: `uvicorn atlas_voice.api.main:app` (serves `web/` static frontend and REST endpoints).
- **LoRA Training Pipeline**:
  - Prepare JSONL training data: `python prep_training_data.py`
  - Train local QLoRA adapter: `python train_lora_local.py --data <path> --output <dir> --epochs 3 --batch-size 2`
  - Test fine-tuned adapter: `python test_omar_model.py --model <adapter_dir> --prompt "<prompt>"`
  - Orchestration script: `bash start_lora_training.sh`
- **Testing & Benchmarks**:
  - Unit tests: `pytest tests/`
  - Authenticity testing: `python tests/authenticity_testing_system.py`
  - Iterative improvement analysis: `python tests/iterative_improvement_system.py`
