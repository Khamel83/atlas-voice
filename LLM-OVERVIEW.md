# LLM-OVERVIEW — atlas-voice
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Atlas Voice is a Python service that analyzes a user's writing patterns (emails, documents, text) and generates custom AI system prompts that make LLMs (Claude, ChatGPT, Gemini) mimic that user's voice. The core value proposition is privacy-first: original content is never stored, only extracted linguistic patterns.

The project was rebranded from an earlier "AI Voice Match System" / "OOS Workflow" / "ARCHON Integration" effort (see commit history). Older consulting-framework and strategic-AI artifacts are quarantined in `_archive_old_project/` and should not be treated as active code.

## Machine & Host Ownership

No multi-host information is available. The `homelab.yaml` registers this as a `service` with `lifecycle: development` and `monitoring.state: standby`; production host and managed_by fields are `unknown`. The repo does not run on any provisioned host at this time.

## What is actually built

### Python package: `atlas_voice/`

| Subpackage | Role |
|---|---|
| `atlas_voice/cli/` | Click-based CLI; entry point `atlas-voice` → `atlas_voice.cli.main:cli`. Commands: `import` (ingest writing samples), `generate` (produce a prompt from a stored pattern), `serve` (launch web UI). |
| `atlas_voice/api/` | FastAPI routes backing the web interface and programmatic access. |
| `atlas_voice/services/` | Core logic: `AnalyzerService` (extracts linguistic patterns from text corpora) and `GeneratorService` (renders a `VoicePrompt` from a `VoicePattern` + context). |
| `atlas_voice/models/` | Data models: `VoicePattern` (extracted style profile) and `VoicePrompt` (generated system prompt). |
| `atlas_voice/storage/` | Persistence layer for patterns/prompts. |

### Web UI: `web/`

Static frontend served by FastAPI/uvicorn: `index.html`, `app.js`, `style.css`. The JS handles import submission, pattern listing, prompt generation, copy/download, and a privacy report view.

### LoRA fine-tuning pipeline (root scripts)

- `prep_training_data.py` — reads an email corpus (CSV/JSON), calls Gemini 2.5 Flash Lite via OpenRouter API to synthesize instruction-output pairs for fine-tuning.
- `train_lora_local.py` — fine-tunes Llama 3.1 8B via Unsloth QLoRA on the prepared JSONL. Configurable epochs and batch size.
- `test_omar_model.py` — loads a trained LoRA adapter (`omar-voice-lora`) and runs inference on test prompts.
- `start_lora_training.sh` — shell wrapper for the training pipeline.
- `LORA_READY_TO_RUN.md`, `LORA_TRAINING_GUIDE.md` — operational docs for the training workflow.

### Data artifacts: `data/`

Contains analysis outputs and test corpora: `comprehensive_linguistic_analysis.json`, `email_data.json`, `enhanced_analysis.db` (SQLite), `format_cache.json`, `fresh_test_content.json`, `full_corpus_test_content.json`, `generated_test_content.json`, `nuclear_safe_room.db` (SQLite), `omars_personal_letters.txt`. These are runtime/test data, not source.

### Tests: `tests/`

- `test_analyzer.py` — exercises `AnalyzerService.analyze()` with sample texts, asserts `VoicePattern` creation.
- `test_generator.py` — exercises `GeneratorService` with a sample pattern, asserts `VoicePrompt` generation across contexts (professional, etc.).
- `authenticity_testing_system.py` + `iterative_improvement_system.py` — custom test harnesses for voice-authenticity evaluation, with timestamped JSON result files.
- `improvement_history.json` — tracks iterative prompt improvements.

### Dependencies (from `pyproject.toml`)

Runtime: `click>=8.1`, `fastapi>=0.109`, `uvicorn[standard]>=0.27`, `pyyaml>=6`, `pandas>=2.0`, `numpy>=1.24`, `jinja2>=3.1`, `python-multipart>=0.0.6`.
Dev: `pytest>=7.4`, `pytest-cov>=4.1`, `pytest-asyncio>=0.21`, `black>=23`, `ruff>=0.1`.
Training (not in pyproject): `unsloth`, `torch` — imported dynamically with graceful error handling.

