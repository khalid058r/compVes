# TP3 — Guide débutant : morphologie mathématique

Ce fichier explique **le TP3** comme si tu débutais en traitement d’images.  
Le code est dans `TP3.ipynb`. Les figures sont dans `resultats_tp3/`.

Le TP1 filtrait les intensités.  
Le TP2 découpait l’image.  
Le TP3 modifie **la forme** des objets dans une image binaire.

---

## 0. À quoi sert ce TP ?

La **morphologie mathématique** sert à :
- rétrécir ou grossir des objets
- enlever de petits points blancs
- boucher de petits trous noirs
- séparer ou nettoyer des formes

Application du TP : analyser une image de **globules rouges**.

Aucun entraînement n’est nécessaire.

---

## 1. Image binaire et élément structurant

Après seuillage, l’image ne contient plus que :
- `255` = objet, en blanc
- `0` = fond, en noir

Toutes les opérations du TP se font sur cette image.

Un **élément structurant** est un petit motif qui glisse sur l’image, comme un tampon :
- carré 3×3 ou 5×5
- disque 5×5
- croix, barre, etc.

```python
carre = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))
disque = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
```

La forme du tampon change le résultat :
- un carré agit aussi dans les coins
- un disque agit de façon plus ronde

---

## 2. Comment lancer le TP3

```bash
cd "/home/khalid/Desktop/tps_lundi "
source .venv/bin/activate
jupyter notebook TP3.ipynb
```

Images :
- `images/lena_color.tiff` pour les questions 1 à 10
- `images/globules.tif` pour l’application

`globules.tif` a été extrait de la figure du sujet, car le fichier original n’était pas fourni dans le dossier.

---

## 3. Questions 1 et 2 — préparation

### Étapes
1. Lire une image couleur : Lena.
2. La convertir en gris.
3. La binariser avec Otsu, pour obtenir des zones blanches et un fond noir.

```python
gris = cv2.cvtColor(couleur, cv2.COLOR_BGR2GRAY)
seuil, binaire = cv2.threshold(gris, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
```

Résultat : seuil Otsu = `117`.  
Les zones claires de Lena deviennent blanches, les zones sombres deviennent noires.

C’est cette image binaire qui sert ensuite à toutes les opérations morphologiques.

---

## 4. Questions 3 à 6 — érosion

### Concept
L’**érosion** ronge les objets blancs.

Règle : un pixel reste blanc seulement si **tout** le voisinage sous le tampon est blanc. Sinon il devient noir.

Effets :
- les objets rétrécissent
- les petits points blancs disparaissent
- les trous noirs s’agrandissent
- deux objets reliés par un pont fin peuvent se séparer

```python
ero = cv2.erode(binaire, kernel, iterations=1)
```

### Résultats obtenus

| Opération | Pixels blancs |
|---|---:|
| binaire d’origine | 152991 |
| érosion carré 3×3 | 135682 |
| érosion carré 5×5 | 124901 |
| 2 érosions 3×3 | 124901 |
| érosion disque 5×5 | 128354 |

### Commentaires
- 3×3 : légère diminution des zones blanches, les détails fins des cheveux s’amincissent.
- 5×5 : érosion plus forte, davantage de blanc disparaît.
- 2 fois 3×3 : effet proche d’une 5×5, car on ronge deux fois de suite.
- disque 5×5 : un peu moins agressif que le carré 5×5, car le disque ne couvre pas les coins du carré. Ici : `128354` blancs contre `124901`.

---

## 5. Questions 7 à 10 — dilatation

### Concept
La **dilatation** fait l’inverse : elle fait grossir les objets blancs.

Règle : un pixel devient blanc si **au moins un** pixel sous le tampon est blanc.

Effets :
- les objets grossissent
- les petits trous noirs se bouchent
- deux objets proches peuvent fusionner

```python
dil = cv2.dilate(binaire, kernel, iterations=1)
```

### Résultats obtenus

| Opération | Pixels blancs |
|---|---:|
| binaire d’origine | 152991 |
| dilatation carré 3×3 | 170937 |
| dilatation carré 5×5 | 183517 |
| 2 dilatations 3×3 | 183517 |
| dilatation disque 5×5 | 179548 |

### Commentaires
- 5×5 dilate plus que 3×3.
- 2 dilatations 3×3 donnent ici le même nombre de blancs qu’une 5×5.
- le disque dilate un peu moins que le carré de même taille.

Moyen mnémotechnique :
- érosion = minimum local → le blanc diminue
- dilatation = maximum local → le blanc augmente

---

## 6. Ouverture

### Concept
\[
\text{ouverture} = \text{érosion puis dilatation}
\]

Pourquoi cet ordre ?
1. l’érosion enlève les petits objets blancs et les bosses
2. la dilatation redonne à peu près la taille des gros objets restants

L’ouverture **nettoie** l’image : elle supprime le petit bruit blanc, sans trop changer les gros objets.

```python
# version manuelle
ouv = cv2.dilate(cv2.erode(binaire, k5), k5)

# version OpenCV
ouv = cv2.morphologyEx(binaire, cv2.MORPH_OPEN, k5)
```

Dans le notebook, les deux versions donnent **exactement** la même image.

