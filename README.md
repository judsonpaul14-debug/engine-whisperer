# engine-whisperer
Offline acoustic engine diagnostics in Tamil, Hindi, and English
# Engine Whisperer 🏍️🔧
**A mechanic's ear in every owner's pocket — offline, acoustic engine diagnostics in Tamil, Hindi, and English.**

---

## 1. The Problem
Experienced garage mechanics diagnose internal combustion engines by ear—listening for subtle rhythmic shifts that indicate misfires, detonation knock, loose timing chains, or worn bearings. However:
* **Vehicle owners and second-hand buyers** cannot distinguish genuine mechanical wear from an inflated repair quote.
* **No OBD-II Port:** The vast majority of two-wheelers and older budget cars in India lack standardized onboard diagnostic (OBD) ports or affordable consumer scanners.
* **Language & Literacy Barriers:** Existing diagnostic tools output raw fault codes and technical jargon inaccessible to everyday riders and drivers.

## 2. Target Users
* **Two-Wheeler & Car Owners:** Routine health checks and post-service verification across India.
* **Second-Hand Vehicle Buyers:** Quick, non-invasive engine health screening during test rides before purchasing.
* **Independent Local Garages:** Objective before-and-after acoustic reports to build customer trust.

---

## 3. How It Works (User Flow)
1. **8-Second Acoustic Capture:** Hold the phone ~30 cm from a warm, idling engine for 8 seconds. A 1-second pre-check meter prevents microphone clipping or excessive wind/traffic interference.
2. **RPM & Fault Detection:** On-device DSP estimates engine RPM and normalizes frequency harmonics into **engine orders** to flag likely:
   * Ignition / combustion **misfire**
   * Pre-ignition / detonation **knock**
   * **Belt or timing chain** slack/whine
   * **Bearing** wear noise
3. **Personalized Baseline Comparison:** Compares the live recording against that specific vehicle's own healthy acoustic signature (recorded once right after servicing), eliminating false positives across different engine displacements and cylinder counts.
4. **Honest Confidence Gating:** If background traffic, wind, or signal entropy exceeds safe thresholds, the app outputs **"Not sure — please re-record"** instead of guessing.
5. **Multilingual Voice & Zero-Install Report:** Explains the diagnosis aloud in plain **Tamil, Hindi, or English**, and generates a self-contained shareable report link that any mechanic or buyer can open in a browser without installing an app.

---

## 4. Technical Architecture & Device Scaling

Built with the **iQOO 16** as the hero flagship device while degrading gracefully to older and budget Android phones—100% offline with zero external hardware.

| Pipeline Stage | Flagship Tier (iQOO 16 — Snapdragon 8 Elite Extreme Gen 6) | Fallback Tier (Older / Budget Android Devices) |
| :--- | :--- | :--- |
| **Audio Capture** | 48 kHz / 24-bit PCM via multi-mic beamforming to suppress roadside traffic | 16 kHz / 16-bit mono PCM (`VOICE_RECOGNITION` audio source) |
| **DSP & RPM Tracking** | Real-time STFT + Harmonic Product Spectrum + Engine-Order normalization | Low-pass autocorrelation (50–400 Hz band) + FFT peak tracking |
| **Acoustic Inference** | Quantized INT8 1D-CNN / Conformer running on the Hexagon NPU (~5–10 ms/frame) | Lightweight MobileNetV2 / Mel-spectrogram TinyML model on CPU (<150 ms) |
| **Baseline Matching** | Dynamic Time Warping (DTW) + cosine similarity across idle/rev sweeps | Spectral centroid & MFCC distance at steady warm idle |
| **Visualization & UX** | 120+ fps live harmonic waterfall on the 6.85" 2K 165 Hz AMOLED display + neural TTS | Static harmonic bar readout + Android system `TextToSpeech` (Tamil/Hindi/English) |

---

## 5. Planned Repository Structure

```text
engine-whisperer/
├── android-app/                  # Kotlin + Jetpack Compose mobile client
│   ├── audio/                    # AudioRecord PCM capture, clipping guard & SNR gate
│   ├── dsp/                      # STFT, Harmonic Product Spectrum RPM estimator & order tracking
│   ├── ml/                       # INT8 TFLite / QNN Hexagon NPU & CPU fallback inference
│   ├── baseline/                 # Local SQLite/Room vehicle acoustic fingerprint store
│   └── tts/                      # Tamil, Hindi & English plain-language voice explainer
├── ml-training/                  # Acoustic dataset preprocessing, augmentation & quantization
│   ├── features/                 # Log-Mel spectrogram & engine-order feature extraction
│   └── export/                   # INT8 post-training quantization scripts
├── web-report/                   # Zero-install static viewer decoding URL-encoded JSON payloads
└── docs/                         # System architecture & acoustic benchmark notes
