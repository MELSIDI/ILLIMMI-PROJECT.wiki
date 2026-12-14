# ILLIMMI

> **Transformer une simple question (*« Explique-moi les dérivées »*) en un cours oral synchronisé sur un tableau blanc vectoriel animé.**

ILLIMMI est une plateforme open-source (licence MIT) de génération et de rendu déterministe de cours interactifs pour le lycée (Mathématiques, Physique-Chimie, Français, Anglais).

---

## Pourquoi ILLIMMI est différent

Plutôt que de générer des pixels vidéo lourds et imprécis, ILLIMMI sépare strictement **la pédagogie** et **la mise en scène déterministe** :

```mermaid
flowchart LR
    A["Prompt élève"] --> B["Narration orale pédagogique"]
    B --> C["Voix TTS + Alignement Whisper"]
    C --> D["Script Hypercourse (.hc)"]
    D --> E["Vérification visuelle Pre-Erase"]
    E --> F["Rendu 60 FPS Flutter (illimmi_app)"]
```

- **Léger et net à toute résolution** : un cours complet tient dans un fichier texte `.hc` de quelques Ko + une piste audio `.wav`, rendus en vectoriel + KaTeX à 60 FPS.
- **Synchronisation mot-à-mot** : chaque formule, courbe ou flèche apparaît exactement au moment où le professeur la prononce.
- **Vérification visuelle (World Model)** : le moteur Flutter capture le vrai tableau avant chaque effacement (`erase`) pour détecter et corriger automatiquement les chevauchements ou débordements.
- **Pédagogie de vrais professeurs** : un corpus ouvert de cours certifiés par agents IA permet d'entraîner des modèles LoRA dédiés à l'explication orale naturelle.

---

## Explorer la documentation

| Page | Contenu |
| :--- | :--- |
| **[[Architecture|Architecture]]** | Microservices, flux de données, matrice des ports et vérification visuelle *Pre-Erase*. |
| **[[Hypercourse DSL|Hypercourse-DSL]]** | Syntaxe complète du langage `.hc`, repère 16:9, primitives graphiques et exemple commenté. |
| **[[Pipeline Corpus & LoRA|Pipeline-Corpus-et-LoRA]]** | Construction du corpus des 1 000 cours certifiés par agents IA, phonétique TTS et export Unsloth/TRL. |
| **[[Guide de démarrage|Guide-Demarrage]]** | Prérequis, lancement en une commande (`start.ps1`), Docker Compose et tests. |
| **[[Roadmap|Roadmap]]** | Avancement actuel (`100 / 1 000` cours certifiés) et prochaines étapes LoRA & TTS sur Google Colab. |

---

## Démarrage express

```powershell
git clone https://github.com/MELSIDI/ILLIMMI-PROJECT.git
cd ILLIMMI-PROJECT
.\start.ps1
```

Pour l'installation détaillée (variables d'environnement, Piper TTS, Whisper et client Flutter), consultez le **[[Guide de démarrage|Guide-Demarrage]]**.
