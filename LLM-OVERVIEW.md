<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=052ea8aa8b4e0000c84738d9f3f15f9b05d29ac7a812bb21278c60052cfd04d4 managed=65039bed52e22fd6750b655f87effeb0fc7cb64b1ac99de86aea8073dcb87247 -->
# LLM-OVERVIEW — atlas-voice
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-voice` is a local-first, privacy-preserving AI voice profile generator and prompt engineering toolkit. It ingests personal writing corpora (email CSVs, plain text files, markdown, and JSON chat logs) to analyze linguistic metrics (sentence length, vocabulary richness, function word frequencies, stylistic markers, and sentence starters) without persisting source text. The extracted patterns are stored in a local SQLite database and used to generate structured, context-specific LLM system prompts (professional, casual, creative, technical) that make external AI models emulate the author's writing style. The repository also includes an auxiliary local LoRA fine-tuning pipeline for training Llama 3.1 8B adapters on writing samples.

## Machine & Host Ownership
- **Repository Checkout**: `/Volumes/2TB_SSD/GitHub/atlas-voice`
- **Remote Origin**: `https://github.com/Khamel83/atlas-voice.git` (tracked on `main` at commit `771e56d5c4c11c467594d7a634aa09903c5227cb`)
- **Author / User Context**: User `khamel83` (Omar), developing on Apple Silicon (M1 MacBook Air, 16GB RAM) referencing local corpora at `/Users/khamel83/Library/Mobile Documents/com~apple~CloudDocs/Code/emailprocessing/extracted_emails.csv`
- **Execution Target**: Local Python 3.10+ virtualenv; local web server defaults to `127.0.0.1:8000`. Optional headless deployment artifacts include a systemd unit (`scripts/atlas-voice.service`) and Tailscale HTTPS serve routing (no active remote deployment is reported live in evidence).

## What is actually built
1. **Core Package (`atlas_voice`)**:
   - `models/`: Pydantic/dataclass models defining `VoicePattern`, `FunctionWord`, `StyleMarker` (`pattern.py`), and `VoicePrompt` (`prompt.py`).
   - `services/importer.py`: Multi-format importer (CSV, TXT, JSON, directory traversal) reading files into temporary staging before analysis.
   - `services/analyzer.py`: Linguistic statistics engine calculating mean sentence length, vocabulary richness, style markers (casual, formal, personal, technical), and sentence starters.
   - `services/generator.py`: Prompt synthesis engine generating structured system prompts for selected communication contexts.
   - `storage/database.py`: SQLite persistence layer (`data/atlas_voice.db`) storing pattern profiles and generated prompts; source text is discarded after extraction.
   - `api/app.py`: FastAPI backend implementing REST endpoints (`/api/import`, `/api/patterns`, `/api/generate`, `/api/prompts`, `/api/privacy`, `/health`).
   - `cli/main.py`: Click CLI providing console operations for the full lifecycle.
2. **Web Frontend (`web/`)**:
   - Vanilla HTML5, CSS3, and JavaScript interface (`index.html`, `style.css`, `app.js`) for browser-based upload, analysis, and prompt generation.
3. **LoRA Fine-Tuning Pipeline**:
   - `prep_training_data.py`: Samples writing corpora and prepares instruction-response JSONL datasets using OpenRouter / Gemini 2.5 Flash Lite.
   - `train_lora_local.py`: Local QLoRA training script targeting Llama 3.1 8B (4-bit) via Unsloth.
   - `test_omar_model.py`: Test inference script for fine-tuned LoRA adapters.
   - `start_lora_training.sh`: Shell environment and dependency validator.
4. **Repository Automation (`.claude/`)**:
   - Slash command specifications (`.claude/commands/`) executing POSIX shell scripts in `./bin/claude-*.sh`.
   - POSIX compatibility constraints defined in `.claude/constraints/portable-posix.md`.
5. **Test Suite (`tests/`)**:
   - Pytest suite covering analysis, generation, and multi-year time-scale validation (`test_analyzer.py`, `test_generator.py`, `test_real_data_scale.py`). Core analyzer/generator services report near-100% test coverage; 24 passing, 3 failing on timestamp ID collisions/assertions, and 2 skipped due to date column formatting.
6. **Archived Legacy System (`_archive_old_project/`)**:
   - Superseded multi-component codebase containing Archon OOS workflows, nuclear safe room implementations, and legacy scripts.
7. **Known Gaps / Deficiencies**:
   - Importer lacks robust email quote header, threading (`> `), and signature stripping, leading to email transport artifacts appearing in sentence starter frequency distributions.

## Canonical entry points
- **CLI Commands**:
  - `atlas-voice import <path> --type <email|text|json> [--name <name>]`: Ingest writing samples and compute voice pattern.
  - `atlas-voice list-patterns`: Display stored pattern profile IDs.
  - `atlas-voice show-pattern <pattern-id>`: Inspect detailed metrics for a pattern.
  - `atlas-voice generate <pattern-id> --context <professional|casual|creative|technical> [--output <file>]`: Synthesize AI prompt.
  - `atlas-voice list-prompts` / `atlas-voice export-prompt <prompt-id> --output <file>`: Manage generated prompts.
  - `atlas-voice privacy-check`: Verify database contents and ensure zero original text retention.
  - `atlas-voice clear-imports`: Clean temporary import files from `data/imports/`.
  - `atlas-voice serve [--host <host>] [--port <port>]`: Launch the FastAPI web server and UI.
- **REST Endpoints**:
  - `GET /health`
  - `POST /api/import`
  - `GET /api/patterns` & `GET /api/patterns/{id}`
  - `POST /api/generate`
  - `GET /api/prompts` & `GET /api/prompts/{id}/download`
  - `GET /api/privacy`
- **LoRA Workflow**:
  - Dataset generation: `python3 prep_training_data.py --emails <path.csv> --output training_data.jsonl --num-samples 500`
  - Adapter training: `python3 train_lora_local.py --data training_data.jsonl --output omar-voice-lora`
  - Adapter evaluation: `python3 test_omar_model.py --model omar-voice-lora`
- **Testing**:
  - `pytest`
  - `pytest tests/test_real_data_scale.py -v -s`
<!-- janitor:end:overview -->
