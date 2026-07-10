# Physiological Stress Detection & Intervention Agent

A closed-loop system that processes real-time wearable biosensor data (electrodermal activity / EDA) to detect physiological stress states and autonomously trigger personalized interventions — built end-to-end from signal-processing prototype to an interactive browser demo.

![Demo walkthrough: baseline monitoring, an autonomous low-arousal intervention, and the tonic/phasic signal decomposition view](docs/demo.gif)

*Left to right: (1) baseline established, agent monitoring quietly; (2) agent autonomously detects sustained low arousal and opens a supportive conversation; (3) Escalation Protocol view with a trusted contact configured for safety escalation; (4) Live Monitoring view showing the real-time arousal readout and alert-threshold status; (5) Signal Analysis view showing the Butterworth-filtered tonic/phasic decomposition with a live time cursor. Captured from the real app running against a WESAD subject recording; subject demographic fields are masked.*

## What it does

1. **Signal decomposition** — a 4th-order Butterworth filter pipeline (prototyped in Python with `scipy.signal`, then re-implemented from scratch in vanilla JavaScript for the browser) separates the raw EDA signal into:
   - **Tonic** component (slow-moving baseline arousal)
   - **Phasic** component (fast transient responses)
2. **Autonomous decision logic** — a rolling 10-minute baseline plus multi-condition statistical rules detect three states:
   - Sustained stress (> 2 SD above baseline for 30+ seconds)
   - Low arousal (< 1.5 SD below baseline)
   - Signal instability (coefficient of variation > 0.15 over a 15-second window)
3. **Conversational intervention agent** — a state-machine-driven chat agent engages the user when a state is detected, offering evidence-based coping techniques (4-4-6 guided breathing, 5-4-3-2-1 grounding), with optional voice guidance via the Web Speech API.
4. **Safety escalation** — trusted-contact notifications with severity-based messaging for higher-risk states.
5. **Visualization** — an interactive Plotly.js chart replays the raw / tonic / phasic signal with a synced time cursor.

## Data

This project uses the [WESAD dataset](https://ubi29.informatik.uni-siegen.de/usi/data_wesad.html) (Wearable Stress and Affect Detection), a public multimodal physiological dataset collected with RespiBAN and Empatica E4 sensors.

> Schmidt, P., Reiss, A., Duerichen, R., Marberger, C., & Van Laerhoven, K. (2018). *Introducing WESAD, a multimodal dataset for Wearable Stress and Affect Detection.* ICMI 2018.

The dataset is licensed for non-commercial scientific use only, so the raw signal files and per-subject readme files are **not included in this repository** (see `.gitignore`). To run the demo locally:

1. Download WESAD from the official source above.
2. Extract a subject's EDA signal into `EDA/subject_eda.csv` (two metadata lines — Unix start timestamp, sample rate in Hz — followed by one raw EDA value per line).
3. Extract the subject's study questionnaire into `readme/subject_readme.txt`.
4. Serve the folder locally (e.g. `python3 -m http.server`) and open `index.html` — it fetches both files at runtime and has no backend.

## Tech stack

- **Signal processing prototype**: Python, pandas, `scipy.signal`, matplotlib (`EDA.ipynb`)
- **Browser implementation**: vanilla JavaScript (no framework, no dependencies for the DSP/decision logic), Plotly.js for visualization, Web Speech API for voice guidance
- No backend — fully static, client-side application

## Disclaimer

This is an independent research/demonstration prototype only. It is not a validated medical device and should not be used for clinical decision-making.
