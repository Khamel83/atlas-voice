# LLM-OVERVIEW — atlas-voice
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Voice is a Python application designed to extract personal writing patterns from text corpora (such as emails or documents) while preserving privacy by storing only extracted linguistic metrics rather than raw text. It generates customized system prompts (for models like Claude, ChatGPT, or Gemini) that replicate an individual's writing voice, and includes tooling for local LoRA fine-tuning (e.g., Llama 3.1 8B via Unsloth).

## Machine & Host Ownership
- `homelab.yaml` defines project `atlas-voice` (ID: `atlas-voice`, lifecycle: `development`, owner: `homelab`) with production host `unknown` and unit `atlas-voice`.
- No additional multi-host deployment configurations are present in the provided repo contents.

## What is actually built
- **Core Package (`atlas_voice`)**:
  - `atlas_voice.cli.main`: Click-based CLI offering commands for importing text, analyzing patterns, generating prompts, and serving web endpoints (`atlas-voice import`, `atlas-voice generate`, `atlas-voice serve`).
  - `atlas_voice.services`: Contains `AnalyzerService` (extracts sentence metrics, vocabulary, and stylistic markers) and `GeneratorService` (renders context-aware system prompts using extracted voice patterns).
  - `atlas_voice.models`: Data structures defining `VoicePattern` and `VoicePrompt`.
  - `atlas_voice.api` / `atlas_voice.storage`: FastAPI endpoints and local persistence mechanisms for pattern data (using SQLite databases like `data/enhanced_analysis.db` and `data/nuclear_safe_room.db`).
- **Web Interface (`web/`)**: Single-page web UI (`index.html`, `style.css`, `app.js`) interacting with backend services to trigger imports, pattern reviews, and prompt generation.
- **LoRA Training Pipeline**:
  - `prep_training_data.py`: Script using Gemini 2.5 Flash Lite via OpenRouter API to build instruction-output datasets from raw email corpora.
  - `train_lora_local.py`: Script using Unsloth for QLoRA fine-tuning of Llama 3.1 8B on local hardware.
  - `test_omar_model.py`: Script to load fine-tuned local LoRA adapters (`omar-voice-lora`) and run inference tests.
- **Testing & Data Evaluation (`tests/`, `data/`)**:
  - Pytest suite covering core logic (`test_analyzer.py`, `test_generator.py`).
  - Custom test utilities (`authenticity_testing_system.py`, `iterative_improvement_system.py`) and historical analysis artifacts (`comprehensive_linguistic_analysis.json`).

## Canonical entry points
- **CLI Entry**: `atlas-voice` (mapped to `atlas_voice.cli.main:cli` in `pyproject.toml`).
- **Web UI & Server**: Executed via `atlas-voice serve` or invoking FastAPI backend serving `web/index.html`.
- **Training Preparation**: `python3 prep_training_data.py`
- **LoRA Fine-Tuning**: `python3 train_lora_local.py --data <path_to_jsonl>` (or helper script `start_lora_training.sh`).
- **LoRA Model Testing**: `python3 test_omar_model.py --model omar-voice-lora`
- **Test Suite**: `python3 -m pytest`
