# FarmCompanion

**AI-Based Farmer Query and Advisory Support System**

FarmCompanion is a Flask application that lets farmers ask questions by typing, recording their voice, or uploading a crop photo. For example, a farmer can photograph a damaged leaf, ask “What could be causing these spots?”, and choose a language for the reply. The application saves the exchange to the farmer’s chat history.

The notebook uses **AgroNex** as an earlier project name. That name still appears in the interface and model prompt.

## Project team

B.Tech in Computer Science and Engineering (Artificial Intelligence & Machine Learning)  
SASI Institute of Technology & Engineering · Academic year 2025–2026

- Kare RajaShekar
- Ramanoju Sai Subhash
- Keerthi Sushma Sri
- Sunkavalli Bhagya Rekha

## How a question becomes an answer

```mermaid
flowchart TD
    T[Typed question] --> L[Determine source language]
    V[Voice recording] --> W[Whisper transcription]
    W --> L
    L --> E[Translate to English if needed]
    P[Crop photo] --> I[Convert to RGB and resize]
    E --> M[LLaVA generates advice]
    I --> M
    M --> R[Translate reply if needed]
    R --> U[Display reply]
    R --> H[(SQLite chat history)]
```

| Stage | Implementation |
| --- | --- |
| Capture the question | Flask accepts text, recorded audio, or a crop image. If a request includes audio, the Whisper transcript becomes the question. |
| Determine the language | The app uses Whisper’s language estimate for audio and `langdetect` for typed text. Users can override the source language. |
| Prepare the input | MarianMT translates the question into English when needed. Pillow converts an uploaded photo to RGB and resizes it to 336 × 336 pixels. |
| Generate advice | LLaVA-1.5-7B processes the question and optional image. If the farmer uploads only a photo, the app supplies a default prompt about visible crop problems. |
| Return the answer | The app translates the reply into the selected output language, which defaults to English, and saves the exchange to the signed-in user’s history. |

The web interface also supports account registration, OTP verification, profile updates, and chat history deletion. The government schemes page displays a list bundled with the application. Farmers should verify current eligibility and application details with the relevant scheme provider.

## Where the models run

```mermaid
flowchart TD
    F[Flask application] --> C[CPU]
    F --> G[CUDA GPU]
    C --> W[Whisper base]
    C --> T[MarianMT language pairs]
    G --> V[LLaVA-1.5-7B in 4-bit NF4]
```

Flask loads Whisper and LLaVA at startup. It loads and caches MarianMT models when a request needs a particular language pair. LLaVA uses 4-bit NF4 quantization to reduce GPU memory use.

## Run the notebook

Open `Project(20261224-054206).ipynb` in Google Colab or another Jupyter environment with a CUDA-capable NVIDIA GPU. The first launch needs internet access to download the model weights. Voice input also requires the FFmpeg executable on the runtime’s `PATH`.

1. **Select a GPU runtime.** Run the dependency installation cell and the CUDA memory check.
2. **Generate the application files.** Run the cells that write `app.py`, create the asset directories, and write `templates/index.html` and `static/style.css`.
3. **Configure email OTP delivery.** Set `GMAIL_USER` and `GMAIL_APP_PASSWORD` in the runtime environment before starting Flask. If email delivery is unavailable, the prototype can display a demo OTP in the interface.
4. **Start Flask.** Run the launch cell and check `flask.log`. Wait for the models to finish loading and Flask to start listening on port `8000`.
5. **Open the app.** On a local machine, visit [localhost:8000](http://localhost:8000). In Colab, supply your own ngrok token through runtime secrets and run the tunnel cell to obtain a temporary URL.
6. **Try a question.** Create a demo account and submit a text question. Then try a leaf photo or a voice recording and open chat history to review the exchange.

## Prototype limits

- **Translation coverage** depends on the MarianMT models available for each language pair. If translation fails, the app passes the original text through, so the reply may appear in a different language than requested.
- **Crop image interpretation** depends on what is visible in the photo. Disease, nutrient stress, and water damage can look similar. Confirm treatment decisions with a qualified local advisor.
- **Data persistence** depends on the runtime’s SQLite database. Resetting a temporary Colab runtime can erase accounts and chat history.
- **Public hosting** requires disabling demo OTP disclosure, configuring a private Flask session secret, and removing tunnel credentials from notebook cells and saved outputs.
- **Evaluation** requires labeled questions, recordings, and crop images. The supplied notebook contains the application code but does not include a reproducible accuracy benchmark.
## Demo link For project
**[🌱 Try the live FarmCompanion demo](https://farmcompanion-demo.onrender.com/)**

Ask a farming question, upload a crop photo, or share a voice recording.
The hosted demo uses Gemini. This repository contains our original
implementation using LLaVA, Whisper, and MarianMT.
