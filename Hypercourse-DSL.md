# Hypercourse DSL (`.hc`)

**Hypercourse** est le langage déclaratif et déterministe d'ILLIMMI. Il décrit *quoi* afficher, *où*, et *quand*, en synchronisation directe avec la narration audio.

---

## Repère 16:9 normalisé

Le tableau blanc est indépendant de la résolution de l'écran :

```text
(0, 0) ─────────────────────────────────────────── (177.78, 0)
  │                                                     │
  │                     (88.89, 50)                     │
  │                 [Centre du Tableau]                 │
  │                                                     │
(0, 100) ───────────────────────────────────────── (177.78, 100)
```

En mise en page split-board, la **colonne gauche** ($x \in [3, 82]$) accueille définitions et calculs KaTeX, tandis que la **colonne droite** ($x \in [92, 173]$) reçoit les repères, courbes et figures géométriques.

---

## Espaces de noms d'ID (`idgap`)

Chaque commande porte un identifiant entier **globalement unique** dont la plage détermine la famille (pour `idgap 100`) :

| Famille | Plage (`idgap = 100`) | Rôle |
| :--- | :---: | :--- |
| `text` | `1 – 100` | Titres, textes BBCode, formules LaTeX / KaTeX |
| `draw` | `101 – 200` | Lignes, flèches, courbes, cercles, polygones, `2drep`, `2dfunc` |
| `mouse` | `301 – 400` | Déplacement du curseur pour pointer ou souligner |
| `erase` | `401 – 500` | Nettoyage d'éléments avant une nouvelle scène |

---

## Syntaxe rapide des commandes

### Texte & Formules KaTeX
Le contenu est encadré par deux apostrophes simples `''...''` et supporte le BBCode (`[bold]`, `[italic]`, `[color=#HEX]`) ainsi que LaTeX (`$...$` et `$$...$$`) :

```hypercourse
text id 1 start 1.5s for 1.8s at (88.89, 8) ''[bold][color=#38BDF8]Les Dérivées[/color][/bold]'' ;
text id 2 start 12.0s for 2.5s at (12, 36) ''$$f'(a) = \lim_{h \to 0} \frac{f(a+h)-f(a)}{h}$$'' ;
```

### Primitives géométriques & Fonctions

| Commande | Exemple synthétique |
| :--- | :--- |
| **`draw line` / `arrow`** | `draw arrow id 101 start 4.0s for 0.8s color (56, 189, 248, 1) width 2.5 at [(100, 70), (150, 35)] ;` |
| **`draw circle`** | `draw circle id 102 start 6.0s for 1.0s color (52, 211, 153, 1) width 2 fillcolor (52, 211, 153, 0.15) radius 18 at (133, 55) ;` |
| **`draw polygone`** | `draw polygone id 103 start 8.0s for 1.2s color (251, 191, 36, 1) width 2 at [(110, 75), (155, 75), (132, 35)] ;` |
| **`draw 2drep`** | `draw 2drep id 104 start 10.0s at (132, 56) color (248, 250, 252, 0.95) width 1.5 scale = 6.5 grid = true step = 1 x_range = [-4, 4] y_range = [-2, 6] ;` |
| **`draw 2dfunc`** | `draw 2dfunc id 105 start 12.5s for 2.0s color (56, 189, 248, 1) width 2.5 at 104 y = x^2 ;` |
| **`mouse move`** | `mouse move id 301 start 16.0s for 1.5s at [(12, 42), (75, 42)] ;` |
| **`erase`** | `erase id 401 start 35.0s at [1, 2, 104, 105] ;` |

> [!NOTE]
> **Règle d'une seule action à la fois** : comme la main d'un professeur au tableau, deux animations (`for <D>s`) ne se superposent pas. Les temps de début `start` sont calés sur les timestamps acoustiques de la voix.

---

## Exemple minimal complet

```hypercourse
course "Les Dérivées" id 1000 idgap 100 for 45.0s audio "derivees.wav" {
    # Scène 1 : Titre et courbe
    text id 1 start 1.0s for 1.5s at (88.89, 8) ''[bold][color=#38BDF8]Les Dérivées[/color][/bold]'' ;
    draw 2drep id 101 start 4.0s at (132, 56) color (248, 250, 252, 0.95) width 1.5
               scale = 6.5 grid = true grid_alpha = 0.7 step = 1 x_range = [-4, 4] y_range = [-2, 6] ;
    draw 2dfunc id 102 start 6.0s for 2.0s color (56, 189, 248, 1) width 2.5 at 101 y = x^2 ;
    text id 2 start 9.0s at (145, 22) ''[color=#38BDF8]$f(x) = x^2$[/color]'' ;

    # Transition de scène
    erase id 401 start 24.0s at [1, 2, 101, 102] ;

    # Scène 2 : Synthèse
    text id 3 start 25.0s for 2.2s at (88.89, 45) ''[bold][color=#34D399]Dérivée = pente de la tangente[/color][/bold]'' ;
}
```

Référence intégrale dans [`docs/HYPERCOURSE_DSL.md`](https://github.com/MELSIDI/ILLIMMI-PROJECT/blob/main/docs/HYPERCOURSE_DSL.md).
