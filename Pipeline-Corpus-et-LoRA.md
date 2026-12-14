# Pipeline Corpus & Fine-Tuning LoRA

L'objectif du corpus ILLIMMI est d'entraîner un **LLM open-source spécialisé en pédagogie orale (LoRA)** à partir de **vrais professeurs** plutôt que de résumés synthétiques génériques.

---

## Philosophie : 100 % certifié par agents IA (zéro raccourci regex)

Pour atteindre **1 000 cours de lycée** sans goulot d'étranglement visuel, la fabrication du corpus est découplée en mode **« Pédagogie seule »** (sans générer `.hc` ni PNG pour les 1 000 cours) :

```mermaid
flowchart LR
    A["Transcriptions brutes des profs<br/>(raw_transcript_ingester.py)"] --> B["Rédaction multi-agents<br/>(Layer 1 Plan + Layer 2 Oral)"]
    B --> C["Audit & Certification IA<br/>(agent_certified: true)"]
    C --> D["Export SFT Unsloth / TRL<br/>(export_pedagogy_lora.py)"]
    D --> E["Synchro Google Drive<br/>(sync_pedagogy_drive.py)"]
```

### Exigences strictes de certification (`layer2_audio_system.md`)
Chaque cours est lu, réécrit puis audité indépendamment avant de recevoir `agent_certified: true` :

1. **Fidélité pédagogique intégrale** : préservation de tous les exemples, démonstrations et nuances du professeur (aucun résumé télégraphique).
2. **Phonétique orale prête pour TTS** :
   - Aucun code LaTeX (`$`, `\frac`, `\vec`), aucun Markdown (`**`, `#`), aucun opérateur brut (`<=`, `=>`).
   - Épellation explicite des notations géométriques : `ABCD` → **`A B C D`**, `$\triangle ABC$` → **`triangle A B C`**, `[AB]` → **`segment A B`**, `(AB)` → **`droite A B`**, `$\overrightarrow{AB}$` → **`vecteur A B`**.
3. **Ancrages visuels explicites** : au moins 4 formulations guidant l'œil sur le tableau (*« traçons... »*, *« plaçons... »*, *« regardons... »*).
4. **Structure pédagogique rigoureuse** : exemple concret avant toute définition formelle, plus une section `erreur_frequente` nommant explicitement le piège classique d'examen.
5. **Anonymisation totale** : suppression des noms de chaînes/créateurs et de tout bruit plateforme (*« abonne-toi »*, *« dans cette vidéo »* → *« dans ce cours »*).

---

## État actuel du dataset

| Indicateur | Valeur actuelle |
| :--- | :--- |
| **Cours certifiés par agents IA** | **`100 / 1 000`** (`45` cours certifiés + `55` réécrits & certifiés depuis YouTube) |
| **Matières couvertes** | `83` Mathématiques · `14` Physique-Chimie · `3` Français |
| **Volume textuel propre** | `154 790` mots (moyenne `1 547,9` mots / cours) |
| **Exemples SFT exportés** | **`200`** (`100` narrations orales + `55` plans Layer 1 + `45` exemplaires `.hc` certifiés) |
| **Cadence de montée en charge** | **50 cours certifiés / jour** jusqu'à `1 000 / 1 000` |
| **Suite de tests qualité** | `16 / 16` tests verts (`test_pedagogy_pipeline.py`) |

---

## Commandes utiles (`corpus_illimmi_1000/tools/`)

```powershell
# 1. Ingérer des transcriptions brutes françaises (résilient anti-429 avec fallback audio + Whisper)
python corpus_illimmi_1000/tools/raw_transcript_ingester.py --limit 50

# 2. Exporter les datasets JSONL Chat SFT (uniquement les cours agent_certified: true)
python corpus_illimmi_1000/tools/export_pedagogy_lora.py --val-ratio 0.05 --rebuild-progress

# 3. Exécuter la suite de vérification (verrou agent_certified + filet phonétique)
python -m unittest corpus_illimmi_1000/tools/test_pedagogy_pipeline.py -v

# 4. Synchroniser les JSONL et le manifeste SHA-256 vers Google Drive
python corpus_illimmi_1000/tools/sync_pedagogy_drive.py --only-pedagogy --folder-name ILLIMMI_LoRA_Datasets
```

Les fichiers JSONL (`.jsonl`) sont exclus de Git via `.gitignore` et archivés sur Google Drive avec leur manifeste de contrôle [`pedagogy_dataset_manifest.json`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/corpus_illimmi_1000/training_data/pedagogy_dataset_manifest.json).
