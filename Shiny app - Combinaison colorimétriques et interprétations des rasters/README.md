# Outils Shiny d'inspection multi-bande et de visualisation RGB

Ce dépôt contient deux applications **Shiny en R** développées pour faciliter l'inspection, la compréhension et la visualisation des rasters multi-bandes utilisés dans l'analyse spatiale du risque de spillover dans le **Sankuru, République Démocratique du Congo (RDC)**.

| Script | Rôle principal | Type d'outil |
| --- | --- | --- |
| `inspecteur_multitif.R` | Inspecter les valeurs et les bandes de rasters GeoTIFF (jusqu'à 3 périodes) | Analyse spatiale interactive |
| `visualiseur_rgb.R` | Explorer manuellement la combinaison des trois canaux RGB (0–255) | Outil pédagogique et de calibration visuelle |

---

## 1. Architecture générale

```text
                 INSPECTEUR MULTI-TIF
                         │
                         ▼
                GeoTIFF multi-bande
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
            B1          B2          B3
          Classe       Q4 (%)      Q5 (%)
             │           │           │
             ▼           ▼           ▼
             R           G           B
              \          │          /
               \         │         /
                └────────┼────────┘
                         ▼
                    Couleur RGB
                         │
                         ▼
               Inspection interactive


                  VISUALISEUR RGB
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
         Curseur R   Curseur G   Curseur B
             │           │           │
             └───────────┼───────────┘
                         ▼
                    Couleur RGB
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
          Code HEX   Valeurs 0–1  Graphique
```

---

## 2. Script 1 — Inspecteur multi-TIF (`inspecteur_multitif.R`)

### 2.1 Objectif et données attendues

L'application permet d'examiner simultanément jusqu'à **trois rasters GeoTIFF** correspondant à différentes périodes (dans la configuration actuelle : **2018–2021**, **2019–2021** et **2020–2021**).

Chaque raster est structuré autour de trois bandes (résolution de 1 km) :

| Bande | Canal RGB | Contenu | Plage de valeurs |
| --- | --- | --- | --- |
| **Bande 1** | Rouge (R) | Classe dominante du quintile (Q1 à Q5) | `1` à `5` |
| **Bande 2** | Vert (G) | Proportion de pixels valides en Q4 | `0` à `1` (`0 %` à `100 %`) |
| **Bande 3** | Bleu (B) | Proportion de pixels valides en Q5 | `0` à `1` (`0 %` à `100 %`) |

Interprétation des quintiles de la **Bande 1** :
- **Q1** : valeurs relativement faibles
- **Q2** : valeurs faibles à intermédiaires
- **Q3** : valeurs intermédiaires
- **Q4** : valeurs élevées
- **Q5** : valeurs très élevées relativement à la distribution étudiée

### 2.2 Construction de la visualisation RGB et gestion des bandes

Lorsque le raster possède **3 bandes**, les valeurs sont bornées à l'intervalle `[0, 1]` puis converties en couleur hexadécimale selon $RGB = (R, G, B)$ :

- **Canal Rouge ($R$)** : si l'option de transformation de la bande 1 est activée, la classe brute $B_1$ (1 à 5) est normalisée via `(b1_raw - 1) / 4`, soit $R = \frac{B_1 - 1}{4}$ :

| Classe ($B_1$) | Valeur transformée ($R$) | Intensité rouge |
| ---: | ---: | --- |
| 1 | `0.00` | Minimale |
| 2 | `0.25` | Faible |
| 3 | `0.50` | Intermédiaire |
| 4 | `0.75` | Élevée |
| 5 | `1.00` | Maximale |

- **Canaux Vert ($G$) et Bleu ($B$)** : les bandes 2 et 3 sont utilisées directement, car ce sont déjà des proportions comprises entre `0` et `1`.

Comportement selon le nombre de bandes du GeoTIFF :
- **3 bandes** : visualisation RGB (`B1 → R`, `B2 → G`, `B3 → B`).
- **1 ou 2 bandes** : visualisation de la bande 1 comme variable continue.
- **Plus de 3 bandes** : pas de rendu RGB ; l'application affiche `Le raster a plus de 3 bandes.`

### 2.3 Inspection interactive et performance

Depuis l'interface, l'utilisateur peut saisir ou modifier le chemin du fichier `.tif`, charger le raster, activer ou désactiver la transformation de la bande 1, puis **cliquer sur une cellule de la carte** :
- La cellule la plus proche du point cliqué est identifiée et signalée par un marqueur.
- L'application affiche les valeurs des bandes (en décimal et en pourcentage pour les proportions) ainsi qu'une interprétation descriptive.

Pour accélérer l'affichage des rasters volumineux (au-delà de **1 000 000 cellules**), un échantillon de **200 000 cellules** est utilisé pour la visualisation sans modifier le fichier GeoTIFF d'origine.

### 2.4 Dépendances et configuration

Packages R requis : `shiny`, `bslib`, `terra`, `ggplot2`. Le script vérifie automatiquement leur présence et installe les packages manquants depuis CRAN. Installation manuelle possible via :

```r
install.packages(c("shiny", "bslib", "terra", "ggplot2"))
```

Les chemins des rasters sont définis en début de script et doivent être adaptés à votre arborescence locale (privilégier `/` sous Windows) :

```r
raster1 <- "D:/projet/geodata_outputs/dEVI_2018_2021_redim_1km_class_propDefor.tif"
raster2 <- "..."
raster3 <- "..."
```

---

## 3. Script 2 — Visualiseur RGB (`visualiseur_rgb.R`)

### 3.1 Objectif et fonctionnement

Ce script est un **outil pédagogique et exploratoire** permettant de tester manuellement l'effet des trois canaux sur la couleur finale. L'interface propose trois curseurs de `0` à `255` (Rouge, Vert, Bleu) et calcule la couleur avec :

```r
rgb(input$r, input$g, input$b, maxColorValue = 255)
```

Pour chaque combinaison $(R, G, B)$ avec $R, G, B \in [0, 255]$, l'application affiche :
- **La couleur résultante** (aperçu direct) et son **code hexadécimal** (ex. `#FF3300`).
- **Les valeurs normalisées entre 0 et 1** ($R_n = \frac{R}{255}$, $G_n = \frac{G}{255}$, $B_n = \frac{B}{255}$, ex. `(1.00 ; 0.20 ; 0.00)`).
- **Des barres d'intensité relative** et un **graphique à barres** des intensités absolues (`0` à `255`).

### 3.2 Correspondance avec les rasters

Le visualiseur permet de reproduire manuellement une signature spatiale issue de l'inspecteur multi-TIF (par exemple $R = 1{,}00$ pour Q5, $G = 0{,}30$ pour 30 % de Q4 et $B = 0{,}60$ pour 60 % de Q5) afin d'observer immédiatement son rendu visuel.

---

## 4. Complémentarité des deux outils

| Besoin | Script recommandé |
| --- | --- |
| Inspecter un GeoTIFF et ses bandes sur une cellule | `inspecteur_multitif.R` |
| Obtenir une interprétation descriptive d'une cellule | `inspecteur_multitif.R` |
| Visualiser la combinaison RGB d'un raster | `inspecteur_multitif.R` |
| Tester manuellement une couleur et l'effet de R, G, B | `visualiseur_rgb.R` |
| Explorer les valeurs normalisées | Les deux |

---

## 5. Limites et précautions d'interprétation

- **Le rendu RGB n'est pas une mesure statistique** : la couleur affichée est une signature visuelle combinée des trois bandes (classe dominante, proportion Q4, proportion Q5) et ne doit pas être traduite automatiquement en « risque élevé de spillover » indépendamment des autres composantes du modèle spatial.
- **Ambiguïté des couleurs** : une même teinte peut provenir de combinaisons différentes de R, G et B ; l'interprétation scientifique doit toujours s'appuyer sur les **valeurs numériques des trois bandes**.
- **Quintiles relatifs** : une classe Q5 reflète une position élevée dans la distribution étudiée, et non un seuil écologique absolu.
- **Échantillonnage et inspection ponctuelle** : le sous-échantillonnage d'affichage (> 1 000 000 cellules) ne modifie pas le raster source, et le clic carte renvoie la cellule la plus proche (il ne s'agit pas d'une statistique zonale).

---

## 6. Auteur

**Dr. Daniel M.Y. Degina**  
Projet d'analyse spatiale et d'épidémiologie spatiale — Sankuru, République Démocratique du Congo
