# LLM-OVERVIEW — atlas-voice
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Privacy-first voice pattern analysis and prompt engineering toolkit. It analyzes personal writing corpora (emails, letters, documents), extracts linguistic metrics (syntax, vocabulary, tone), and generates custom system prompts for LLMs (Claude, ChatGPT, Gemini) to mimic the user's voice without retaining raw source text. Also provides a pipeline for local QLoRA fine-tuning (Llama 3.1 8B) on user writing patterns.

## Machine & Host Ownership
No multi-host or active host deployment information is available (homelab.yaml specifies `host: unknown` and `managed_by: unknown` under `lifecycle: development`, and the live status probe is disabled).

## What is actually built
- **Core Package (`atlas_voice`)**:
  - `atlas_voice.services`:
    - `AnalyzerService`: Processes raw text to compute linguistic profiles, syntactic tendencies, and style patterns into `VoicePattern` models without persisting original text content.
    - `GeneratorService`: Assembles contextual system prompts (`VoicePrompt`) using Jinja2 templates parameterized by extracted voice patterns across target contexts (e.g., professional, personal).
  - `atlas_voice.models`: Data models including `VoicePattern` and `VoicePrompt` representing analyzed metrics and output prompt definitions.
  - `atlas_voice.api`: FastAPI application (supported by `uvicorn` and `python-multipart`) providing HTTP endpoints for pattern ingestion, analysis execution, prompt generation, and privacy reports.
  - `atlas_voice.cli`: Click CLI exposing pattern import, prompt generation, and server orchestration (`atlas_voice.cli.main:cli`).
  - `atlas_voice.storage`: Persistence layer managing SQLite state stores (`enhanced_analysis.db`, `nuclear_safe_room.db`) and pattern cache files.
- **Web Interface (`web/`)**: Single-page application (`index.html`, `app.js`, `style.css`) interfacing with the FastAPI backend for document upload, pattern inspection, prompt generation, clipboard copying, and privacy auditing.
- **LoRA Fine-Tuning Pipeline**:
  - `prep_training_data.py`: Converts email corpora into instruction-tuning pairs via OpenRouter API using `google/gemini-2.5-flash-lite`.
  - `train_lora_local.py`: Local QLoRA training for Llama 3.1 8B using Unsloth (`FastLanguageModel`) and PyTorch.
  - `test_omar_model.py`: Fast 4-bit inference test harness loading trained LoRA adapters (`omar-voice-lora`).
  - `start_lora_training.sh`: Runner script for data prep and local training.
- **Testing & Benchmark Harness (`tests/`)**:
  - Unit tests covering core services (`test_analyzer.py`, `test_generator.py`).
  - Evaluation harnesses (`authenticity_testing_system.py`, `iterative_improvement_system.py`) and historical run benchmarks (`authenticity_test_*.json`, `business_email_test_*.json`, `improvement_history.json`).
- **Data & Corpora (`data/`)**: SQLite analysis databases (`enhanced_analysis.db`, `nuclear_safe_room.db`), staging directory (`airlock/`), and corpora datasets (`omars_personal_letters.txt`, `email_data.json`, `comprehensive_linguistic_analysis.json`).
- **Retired / Legacy (`_archive_old_project/`)**: Archived files from the prior ARCHON consulting framework and OOS 4000-token foundation prompt system prior to the rebrand to Atlas Voice.

## Canonical entry points
- **CLI Ingestion & Generation**:
  - `atlas-voice import <path> --type <email|doc> --name "<name>"`
  - `atlas-voice generate <pattern-id> --context <context> --output <file>`
- **Web UI & Server**:
  - `atlas-voice serve` (starts FastAPI / Uvicorn server hosting `web/`)
- **LoRA Model Pipeline**:
  - `python3 prep_training_data.py`
  - `python3 train_lora_local.py --data <path-to-jsonl> --output <adapter-dir>`
  - `python3 test_omar_model.py --model <adapter-dir>`
- **Test Suite**:
  - `python3 -m pytest`
  - `python3 tests/authenticity_testing_system.py`
