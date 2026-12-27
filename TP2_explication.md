# TP2 — Guide débutant : segmentation

Ce fichier explique **le TP2** comme si tu débutais en traitement d’images.  
Le code est dans `TP2.ipynb`. Les figures sont dans `resultats_tp2/`.

Le TP1 apprenait à lire, améliorer et filtrer une image.  
Le TP2 apprend à **découper** l’image en zones utiles.

---

## 0. À quoi sert ce TP ?

La **segmentation** consiste à séparer une image en régions :
- l’objet et le fond
- le ciel, le manteau, l’herbe
- les contours des objets

Après segmentation, l’image devient plus simple à analyser.  
Exemple : au lieu de 65536 pixels gris, on obtient une image noir/blanc où l’objet est isolé.

Aucun entraînement n’est nécessaire. Le k-means du TP calcule des groupes tout seul.

---

## 1. Rappel minimal

- Un pixel gris vaut entre `0` (noir) et `255` (blanc).
- Une image couleur a 3 canaux : Rouge, Vert, Bleu.
- Segmenter, c’est donner une **étiquette** à chaque pixel : fond, objet, cluster 1, cluster 2, etc.

Deux grandes approches dans ce TP :

| Approche | Idée |
|---|---|
| pixels | on regarde la valeur du pixel (seuil, k-means) |
| contours | on cherche les endroits où l’intensité change fortement |

---

## 2. Comment lancer le TP2

```bash
cd "/home/khalid/Desktop/tps_lundi "
source .venv/bin/activate
jupyter notebook TP2.ipynb
```

Images / données utilisées :
- `images/cameraman.tif`
- `images/lena_color.tiff` pour le k-means
- `skimage.data.astronaut()` pour l’exercice

---

## 3. Question 1 — Seuillage de `cameraman.tif`

### Concept
Le **seuillage** transforme une image grise en image binaire :
- pixel `> seuil` → blanc (`255`)
- pixel `≤ seuil` → noir (`0`)

C’est la segmentation la plus simple : objet d’un côté, fond de l’autre.

### 3.1 Seuillage global
Un seul seuil pour toute l’image.

```python
_, binaire = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
```

Le TP demande de **choisir le seuil à la main**. Dans le notebook : `80`, `127`, `180`.

Observation :
- `T=80` : le ciel reste blanc, le manteau devient noir. Le fond d’herbe est encore assez blanc.
- `T=127` : plus de pixels deviennent noirs, l’herbe se fragmente.
- `T=180` : presque tout devient noir, seuls les objets très clairs restent blancs.

À retenir : **un mauvais seuil détruit la segmentation**. Trop bas ou trop haut, on perd l’objet ou on garde trop de fond.

### 3.2 Seuillage adaptatif
Le seuil n’est plus unique. Il est recalculé dans un petit voisinage, par exemple 11×11.

Utile quand l’éclairage change d’une zone à l’autre : une partie de l’image est sombre, une autre claire.

```python
cv2.adaptiveThreshold(
    img, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,  # taille du voisinage, doit être impair
    2    # constante retirée à la moyenne locale
)
```

Deux variantes :
- `ADAPTIVE_THRESH_MEAN_C` : seuil = moyenne locale − C
- `ADAPTIVE_THRESH_GAUSSIAN_C` : seuil = moyenne pondérée locale − C

Sur cameraman, le résultat est très texturé, surtout dans l’herbe. C’est normal : l’adaptatif suit les petites variations locales, donc il fait ressortir les détails et le grain.

### 3.3 Seuillage d’Otsu
Otsu **choisit le seuil tout seul**.

Il suppose que l’histogramme a deux bosses :
- une pour le fond
- une pour l’objet

Il cherche le seuil qui sépare le mieux ces deux groupes.

```python
seuil, binaire = cv2.threshold(img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```

Résultat obtenu : **seuil Otsu = 88**.  
Sur l’histogramme de cameraman, 88 tombe bien entre la bosse sombre (manteau) et la bosse claire (ciel).

### Comment comparer les 3 méthodes
- global : simple, mais dépend du seuil choisi
- adaptatif : suit l’éclairage local, plus sensible à la texture
- Otsu : automatique, bon si l’image a vraiment deux groupes de niveaux de gris

---

## 4. Exercice astronaut — canaux + seuils 100, 150, 200

### Concept
Une image couleur n’a pas un seul niveau de gris.  
On peut segmenter **chaque canal séparément**.

Un seuil haut garde seulement les pixels très clairs de ce canal.

### Étapes
1. Charger `data.astronaut()`. Cette image est déjà en RGB.
2. Extraire :
   - Rouge = `image[:, :, 0]`
   - Vert = `image[:, :, 1]`
   - Bleu = `image[:, :, 2]`
3. Pour chaque canal, appliquer les seuils `100`, `150`, `200`.
4. Afficher les 9 images binaires.

### Observation
- Plus le seuil augmente, moins il reste de pixels blancs.
- Le canal **Rouge** garde beaucoup de blanc, car la combinaison orange est très rouge.
- Le canal **Bleu** devient vite sombre, sauf le ciel / fond plus bleuté.
- À `T=200`, seuls les reflets très clairs survivent : casque, certaines parties de la combinaison, zones brillantes.

Nombres de pixels blancs obtenus :

| Canal | T=100 | T=150 | T=200 |
|---|---:|---:|---:|
| Rouge | 184065 | 151803 | 87077 |
| Vert | 139139 | 93474 | 30643 |
| Bleu | 115120 | 89550 | 26490 |

---

## 5. K-means — segmentation par regroupement

### Concept
Le seuillage coupe selon **une** valeur.  
Le **k-means** regroupe les pixels qui se ressemblent.

