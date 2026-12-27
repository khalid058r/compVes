# TP1 — Guide débutant : concepts et étapes

Ce fichier explique **le TP1 de traitement d’images** comme si tu n’avais jamais fait de traitement d’images.  
Le code correspondant est dans `TP1.ipynb`. Les figures produites sont dans `resultats_tp1/`.

---

## 0. Avant de commencer : faut-il un entraînement ?

**Non. Aucun des 4 TP ne demande d’entraîner un modèle.**

| TP | Sujet | Entraînement ? |
|---|---|---|
| TP1 | manipulation, contraste, bruit, filtres | Non |
| TP2 | segmentation, seuillage, k-means, contours | Non. Le k-means calcule des groupes tout seul, sans labels et sans réseau de neurones |
| TP3 | morphologie mathématique | Non |
| TP4 | texture GLCM et LBP | Non. On compare des histogrammes avec une distance. Le sujet dit même que le classifieur final n’est pas demandé |

Tu n’as donc pas besoin de dataset annoté, d’epochs, ni de GPU.

---

## 1. C’est quoi, une image, pour un ordinateur ?

Une image numérique est un **tableau de nombres**.

- Chaque case du tableau s’appelle un **pixel**.
- Un pixel en niveaux de gris vaut un entier entre **0 et 255**.
  - `0` = noir
  - `255` = blanc
  - entre les deux = gris
- Une image 256 × 256 contient `256 × 256 = 65536` pixels.
- En Python / NumPy, cette image est une matrice `img[y, x]` :
  - `y` = ligne, de haut en bas
  - `x` = colonne, de gauche à droite

Exemple mental :

```text
img =
[[ 10,  12,  40],
 [ 11, 200,  41],
 [  9,  13,  38]]
```

C’est une mini-image 3 × 3. Le pixel `(1, 1)` vaut 200, donc presque blanc.

### Image couleur

Une image couleur a **3 nombres par pixel** : Rouge, Vert, Bleu.

- forme NumPy typique : `(hauteur, largeur, 3)`
- OpenCV range ces 3 nombres dans l’ordre **BGR** : Bleu, Vert, Rouge
- Matplotlib attend l’ordre **RGB** : Rouge, Vert, Bleu

Conséquence pratique : si tu lis une image couleur avec OpenCV et que tu l’affiches directement avec Matplotlib, les couleurs sont inversées (le ciel devient orange, les arbres deviennent bleus). Il faut convertir :

```python
rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
```

### Type des pixels

Les images du TP sont en `uint8` : entiers de 0 à 255.  
Dès que tu fais un calcul (bruit, moyenne, MSE), convertis en `float32` ou `float64`, puis ramène le résultat entre 0 et 255 :

```python
img_f = img.astype(np.float32)
resultat = np.clip(img_f, 0, 255).astype(np.uint8)
```

Si tu additionnes sans `clip`, `250 + 20` devient `14` en `uint8` (ça “tourne” comme un compteur). C’est une erreur classique.

---

## 2. Les 3 bibliothèques du TP

| Bibliothèque | Rôle |
|---|---|
| `cv2` (OpenCV) | lire, sauver, convertir, filtrer les images |
| `numpy` | calculs sur les matrices |
| `matplotlib` | afficher les images et les histogrammes |

Imports de départ :

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

Commandes de base :

```python
img = cv2.imread("images/cameraman.tif", cv2.IMREAD_GRAYSCALE)  # lire
cv2.imwrite("sortie.png", img)                                  # sauver
plt.imshow(img, cmap="gray")                                    # afficher
plt.show()
```

Si `cv2.imread` renvoie `None`, le chemin du fichier est faux.

---

## 3. Comment lancer le TP1

Dans un terminal :

```bash
cd "/home/khalid/Desktop/tps_lundi "
source .venv/bin/activate
jupyter notebook TP1.ipynb
```

Puis exécute les cellules de haut en bas.

Les images d’entrée sont dans `images/` :

- `cameraman.tif`
- `autumn.tif`
- `pout.tif`
- `lena_color.tiff`

---

## 4. Question 1 — Lire et caractériser `cameraman.tif`

### Concept
Avant tout traitement, on inspecte l’image : taille, type, valeurs min/max.  
Cela évite de traiter une image couleur comme une image grise, ou l’inverse.

### Étapes
1. Lire l’image.
2. Afficher `shape`, `dtype`, min, max, nombre de pixels.
3. Afficher l’image.
4. Comprendre les options d’affichage OpenCV.

### Caractéristiques obtenues
- forme : `(256, 256)` → image grise
- type : `uint8`
- pixels : `65536`
- min / max : `7 / 253`
- moyenne : `118.72`

### Affichage OpenCV
`cv2.imshow` ouvre une fenêtre. Les options importantes sont autour de cette fonction :

