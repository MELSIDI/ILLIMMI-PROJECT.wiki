# Guide de démarrage local

Ce guide couvre l'installation et le lancement complet d'ILLIMMI sur votre poste de développement.

---

## Prérequis

| Composant | Recommandation |
| :--- | :--- |
| **Système** | Windows 10/11 (recommandé pour `audio-service` natif), Linux ou macOS |
| **Flutter / Dart** | Flutter 3.x / Dart 3.x |
| **Audio local** | `ffmpeg` dans le `PATH`, Piper TTS et `whisper.cpp` ([archive Windows x64 `whispercpp_win64_bin.zip` sur Drive](https://drive.google.com/file/d/1pmrFs-YmT8CEQl1x3w7CwJkRi5egHpIw/view?usp=sharing) + modèle `ggml-small.bin` — voir [`docs/LOCAL_AUDIO_SETUP.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/docs/LOCAL_AUDIO_SETUP.md)) |
| **Docker** | Docker Desktop + Docker Compose v2+ |
| **Clé API IA** | `GEMINI_API_KEY` (ou `OPENROUTER_API_KEY` / client compatible `LlmClient`) |

---

## 1. Configuration (`.env`)

Copiez `.env.example` en `.env` à la racine du dépôt et renseignez vos clés :

```bash
GEMINI_API_KEY="votre_cle_gemini"
GEMINI_MODEL="gemini-2.5-flash"
AUTH_JWT_SECRET="change_moi_en_production"

AUDIO_SERVICE_URL="http://localhost:8082"
USER_SERVICE_URL="http://localhost:8081"
PLOT_SERVICE_URL="http://localhost:5000"
BOARD_RENDER_SERVICE_URL="http://localhost:5001"
```

---

## 2. Lancement rapide (Windows)

Un seul script lance automatiquement les services natifs et la stack Docker :

```powershell
.\start.ps1
```

*(ou double-cliquez sur `start.bat`)*

---

## 3. Lancement manuel étape par étape

```powershell
# Terminal 1 — audio-service (:8082)
cd services/audio-service ; dart pub get ; dart run bin/server.dart

# Terminal 2 — user-service (:8081)
cd services/user-service ; dart pub get ; dart run bin/server.dart

# Terminal 3 — Stack Docker (generation-orchestrator :8080, plot-service :5000, board-render-service :5001)
docker compose up --build

# Terminal 4 — Application Flutter
cd illimmi_app ; flutter pub get ; flutter run -d windows
```

---

## 4. Vérification & Tests

### Healthchecks des services
```bash
curl http://localhost:8080/health   # generation-orchestrator
curl http://localhost:8081/health   # user-service
curl http://localhost:8082/health   # audio-service
curl http://localhost:5000/health   # plot-service
curl http://localhost:5001/health   # board-render-service
```

### Tests automatisés
```powershell
# Tests du pipeline corpus & export LoRA (Python)
python -m unittest corpus_illimmi_1000/tools/test_pedagogy_pipeline.py -v

# Tests de l'orchestrateur (Dart)
cd services/generation-orchestrator ; dart test

# Tests du client Flutter
cd illimmi_app ; flutter test
```

Documentation complète : [`docs/DEVELOPMENT_GUIDE.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/docs/DEVELOPMENT_GUIDE.md).
