# DECIBEL

DECIBEL is an experimental browser dashboard and local service for screening live audio for signs of synthetic speech. It streams microphone or shared-tab audio to a local Gemma 4 audio-tower model and displays a rolling fake-voice score.

**Treat the result as an experimental signal, not proof of identity.** The current exported model has not been validated on a representative real-world test set. A high score can be a false positive.

## What is in this repository

- `web/` — Next.js dashboard with live audio, scripted mock demo, recorded replay, risk timeline, event feed, and incident export.
- `server/` — FastAPI WebSocket service. It receives 16 kHz mono PCM, evaluates rolling audio windows, and sends scores to the dashboard.
- `engine/` — local Gemma audio tower and classifier wrapper. Model assets are installed separately and are excluded from Git.
- `scripts/` — import/export, parity, and labeled-pack evaluation utilities.
- `notebooks/` — original TrueVoice training/demo notebooks and an ASVspoof evaluation-preparation notebook.
- `tools/` — WebSocket helpers and telemetry replay.
- `shared/protocol.md` — browser/server audio and message contract.

The older Colab Gradio demo is in `notebooks/truevoice_demo.ipynb`; it is separate from the current DECIBEL dashboard.

## Run locally on Windows

### 1. Install the Python service and model assets

Use the Python and ML package versions documented in [engine/README.md](engine/README.md). The real engine expects the exported bundle `decibel_truevoice_assets.zip`, supplied separately from Git. After installing the documented dependencies, import the bundle from the repository root:

```powershell
python scripts/import_truevoice_assets.py decibel_truevoice_assets.zip
```

The imported files should be under `engine/assets/truevoice/`. Once installed, inference loads these local files and does not need a Hugging Face token.

### 2. Start the backend

From the repository root, with the Python environment activated:

```powershell
python -m uvicorn server.main:app --host 127.0.0.1 --port 8000
```

Check `http://127.0.0.1:8000/health`. The real service should return `{"engine":"DecibelEngine"}`.

### 3. Start the dashboard

In a second terminal:

```powershell
cd web
npm install
npm run dev
```

Open `http://localhost:3000`, choose **Live audio**, choose **Microphone** or **Tab audio**, then press **Start**. For tab capture, select the tab and enable **Share tab audio** in the browser prompt.

## Modes and data flow

- **Mock demo** plays a fixed scripted sequence. Its scores are placeholders and do not come from the model.
- **Live audio** sends microphone or shared-tab PCM to `ws://localhost:8000/stream`. The server makes predictions from rolling 3-second windows about once per second. The `p_fake` value is the model's score; it is not currently calibrated as a real-world probability.
- **Recorded replay** reads an existing JSONL session with `python tools/replay.py logs/session.jsonl` and serves it on port 8001. Runtime logs are local and are not included in Git.

The optional scam-intent panel uses browser speech recognition and a local Ollama model. It is separate from voice authenticity scoring.

## Model status and validation

The classifier was trained as a linear probe over ASVspoof 2019 LA data. Older TrueVoice notebooks report an evaluation on ASVspoof 2021 LA, but that result is not evidence that this exported model performs reliably on YouTube, browser-tab playback, phone calls, or current voice-cloning systems. The current local engine has passed synthetic inference smoke checks; that only verifies that the model runs.

Before treating DECIBEL as a detector, evaluate it on labeled audio that represents its intended use. Keep calibration and final test speakers, sources, and fake-voice generators separate. The evaluation must reproduce live inference's rolling 3-second windows, select a decision threshold only on calibration data, and report false-positive and false-negative rates on a held-out test set. The existing `scripts/evaluate_truevoice.py` evaluates whole clips and selects/reports a threshold on the same manifest, so it is useful for exploration but is not yet a valid independent live calibration workflow.

## Future target

1. **Build a representative labeled test set.** Include ordinary human speech and deepfakes across speakers, generators, microphones, browser-tab playback, and common codecs.
2. **Add streaming-aware calibration and evaluation.** Match the live window/hop behavior, tune a threshold on a calibration split, then report false alarms and missed fakes on a speaker/source-separated holdout set.
3. **Make uncertainty clear in the UI.** Show when a score is experimental or unstable, distinguish low audio quality from a model verdict, and avoid presenting an unvalidated score as a definitive identity check.
4. **Improve real-world coverage.** Add languages, accents, recording conditions, and generators only after measuring performance for each group and condition.
5. **Keep privacy and operations explicit.** Document audio/transcript handling, keep local inference as the default, and make model/backend health visible before a live session starts.

## Achievement

🥈 **2nd Place — Android Club VIT Chennai Hacktoberfest 2026 Hack Day**

Recognized in the **Best Use of Gemma 4** track.

## License

The source code is licensed under MIT. The original TrueVoice notebooks and third-party models, datasets, and libraries remain subject to their respective licenses.