### Si on répète, ou si on change le tampon
- Répéter l’ouverture avec le **même** tampon ne change plus rien : l’ouverture est idempotente. Dans le TP : `143656` blancs après 1 ouverture 5×5, et encore `143656` après 2 ouvertures.
- Un tampon plus grand enlève plus de détails.
- Un disque respecte mieux les formes rondes qu’un carré.

---

## 7. Fermeture

### Concept
\[
\text{fermeture} = \text{dilatation puis érosion}
\]

1. la dilatation bouche les petits trous noirs et relie les cassures
2. l’érosion ramène les objets vers leur taille

La fermeture **rebouche**. Elle est utile quand un objet blanc est troué ou coupé.

```python
ferm = cv2.morphologyEx(binaire, cv2.MORPH_CLOSE, k5)
```

Là encore, version manuelle et `morphologyEx` coïncident.

### Si on répète, ou si on change le tampon
- Répéter la fermeture avec le même tampon ne change plus le résultat : `161799` blancs après 1 ou 2 fermetures 5×5.
- Un tampon plus grand bouche de plus gros trous, mais peut aussi fusionner des objets distincts.
- La forme du tampon change la façon dont les trous sont bouchés.

À retenir :
- ouverture : enlève les petits blancs
- fermeture : enlève les petits noirs

---

## 8. Application — segmenter les globules rouges

### Ce qu’on voit dans l’image
- fond clair
- globules gris, souvent avec un centre plus clair
- petites taches très sombres : plaquettes
- globules coupés par le bord
- globules qui se touchent ou se superposent

### Image souhaitée
Garder seulement les globules :
- entiers
- isolés
- qui ne touchent pas le bord

### Algorithme utilisé

**Étape 1 — gris + seuillage inversé**  
Les globules sont plus sombres que le fond.  
On utilise donc `THRESH_BINARY_INV` : les globules deviennent blancs, le fond noir.  
Seuil Otsu obtenu : `199`.

**Étape 2 — boucher les trous**  
Le centre clair du globule crée un trou noir après seuillage.  
`binary_fill_holes` remplit ces trous. Sinon, un globule ressemblerait à un anneau.

**Étape 3 — ouverture**  
Une ouverture avec un disque 5×5 élimine les plaquettes, trop petites pour survivre à l’érosion.

**Étape 4 — watershed**  
Les globules collés forment un seul gros blob.  
La watershed cherche le centre de chaque globule, grâce à la carte de distance, puis coupe le blob.

**Étape 5 — filtres de forme**  
On retire un composant s’il :
- touche le bord
- est trop petit ou trop grand pour un globule entier
- n’est pas assez circulaire

**Étape 6 — dernier nettoyage**  
Si deux globules restent collés, le groupe n’est plus circulaire. On le retire.

### Résultat
Le notebook conserve **13 globules** isolés.  
C’est cohérent avec l’image souhaitée du sujet : plaquettes, bords et superpositions ont disparu.

---

## 9. Application — inclusions intra-globules

### Concept
Une inclusion est un petit détail anormal **à l’intérieur** d’un globule.

Dans l’image, elle apparaît comme une petite tache plus sombre que le reste du globule.

### Algorithme
1. Flouter légèrement l’image grise.
2. Dans les globules seulement, garder les pixels nettement plus sombres que leur voisinage.
3. Petite ouverture pour enlever le bruit.
4. Ignorer les tout petits objets, comme les plaquettes.
5. Afficher le globule en gris et l’inclusion en blanc.

### Résultat
Une seule cellule est retenue, avec `21` pixels d’inclusion.  
C’est le même type de résultat que l’image souhaitée du sujet.

Les deux autres taches du masque correspondent à des plaquettes : elles sont écartées parce que leur “cellule” est trop petite.

---

## 10. Ordre de travail pour le compte-rendu

1. Préparation : couleur → gris → binaire.
2. Érosion : 4 figures + commentaire taille/forme/itérations.
3. Dilatation : même chose.
4. Ouverture et fermeture : manuel vs `morphologyEx`, puis effet de la répétition.
5. Application globules : montrer chaque étape, pas seulement le résultat final.
6. Inclusions : masque + cellule annotée.

Pour chaque opération, donne :
- le nombre de pixels blancs
- l’effet visuel
- une phrase d’interprétation

---

## 11. Mini lexique

| Mot | Sens simple |
|---|---|
| Image binaire | image avec seulement du noir et du blanc |
| Élément structurant | petit tampon qui définit le voisinage |
| Érosion | ronge les objets blancs |
| Dilatation | fait grossir les objets blancs |
| Ouverture | érosion puis dilatation, enlève le petit bruit blanc |
| Fermeture | dilatation puis érosion, bouche les petits trous |
| Itération | nombre de fois où l’on répète l’opération |
| Composante connexe | un objet blanc d’un seul tenant |
| Circularité | mesure si une forme ressemble à un cercle |
| Watershed | méthode pour séparer des objets qui se touchent |
| Inclusion | petit détail à l’intérieur d’un globule |

---

## 12. Fichiers utiles

- `TP3.ipynb` : code du TP
- `TP3_explication.md` : ce guide
- `resultats_tp3/` : figures produites
- `images/globules.tif` : image de l’application
