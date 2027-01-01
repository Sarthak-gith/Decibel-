# P1 ML Engine Context

Updated: 2026-10-05

## Current repository state

- Current checkout: `develop` at `40c9a00` (`merge: integrate real ML engine`).
- P1 handoff commit: `7916db9507d182b6eff09c0c963519a99fcf6f1d` (`feat(engine): complete real ML engine handoff`). It is an ancestor of current `develop` and is also present on `feature/ml-engine` / `origin/feature/ml-engine`.
- The P1 handoff commit changed only `engine/engine.py` and added `engine/README.md`.
- `server/`, `web/`, and `shared/protocol.md` were not modified by the P1 handoff commit.
- The current workspace also has an untracked `notebooks/kaggle_asvspoof2019_la_eval.ipynb` from the evaluation-preparation step. It was not included in the P1 handoff commit. No ASVspoof evaluation has been run and no dataset was downloaded.

## P1 phase history

| Commit | Phase |
| --- | --- |
| `50f39b1` | Prepare the cloud audio-tower export workflow. |
| `283c62b` | Add the self-contained Colab export notebook. |
| `6d0494b` | Resolve and pin the exact Hugging Face model revision. |
| `fa26001` | Accept both supported Gemma processor config filenames in the importer. |
| `15ac915` | Add the real local TrueVoice inference engine. |
| `9ee2f79` | Add labeled test-pack evaluation tooling. |
| `23867c1` | Add inference parity verification against the TrueVoice reference path. |
| `7916db9` | Complete the P1 real-engine/P2 handoff and document clean-clone setup. |

## Engine contract and P2 integration

P2's `origin/develop` integration imports `DecibelEngine()` from `engine.engine` in real mode and calls `predict(audio)`. The real class loads the exported `Gemma4AudioModel` tower and frozen classifier head. `Engine` remains an alias for compatibility with existing P1 scripts. P2's explicit `DECIBEL_FAKE=1` development path imports `FakeEngine`; it is separate from real inference.

`DecibelEngine.predict(audio)` requires a one-dimensional mono NumPy `float32` array sampled at 16 kHz, finite values in `[-1, 1]`, and 1.5 to 29 seconds of audio. The normal server window is 48,000 samples (3 seconds). It returns:

- `p_fake`
- `fake_probability`, equal to `p_fake`
- `verdict`, `Fake` when `p_fake >= 0.5`, otherwise `Real`
- `confidence`, equal to `max(p_fake, 1 - p_fake)`
- `latency_ms`

The engine loads only the local exported audio tower with `local_files_only=True`; it does not load the full Gemma multimodal parent checkpoint. Once assets are installed locally, no `HF_TOKEN` or Hugging Face download is required.

## Exported assets and installation

The out-of-Git bundle is `decibel_truevoice_assets.zip`. The asset files are intentionally excluded from Git. The importer validates manifest sizes and SHA-256 hashes and installs the contents at:

```text
engine/assets/truevoice/
```

Required bundle contents:

- `manifest.json`
- `audio_tower/config.json`
- `audio_tower/model.safetensors`
- `classifier_head.pt`
- `processor/chat_template.jinja`
- `processor/processor_config.json`
- `processor/tokenizer.json`
- `processor/tokenizer_config.json`

From a clean clone, run from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install --index-url https://download.pytorch.org/whl/cu130 "torch==2.11.0+cu130"
python -m pip install "transformers==5.18.0" "accelerate==1.15.0" "safetensors==0.8.0" "huggingface-hub==1.33.0" numpy
python scripts/import_truevoice_assets.py decibel_truevoice_assets.zip
```

For Linux/macOS, use `source .venv/bin/activate` in place of the PowerShell activation command. The four versions recorded in the asset manifest are torch `2.11.0+cu130`, Transformers `5.18.0`, safetensors `0.8.0`, and huggingface-hub `1.33.0`. Accelerate `1.15.0` is additionally needed by the engine's low-memory/device-map loader.

More detail is in [engine/README.md](../engine/README.md).

## Real-engine verification completed

The local `decibel_truevoice_assets.zip` was imported to a temporary validation directory and its seven manifest-listed files passed size/hash validation. The engine was then instantiated with that directory and `device="cuda:0"` on the local RTX 3050. The instantiated tower class was `Gemma4AudioModel`.

Two consecutive calls succeeded with a 48,000-sample zero-valued float32 input at 16 kHz. Both produced `p_fake=1.0`, `fake_probability=1.0`, verdict `Fake`, and confidence `1.0`. Latencies were approximately 741.57 ms for the first call and 42.46 ms for the second. This verifies the inference path and repeat calls on a synthetic input; it is not an accuracy measurement.

The local `.venv` had torch `2.14.1+cu130` rather than the manifest's `2.11.0+cu130`. An attempt to install the pinned wheel failed with `OSError: [Errno 28] No space left on device`. The smoke run therefore used torch `2.14.1+cu130`; Transformers `5.18.0`, safetensors `0.8.0`, huggingface-hub `1.33.0`, and Accelerate `1.15.0` matched. The clean-clone instructions pin the manifest torch version.

## Evaluation status and remaining work

- No ASVspoof dataset or audio was downloaded locally.
- `notebooks/kaggle_asvspoof2019_la_eval.ipynb` was prepared to use Kaggle's public ASVspoof 2019 dataset plus a private asset input. It validates the inputs and protocol partitions, runs a five-file DEV smoke test, scores fixed 2,000-trial DEV and EVAL subsets, selects the F1 threshold from DEV only, and saves score files and summary outputs.
- The Kaggle notebook has not been run. There are no ASVspoof scores, threshold, or benchmark metrics to report. Any future results must be labeled **ASVspoof 2019 LA subset evaluation**, not a Decibel real-world test-pack result.
- The Kaggle notebook is untracked in the current checkout and was intentionally omitted from the P1 handoff commit.
