# Roadmap

Feuille de route pour doter ILLIMMI de son propre **modèle pédagogique LoRA** (entraîné sur de vrais professeurs) et d'une **voix neuronale humaine** hébergés sur GPU Google Colab pour les tests et démonstrations.

> [!NOTE]
> **Démo vs Production**
> Google Colab est utilisé comme banc d'entraînement LoRA et serveur de démonstration. Pour un déploiement élèves 24/7, les mêmes poids LoRA + TTS seront déployés ultérieurement sur un hébergement GPU dédié.

---

## Étape 1 — Corpus des 1 000 narrations pédagogiques certifiées IA

- [x] Ingestion résiliente des transcriptions brutes YouTube (`raw_transcript_ingester.py` : 3 niveaux + fallback audio original `fr` / Whisper local + garde anti-boucle).
- [x] Réécriture pédagogique intégrale et certification indépendante par agents IA selon `layer1_planner_system.md` et `layer2_audio_system.md` (épellation géométrique `A B C D`, ancrages visuels, `erreur_frequente`, zéro LaTeX/bruit).
- [x] Verrou qualité strict (`agent_certified: true` obligatoire, `0` raccourci regex) + **16 / 16 tests verts** (`test_pedagogy_pipeline.py`).
- [x] Export Chat SFT JSONL compatible Unsloth / TRL (`pedagogy_1000_lora.jsonl`, `pedagogy_layer1_planner_lora.jsonl`, `certified_hc_exemplars_lora.jsonl`, `illimmi_lora_combined.jsonl`, splits train/val `5 %`).
- [x] Synchronisation automatisée sur Google Drive (`ILLIMMI_LoRA_Datasets`, checksums SHA-256).
- [ ] **Montée en charge vers `1 000 / 1 000` cours certifiés IA** à la cadence de **50 cours / jour** — *actuellement `100 / 1 000` (200 exemples SFT)*.

---

## Étape 2 — Notebook Colab 1 : Fine-tuning LoRA

- [ ] Notebook `.ipynb` clé en main sous **Unsloth** (compatible GPU T4 / L4 / A100).
- [ ] Montage de Google Drive et chargement du dataset certifié.
- [ ] Fine-tuning LoRA d'un modèle open-source francophone (ex. **Qwen 2.5 / Qwen 3** ou **Gemma 3**).
- [ ] Sauvegarde des poids LoRA sur Google Drive.

---

## Étape 3 — Notebook Colab 2 : Serveur de démo (LLM LoRA + TTS humain)

- [ ] Chargement du modèle LLM + adaptateur LoRA depuis Google Drive.
- [ ] Benchmark rapide et intégration d'un **TTS français naturel** sur GPU (ex. **Fish Speech**, **Chatterbox** ou **XTTS-v2** sur des cours de mathématiques).
- [ ] Exposition d'une API FastAPI + tunnel HTTPS temporaire (`cloudflared` / `ngrok`) connectée à `illimmi_app` pour la vidéo démonstrative.

---

Suivi source dans [`roadmap.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/roadmap.md).