### Archived / retired

`_archive_old_project/` contains superseded artifacts: ARCHON project tracker, A/B test examples, consultant implementation notes, a 4000-token OOS system prompt, and old analysis JSON. These are historical only; do not reference them as active architecture.

## Canonical entry points

| Entry point | Command / path | Purpose |
|---|---|---|
| CLI | `atlas-voice` (→ `atlas_voice.cli.main:cli`) | `import`, `generate`, `serve` subcommands |
| Web service | `atlas-voice serve` | FastAPI + uvicorn serving `web/` static files |
| Tests | `python3 -m pytest` | Analyzer, generator, and authenticity test suites |
| LoRA training | `python3 train_lora_local.py --data <jsonl>` | Fine-tune Llama 3.1 8B via Unsloth |
| Data prep | `python3 prep_training_data.py` | Generate training pairs via OpenRouter/Gemini |
| Model test | `python3 test_omar_model.py --model <adapter>` | Inference test on trained LoRA adapter |

## Gotchas

- No `AGENTS.md` is present in the repo; the header references it but the file does not exist. Do not assume agent behavior rules beyond this document.
- The status probe is disabled (`JANITOR_RUN_STATUS_PROBE` not set); no live runtime state is available.
- `homelab.yaml` references `docs/OPERATIONS.md` which is absent from the directory tree — operations documentation is incomplete.
- The LoRA training pipeline requires external API keys (OpenRouter) and GPU/Unsloth; it is not part of the installable package dependencies.
- The `_archive_old_project/` directory contains retired consulting-framework and OOS-workflow artifacts; treat as historical only.

<!-- janitor:brief-provenance
{"body_sha256": "cdb292dfd972a3d1f5b9904578e92eb4a1b1382960c2a3346eeeba7da2a0ce84", "default_branch": "main", "generated_at": "2026-10-04T12:05:13+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "b3cbaa03b2d3136407a0e2c21e6a16a567cb91e309feba5990fe452959be562d", "README.md": "39747ff529893d0da863485906e738e258a8fc602e486abc614b7167ba65d1cb", "homelab.yaml": "16afc63c205501dde03618bd855dd46b744900258205a504695b8688fc0d7439", "prep_training_data.py": "23368103962f37dde993a7b8447e8f355ef0ca91bc88d5cfa98d0c27a1e42d53", "pyproject.toml": "81179c0aed2b59a757c3f55dfb8b32060954ad15f783d85fd768eecf25573c88", "test_omar_model.py": "f035761c66b4a0afc555f429bf21d44c30378cdf493dc0d7d49e71aed72da3ee", "tests/test_analyzer.py": "46f1b31f3b7c171ef6708acb25929c11086f81dcf7e3eab1a2e3a26690a2a7f8", "tests/test_generator.py": "21f1bd121d0402d1c526362979feafce2973658d75aa7f2f246fef26feb2b478", "train_lora_local.py": "ade01bbf1eede354cf8db143e2d26b8086d07c87087630e8b21abacffc6ba265", "web/app.js": "abcbb26ba68b6811046e9d0ae152360ba9cfcd608c11a1130d1df578a4402b80"}, "lifecycle": "archived", "observed_default_branch_sha": "771e56d5c4c11c467594d7a634aa09903c5227cb", "origin_repository": "Khamel83/atlas-voice", "prompt_sha256": "96b676b6f592f373e810f1008ee13983ccdc02ebf5e73cc03161ba9070c34fbc", "repository": "Khamel83/atlas-voice", "repository_id": "R_kgDOP4R2Bw", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:04:22+00:00", "source_sha": "8fc7748e5be2dd63f6519690750beb3b3d8bd15d", "source_status": "local_commit", "visibility": "public"}
-->
