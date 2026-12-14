# Architecture Système

ILLIMMI repose sur une **architecture microservices découplée** : la génération IA (narration, audio, script `.hc`, contrôle visuel) est isolée du moteur de rendu graphique déterministe écrit en Flutter.

---

## Vue d'ensemble

```mermaid
graph TD
    Client["Client Flutter (illimmi_app)"] <-->|"HTTP REST / JWT"| UserService["user-service :8081"]
    Client <-->|"HTTP REST / Job Store"| Orchestrator["generation-orchestrator :8080"]

    Orchestrator -->|"TTS & Alignement Whisper"| AudioService["audio-service :8082"]
    Orchestrator -->|"Graphiques Python"| PlotService["plot-service :5000"]
    Orchestrator -->|"Captures Headless PNG"| BoardRender["board-render-service :5001"]
    Orchestrator -->|"Interface LlmClient"| LLM["LLM (Gemini / OpenAI / LoRA)"]

    BoardRender -->|"Harnais Flutter"| ClientCode["Moteur de rendu illimmi_app"]
```

---

## Rôle des composants

| Composant | Technologie | Port | Responsabilité |
| :--- | :--- | :---: | :--- |
| **`illimmi_app`** | Flutter / Dart (`CustomPainter`, `flutter_math_fork`) | — | Parseur `.hc` (`HypercourseParser`), index temporel (`FamilyForest`) et lecture fluide à 60 FPS (`CoursePlayer`). |
| **`generation-orchestrator`** | Dart (`shelf`) | `8080` | Orchestre le pipeline IA (narration, génération `.hc`, boucle de vérification visuelle) via l'interface abstraite `LlmClient`. |
| **`user-service`** | Dart + SQLite | `8081` | Authentification JWT et historique optionnel des cours. |
| **`audio-service`** | Dart + Piper TTS + Whisper | `8082` | Synthèse vocale locale (`fr_FR-siwis-medium.onnx`) et alignement acoustique mot-à-mot (`NarrationSttAligner`). |
| **`plot-service`** | Python / FastAPI | `5000` | Génération de graphiques scientifiques Matplotlib / Plotly en HTML/SVG. |
| **`board-render-service`** | Dart / Flutter Headless | `5001` | Exécute le vrai `BoardPainter` de `illimmi_app` pour capturer des PNG de contrôle. |

---

## Flux de génération d'un cours

```mermaid
sequenceDiagram
    autonumber
    actor User as Élève
    participant App as illimmi_app
    participant Orch as Orchestrator (:8080)
    participant LLM as LLM
    participant Audio as audio-service (:8082)
    participant Render as board-render-service (:5001)

    User->>App: Question ("Explique-moi les dérivées")
    App->>Orch: POST /courses/generate
    Orch-->>App: { jobId, status: "narrating" }

    Orch->>LLM: Génère la narration orale (phonétique TTS)
    LLM-->>Orch: Texte parlé fluide sans LaTeX brut
    Orch->>Audio: POST /narrate
    Audio-->>Orch: audio.wav + timeline mot-à-mot (<start>mot<end>)

    loop Max 3 passes de vérification visuelle
        Orch->>LLM: Génère le script Hypercourse (.hc)
        LLM-->>Orch: Script .hc
        Orch->>Render: POST /render (captures Pre-Erase)
        Render-->>Orch: 1 PNG par scène (N = count(erase) + 1)
        Orch->>LLM: Vérification multimodale des PNG
        LLM-->>Orch: Validé ou correctifs de placement
    end

    App->>Orch: GET /courses/:id/status
    Orch-->>App: { script, audioUrl }
    App->>App: Lecture synchronisée sur le tableau blanc
```

---

## Vérification visuelle *Pre-Erase* (World Model)

Un LLM écrivant un script à l'aveugle ne voit pas la taille réelle des formules KaTeX. Pour garantir un tableau lisible :

1. **Captures optimales** : le cours est découpé en scènes délimitées par chaque `erase`. Une seule image est capturée juste avant l'effacement, soit $N_{\text{images}} = \text{count}(\text{erase}) + 1$.
2. **Synchronisation intangible** : lors d'une correction visuelle, le modèle peut ajuster coordonnées, tailles, couleurs ou retours à la ligne, mais **ne modifie jamais le timestamp `start`** afin de préserver l'alignement exact avec la voix.

---

Pour les spécifications complètes côté code, voir [`docs/ARCHITECTURE.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/docs/ARCHITECTURE.md) et [`docs/AI_PIPELINE.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/docs/AI_PIPELINE.md).