- `cv2.namedWindow("nom", cv2.WINDOW_NORMAL)` : fenêtre redimensionnable
- `cv2.WINDOW_AUTOSIZE` : fenêtre bloquée à la taille de l’image
- `cv2.waitKey(0)` : attendre une touche
- `cv2.waitKey(1000)` : attendre 1 seconde
- `cv2.destroyAllWindows()` : fermer les fenêtres

Dans Jupyter, Matplotlib est plus simple, car `cv2.imshow` peut bloquer le noyau.

---

## 5. Question 2 — Afficher l’image couleur `autumn.tif`

### Concept
Une image couleur a 3 canaux. OpenCV lit en BGR, Matplotlib affiche en RGB.

### Étapes
1. Lire `autumn.tif`.
2. Vérifier que `shape = (206, 345, 3)`.
3. Afficher une fois **sans** conversion : les couleurs sont fausses.
4. Convertir BGR → RGB, puis réafficher : les couleurs deviennent correctes.

C’est exactement ce qu’il faut “vérifier” dans cette question.

---

## 6. Questions 3 et 4 — Formats et compression JPEG

### Concept
Sauver une image, ce n’est pas toujours recopier exactement les pixels.

- **PNG, BMP, TIFF non compressé, GIF** (ici) : sans perte. Les pixels relus sont identiques.
- **JPEG** : avec perte. L’algorithme jette une partie de l’information pour réduire la taille du fichier. Plus la qualité baisse, plus l’image se dégrade.

### MSE : mesurer la différence
Le TP demande l’**erreur quadratique moyenne** :

\[
\mathrm{MSE}(A,B)=\frac{1}{N}\sum (A_i-B_i)^2
\]

- MSE = 0 : les deux images sont identiques
- MSE grand : les images sont très différentes

Dans le notebook, une fonction `mse(a, b)` calcule cette valeur.

### Question 3 — plusieurs formats
On sauve cameraman en JPEG, BMP, PNG, GIF, TIFF sans compression, on relit, on compare.

Résultats obtenus :

| Format | Taille (octets) | MSE |
|---|---:|---:|
| origine | 65240 | 0 |
| JPEG | 25774 | 2.51 |
| BMP | 66614 | 0 |
| PNG | 40353 | 0 |
| GIF | 58415 | 0 |
| TIFF | 65730 | 0 |

Lecture :
- JPEG est le plus léger, mais il modifie un peu les pixels.
- PNG compresse sans perte : fichier plus petit que BMP, MSE = 0.
- BMP stocke presque brut : fichier plus lourd.

Note technique : OpenCV 5 n’écrit pas le GIF ici, donc le notebook utilise Pillow pour ce format.

### Question 4 — qualités JPEG 0, 25, 50, 75, 100

| Qualité | Taille | MSE | Observation |
|---:|---:|---:|---|
| 0 | 1552 | 385.64 | blocs très visibles, image cassée |
| 25 | 4695 | 76.26 | artefacts nets |
| 50 | 7167 | 43.53 | encore visible |
| 75 | 10717 | 22.29 | acceptable |
| 100 | 45086 | 0.09 | presque identique |

À retenir : **qualité basse = fichier petit + MSE grand + blocs JPEG**.

---

## 7. Questions 5 et 6 — Gris et canaux R, G, B

### Question 5 — passer en niveaux de gris
On transforme une couleur en une seule intensité, la **luminance** :

\[
Y = 0.299 R + 0.587 G + 0.114 B
\]

Le vert compte plus, car l’œil humain y est plus sensible.

```python
gris = cv2.cvtColor(autumn, cv2.COLOR_BGR2GRAY)
```

### Question 6 — séparer R, G, B
Chaque canal est une image grise qui dit “où cette couleur est forte”.

```python
b, g, r = cv2.split(autumn)
```

Observation sur `autumn` :
- canal **R** : les arbres orange/rouge sont clairs
- canal **G** : l’herbe est plus claire
- canal **B** : le ciel et l’eau restent relativement clairs, les feuillages chauds deviennent sombres

C’est pour cela qu’on sépare les canaux : chaque canal raconte une partie différente de la scène.

---

## 8. Exercice Lena

Image utilisée : `lena_color.tiff`, taille `512 × 512`.

1. **Charger et afficher** : lire en couleur, convertir BGR → RGB, afficher.
2. **Nombre de pixels** : `512 × 512 = 262144`. On ne multiplie pas par 3. Les 3 canaux décrivent le même pixel.
3. **Représentation matricielle** : afficher un extrait, par exemple `lena[:5, :5]`. Chaque pixel couleur est un triplet `[B, G, R]`.
4. **HSV** : autre façon de coder la couleur.
   - H = teinte (quelle couleur)
   - S = saturation (couleur vive ou terne)
   - V = valeur (clair ou sombre)
   Si on affiche HSV comme si c’était du RGB, l’image paraît bizarre. C’est normal : les 3 nombres ne sont plus Rouge/Vert/Bleu.