Ici, chaque pixel couleur est un point `(R, G, B)`.  
Deux pixels sont proches s’ils ont presque la même couleur.

`k` = nombre de groupes demandés. Le TP fixe `k=3`.

### Ce n’est pas un entraînement
K-means est **non supervisé** :
- pas de labels
- pas de “bonne réponse” fournie
- l’algorithme invente les groupes à partir des couleurs présentes

### Étapes de l’algorithme
1. Choisir `k`.
2. Placer `k` centres au hasard.
3. Affecter chaque pixel au centre le plus proche.
4. Recalculer chaque centre comme la couleur moyenne de son groupe.
5. Recommencer jusqu’à stabilisation, ou jusqu’à 100 itérations.

### Étapes dans le code
1. Lire Lena, convertir BGR → RGB.
2. Transformer l’image `(512, 512, 3)` en tableau `(262144, 3)`.
3. Lancer `cv2.kmeans`.
4. Remplacer chaque pixel par la couleur de son centre.
5. Revenir à la forme image.

```python
pixel_vals = image.reshape((-1, 3)).astype(np.float32)
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 100, 0.85)
_, labels, centers = cv2.kmeans(
    pixel_vals, 3, None, criteria, 10, cv2.KMEANS_RANDOM_CENTERS
)
```

### Résultat
Avec `k=3`, Lena est réduite à 3 couleurs.  
On distingue encore :
- le chapeau / fond clair
- la peau
- les cheveux / zones sombres

Le notebook montre aussi `k=2` et `k=5` pour comparer :
- `k=2` : trop grossier
- `k=3` : demandé par le TP
- `k=5` : plus de détails, mais encore une simplification

Limite : k-means regroupe par **couleur**, pas par objet. Deux objets de même couleur peuvent tomber dans le même groupe.

---

## 6. Détection de contours

### Concept
Un **contour** est un endroit où l’intensité change vite :
- passage du manteau noir au ciel clair
- bord du trépied
- limite d’un bâtiment

Mathématiquement, on utilise la **dérivée** de l’image :
- 1re dérivée grande → contour possible
- 2e dérivée qui passe par zéro → contour plus précis

### Prétraitement
Les contours sont sensibles au bruit.  
On applique d’abord un petit flou gaussien `3×3`.  
Trop de flou enlève le bruit, mais affaiblit aussi les vrais contours.

### Sobel
Sobel estime la dérivée première en x et en y, puis on combine :

```python
gx = cv2.Sobel(img, cv2.CV_64F, 1, 0, ksize=3)
gy = cv2.Sobel(img, cv2.CV_64F, 0, 1, ksize=3)
sobel = cv2.magnitude(gx, gy)
```

Résultat : contours assez **épais**, en niveaux de gris.  
Les zones uniformes restent noires, les bords deviennent clairs.

### Laplacien
Le Laplacien utilise la dérivée seconde.

```python
lap = cv2.Laplacian(img, cv2.CV_64F)
```

Il détecte les changements rapides, mais il est **très sensible au bruit**.  
Même après un léger flou, on voit encore du grain dans le fond.

### Canny
Canny est plus complet :
1. lissage
2. calcul du gradient
3. on garde seulement les maxima locaux
4. double seuil : contours forts conservés, contours faibles gardés seulement s’ils sont reliés à un contour fort

```python
canny = cv2.Canny(img, 50, 150)
```

Résultat : contours **fins**, binaires, en général les plus propres.

### Comparaison par MSE
Le TP demande la MSE. Problème : il n’y a pas d’image “vérité terrain” des contours.  
On compare donc les méthodes **entre elles**, après les avoir mises sur une échelle comparable.

MSE entre cartes normalisées 0–255 :

| Comparaison | MSE |
|---|---:|
| Sobel vs Laplacien | 828.61 |
| Sobel vs Canny | 2813.62 |
| Laplacien vs Canny | 4329.25 |

Canny est loin des deux autres, car il produit une image binaire (0 ou 255), alors que Sobel et Laplacien produisent des intensités.

Nombre de pixels de contour après binarisation :
- Sobel : 7576
- Laplacien : 5047
- Canny : 4768

### Conclusion à écrire
- Sobel : simple, contours épais
- Laplacien : sensible au bruit
- Canny : contours fins et plus utilisables pour une segmentation par frontières

La MSE seule ne suffit pas. Il faut aussi commenter l’aspect visuel.

---

## 7. Ordre de travail pour le compte-rendu

1. Seuillage : montrer les 3 techniques + histogramme Otsu.
2. Exercice astronaut : canaux puis grille 3×3 des seuils.
3. K-means : image originale vs image à 3 couleurs.
4. Contours : figure commune Sobel / Laplacien / Canny + tableau MSE + commentaire.

Pour chaque partie :
- une phrase de concept
- la figure
- un commentaire de résultat

---

## 8. Mini lexique

| Mot | Sens simple |
|---|---|
| Segmentation | découper l’image en régions |
| Seuil | valeur qui sépare noir et blanc |
| Seuil global | un seul seuil pour toute l’image |
| Seuil adaptatif | un seuil différent selon le voisinage |
| Otsu | méthode qui calcule le seuil automatiquement |
| Histogramme bimodal | histogramme avec deux bosses |
| Cluster | groupe de pixels semblables |
| k-means | algorithme qui forme k groupes |
| Contour | frontière où l’intensité change vite |
| Gradient | mesure de ce changement |
| Sobel | détecteur de contours par dérivée première |
| Laplacien | détecteur par dérivée seconde |
| Canny | détecteur plus sélectif, contours fins |

---

## 9. Fichiers utiles

- `TP2.ipynb` : code du TP
- `TP2_explication.md` : ce guide
- `resultats_tp2/` : figures produites
