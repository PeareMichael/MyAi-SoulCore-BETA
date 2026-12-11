# MyAI – The Brain

Independent master copy of the original MyAI Soul mind core, extracted from the existing MyAi-soul implementation.

This repository contains the mind only: language-model boundary, orientation, personality foundation, memory, retrieval, conversation orchestration, persistence, and tests. It contains no Android UI, face, voice, or body.

## Baseline
- Imported from MyAi-soul, preserving the original implementation.
- Package version: 0.0.1.
- Python 3.10+.
- Optional local GGUF inference through llama-cpp-python.
- No cloud inference or API key.

## Run
```bash
python -m venv .venv
pip install -e ".[test]"
pytest
python -m soul
```

For local GGUF inference:
```bash
pip install -e ".[local]"
python -m soul --model /absolute/path/to/model.gguf
```

## Preservation
This is a separate master from MyAI – The Foundation and the source MyAi-soul repository. Do not overwrite either source. Every significant change must receive a new version and retain prior releases.

## Honest limitations
The demo model is a wiring fallback, not genuine AI conversation. A compatible local GGUF model must be supplied. The current memory retrieval is keyword-based. This is a core prototype, not an autonomous or conscious system.