5. **Gris** : convertir, sauver, afficher.

HSV est utile plus tard pour isoler une couleur, par exemple “garder seulement le rouge”.

---

## 9. Question 7 — Histogramme d’une image couleur

### Concept
L’**histogramme** compte, pour chaque niveau de 0 à 255, combien de pixels ont cette valeur.

- histogramme tassé à gauche : image sombre
- histogramme tassé à droite : image claire
- histogramme étalé : image contrastée
- histogramme concentré au milieu : image terne, peu de contraste

Pour une image couleur, on trace **3 histogrammes** : un pour B, un pour G, un pour R.

```python
hist = cv2.calcHist([img], [canal], None, [256], [0, 256])
```

Attention : dans le PDF, l’exemple gris utilise le canal `[1]`. Pour une image grise, le bon canal est `[0]`.

---

## 10. Questions 8 et 9 — Étirement d’histogramme

### Concept
Si une image n’utilise qu’une petite partie de [0, 255], elle paraît terne.  
L’étirement linéaire **étale** les valeurs utilisées sur tout l’intervalle.

Formule :

\[
I'(x,y)=255 \times \frac{I(x,y)-I_{\min}}{I_{\max}-I_{\min}}
\]

Exemple : si l’image va seulement de 74 à 224,
- 74 devient 0
- 224 devient 255
- les valeurs du milieu sont redistribuées

### LUT
Une **LUT** (Look-Up Table) est un tableau de 256 cases.  
Pour chaque ancien niveau `i`, la case `LUT[i]` donne le nouveau niveau.  
Ensuite OpenCV remplace tous les pixels d’un coup avec `cv2.LUT`.

### Résultats
- `cameraman` : déjà presque tout l’intervalle (`7` à `253`), l’étirement change peu. Écart-type : `62.34 → 64.53`
- `pout` : image terne (`74` à `224`). L’histogramme s’étale, le contraste augmente. Écart-type : `23.18 → 39.40`

Après étirement, `pout` paraît plus contrastée, parfois un peu plus sombre, parce que le 74 d’origine devient 0.

---

## 11. Question 10 — Égalisation d’histogramme

### Concept
L’étirement est une règle linéaire simple.  
L’**égalisation** redistribue les niveaux pour que l’histogramme soit plus plat et que la fonction de répartition (CDF) devienne plus linéaire.

En pratique :
- les zones trop fréquentes sont écartées
- les détails dans les zones sombres ou claires deviennent plus visibles

```python
eq = cv2.equalizeHist(img_gris)
```

L’égalisation se fait sur une image **en niveaux de gris**.

### Contraste demandé par le TP
Le TP définit le contraste comme l’**écart-type** des pixels :

```python
contraste = img.std()
```

Plus l’écart-type est grand, plus les pixels sont dispersés, donc plus l’image est contrastée.

Résultats :
- cameraman : `62.34 → 73.48`
- pout : `23.18 → 72.66`

`pout` change beaucoup plus, car elle était très peu contrastée.

Différence à retenir :
- étirement : on étale min/max
- égalisation : on rééquilibre toute la distribution

---

## 12. Question 11 — Ajouter du bruit

### Concept
Le bruit est une perturbation aléatoire. Le modèle simple est :

\[
I'(x,y)=I(x,y)+\eta(x,y)
\]

Deux bruits du TP :

1. **Bruit gaussien** : on ajoute à chaque pixel une petite valeur tirée d’une loi normale. L’image devient granuleuse partout.
2. **Bruit poivre et sel** : quelques pixels deviennent noirs (`0`) ou blancs (`255`). On voit des points isolés.

Dans le notebook :
- gaussien : écart-type 20
- poivre et sel : 4 % des pixels

---

## 13. Question 12 — Restaurer l’image bruitée

### Concept : le filtrage local
Un filtre regarde un petit voisinage autour de chaque pixel, souvent 3 × 3, et calcule une nouvelle valeur.

- **Moyenneur** `cv2.blur` : remplace le pixel par la moyenne du voisinage. Ça lisse, mais ça floute aussi les contours.
- **Gaussien** `cv2.GaussianBlur` : moyenne pondérée. Les voisins proches comptent plus que les voisins lointains. Meilleur compromis pour un bruit gaussien.
- **Médian** `cv2.medianBlur` : remplace le pixel par la médiane du voisinage. Un pixel noir ou blanc isolé est ignoré, car la médiane n’est pas tirée par les extrêmes.

### Résultats MSE (plus petit = plus proche de l’originale)

