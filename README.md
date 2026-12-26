# Audio Intelligence MVP

An audio-analysis prototype that detects music, speech and mixed-content time segments, provides tentative instrument labels, transcribes speech with Whisper and exports structured results.

**Engineering focus:** Audio signal processing · Speech recognition · Heuristic classification · Flask · Structured inference output

## Architecture

```mermaid
flowchart LR
    A[Audio file] --> B[Decode, resample, mono conversion]
    B --> C[Spectral features and segment smoothing]
    C --> D[Speech segments]
    C --> E[Music segments]
    D --> F[Whisper transcription]
    E --> G[Heuristic instrument labeling]
    E --> F
    F --> H[Mixed-content detection and structured summary]
    G --> H
    H --> I[JSON output and web interface]
```

- **Preprocessing:** librosa-based audio processing; the default target sample rate is 16 kHz.
- **Segmentation:** spectral centroid, rolloff, zero-crossing rate and energy features, with temporal smoothing and merging of adjacent regions.
- **Instrument estimates:** heuristic classification using audio features; these are tentative labels rather than a validated trained instrument model.
- **Transcription:** OpenAI Whisper model loaded locally, configurable from tiny to large.
- **Interfaces:** Flask web application, CLI, demo script and visualization utility.

This is audio segmentation and labeling, not isolated source separation into individual audio tracks.

## Run locally

Use an isolated Python environment with the dependencies in [requirements.txt](requirements.txt). FFmpeg and a first-time model download may be needed.

```bash
git clone https://github.com/udaykiran1402/audio-intelligence-MVP.git
cd audio-intelligence-MVP
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` on Windows PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
pip install -r requirements.txt
python app.py
```

Open the local Flask address shown in the terminal. For a CLI test using your own permitted audio:

```bash
python main.py --input sample.wav --output outputs/results.json --model base --device cpu
```

Use `python main.py --help` to inspect available parameters. The repository also provides `demo.py` and `visualize.py`; see [SETUP.md](SETUP.md) for details.

## Output and demonstration

[Sample structured JSON](sample_output.json) illustrates the output schema, including segment types and timestamps, instrument estimates, transcripts and aggregate duration statistics. It is an example, not a measured accuracy result.

The CLI and web interface are useful for podcast indexing, accessibility transcripts and media analysis. Only use recordings you are authorized to process.

## Repository guide

| Path | Purpose |
|---|---|
| `src/preprocessor.py` | Audio loading and normalization |
| `src/segmenter.py` | Feature-based segmentation |
| `src/instrument_classifier.py` | Heuristic label suggestions |
| `src/transcriber.py` | Whisper speech recognition |
| `src/pipeline.py` | End-to-end inference and summary |
| `main.py`, `app.py` | CLI and web interface |
| `demo.py`, `visualize.py` | Demonstration and visualization |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Design notes |

## Evaluation and limitations

No independently reproduced accuracy or hardware benchmark is included here. Instrument heuristics can confuse similar timbres; transcription quality varies with language, noise and overlap; heuristic mixed-content detection may misclassify music with vocals. For evaluation, use appropriately licensed/consented labeled recordings and measure segment classification, boundary error, instrument precision/recall, transcription word error rate and real-time processing factor on documented hardware.

This is an MVP, not a production-ready speech or music analysis service. Any deployment must protect uploads and transcripts, impose file limits, and validate output.

**Repository provenance:** GitHub identifies this repository as a fork. The upstream relationship and original history are preserved.