Bruit gaussien :

| Filtre | MSE |
|---|---:|
| moyenneur | 207.82 |
| gaussien | 152.39 |
| médian | 195.25 |

Bruit poivre et sel :

| Filtre | MSE |
|---|---:|
| moyenneur | 261.36 |
| gaussien | 223.97 |
| médian | 129.04 |

### Conclusion à écrire dans le compte-rendu
- Bruit **gaussien** → filtre **gaussien** le plus adapté. Le bruit est une petite variation continue ; une moyenne pondérée le réduit sans trop casser l’image.
- Bruit **poivre et sel** → filtre **médian** le plus adapté. Les points noirs/blancs sont des valeurs extrêmes ; la médiane les élimine. Le moyenneur et le gaussien étalent ces points en taches grises.

---

## 14. Question 13 — Filtres passe-bas

### Concept
Un filtre **passe-bas** laisse passer les variations lentes (grandes zones) et coupe les variations rapides (détails, bruit, contours fins).  
Le moyenneur et le médian sont des passe-bas.

### Étapes
1. Prendre Lena en gris.
2. Appliquer le moyenneur 3×3, 5×5, 7×7.
3. Faire une autre figure pour le médian 3×3, 5×5, 7×7.

### Effet observé
Plus le noyau est grand, plus l’image est lissée :
- 3×3 : léger adoucissement
- 5×5 : détails atténués
- 7×7 : image nettement plus floue

Différence :
- le **moyenneur** floute tout, y compris les bords
- le **médian** lisse tout en gardant mieux les contours, car il ne crée pas de nouvelles valeurs moyennes : il choisit une valeur déjà présente dans le voisinage

---

## 15. Question 14 — Filtres passe-haut

### Concept
Un filtre **passe-haut** fait l’inverse du passe-bas : il garde les variations rapides et ignore les zones uniformes.

Les deux noyaux du TP :

\[
H_1=\frac19\begin{bmatrix}0&-1&0\\-1&4&-1\\0&-1&0\end{bmatrix}
\qquad
H_2=\frac19\begin{bmatrix}-1&-1&-1\\-1&8&-1\\-1&-1&-1\end{bmatrix}
\]

Lecture intuitive :
- le centre est positif
- les voisins sont négatifs
- si le pixel ressemble à ses voisins, le résultat est proche de 0 → zone sombre
- si le pixel est très différent de ses voisins, le résultat est grand → contour clair

On applique le noyau avec `cv2.filter2D`. Comme le résultat peut être négatif, on affiche la valeur absolue normalisée.

### Observation
Les images passe-haut ressemblent à un dessin au trait : ciel et manteau deviennent noirs, les bords du trépied, du visage et des bâtiments ressortent.

`H2` utilise les 8 voisins, donc il détecte aussi les contours diagonaux. `H1` privilégie les directions horizontale et verticale.

### Application
Les filtres passe-haut servent à :
- détecter les contours
- accentuer les détails (netteté), en ajoutant le passe-haut à l’image originale

---

## 16. Ordre de travail conseillé pour le compte-rendu

Pour chaque question :
1. dire le concept en une phrase
2. montrer le code
3. montrer la figure
4. donner le chiffre demandé (MSE, écart-type, taille)
5. commenter le résultat en 2 ou 3 phrases

Questions où le commentaire est indispensable :
- Q2 : pourquoi convertir BGR → RGB
- Q3 / Q4 : lien entre format, taille, MSE, qualité visuelle
- Q6 : ce que montre chaque canal
- Q9 / Q10 : différence étirement / égalisation
- Q12 : quel filtre pour quel bruit, et pourquoi
- Q13 : effet de la taille du noyau
- Q14 : à quoi sert un passe-haut

---

## 17. Mini lexique

| Mot | Sens simple |
|---|---|
| Pixel | un point de l’image, une case du tableau |
| Niveau de gris | intensité de 0 à 255 |
| Canal | une des composantes couleur |
| Histogramme | comptage des niveaux présents |
| Contraste | écart entre zones sombres et claires |
| Bruit | perturbation aléatoire |
| Filtre | calcul local sur un voisinage |
| Noyau | petite matrice du filtre, ex. 3×3 |
| Passe-bas | lisse l’image |
| Passe-haut | fait ressortir les contours |
| MSE | mesure de différence entre deux images |
| LUT | table qui dit “ancien niveau → nouveau niveau” |
| BGR / RGB | deux ordres possibles des canaux couleur |
| HSV | teinte, saturation, valeur |

---

## 18. Fichiers utiles

- `TP1.ipynb` : code du TP, peu de texte
- `TP1_explication.md` : ce guide
- `images/` : images d’entrée
- `resultats_tp1/` : figures et images produites
- `.venv/` : environnement Python avec OpenCV
