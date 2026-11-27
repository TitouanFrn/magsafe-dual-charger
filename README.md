# Support MagSafe pour recharger deux appareils

> Projet d'ingénierie documenté sur mon portfolio : **https://titouanfrn.github.io/magsafe.html**
> Mots-clés : Conception 3D, STL, impression 3D, MagSafe

Un objet conçu de A à Z : croquis, rendus, modélisation 3D de 7 pièces et fichiers STL à imprimer.

## Présentation du projet

J'avais deux supports MagSafe qui traînaient, chacun de son côté. Plutôt que de les laisser inutilisés, j'ai décidé de les réunir dans **un seul objet capable de recharger deux appareils en même temps**.

Le principe : un socle plat qui porte un premier chargeur, et un bras articulé qui soutient le second à hauteur d'yeux, orientable. Tout est modélisé de zéro et conçu pour s'imprimer en 3D.

## Démarche

1.  **Croquis cotés.** J'ai dessiné à la main l'objet sous plusieurs angles, avec les dimensions de chaque élément.
2.  **Rendus d'idée.** J'ai donné mes croquis et mes cotes à une IA pour générer des images réalistes. Cela m'a permis de comparer des formes (tête de chargeur ronde ou carrée) avant de modéliser.
3.  **Modélisation 3D.** J'ai créé les 7 pièces en STL à partir de zéro, en reprenant mes cotes. Toutes les pièces s'emboîtent parfaitement.
4.  **Impression et assemblage.** Les fichiers STL sont prêts pour l'impression 3D, et les pièces se montent sans retouche.

## Rendus d'idée

Ces trois images ont été générées par IA à partir de mes croquis et de mes cotes. Ce sont des rendus de projet, pas des photos de l'objet final.

<figure>
<a href="images/rendu-idee.jpg"><img src="images/rendu-idee.jpg" alt="Rendu de l&#39;idée : socle avec un chargeur rond et bras articulé portant un second chargeur rond" /></a>
<figcaption>L'idée de départ : tête ronde sur un bras articulé.</figcaption>
</figure>

<figure>
<a href="images/rendu-haut.jpg"><img src="images/rendu-haut.jpg" alt="Rendu en vue du haut : tête carrée sur bras articulé, chargeur rond intégré dans le socle" /></a>
<figcaption>Vue du haut : tête carrée et chargeur intégré au socle.</figcaption>
</figure>

<figure>
<a href="images/rendu-dos.jpg"><img src="images/rendu-dos.jpg" alt="Rendu de dos : bras avec fente, charnière, prise USB-C et sortie de câble sur le socle" /></a>
<figcaption>Vue de dos : fente dans le bras, prise USB-C et sortie de câble.</figcaption>
</figure>

## Modèles 3D

Les fichiers STL sont dans le dossier [stl/](stl/). GitHub les affiche directement en 3D (clique sur un fichier).

## Les 7 pièces

| N°  | Pièce                | Dimensions (mm)  | Fichier                             |
|-----|----------------------|------------------|-------------------------------------|
| 1   | Base                 | 75 × 100 × 11    | [STL](stl/01-base.stl)              |
| 2   | Support de charnière | 40 × 15 × 26     | [STL](stl/02-support-charniere.stl) |
| 2   | Douille              | 1 × 13 × 13      | [STL](stl/03-douille.stl)           |
| 3.1 | Axe 1                | 40 × 8 × 8       | [STL](stl/04-axe-1.stl)             |
| 3.2 | Axe 2                | 29 × 8 × 8       | [STL](stl/05-axe-2.stl)             |
| 4   | Bras                 | 22 × 106 × 13    | [STL](stl/06-bras.stl)              |
| 5   | Support haut         | 66,5 × 66,5 × 26 | [STL](stl/07-support-haut.stl)      |

La numérotation suit l'ordre de conception : socle, articulation (support de charnière, douille, axes), bras, puis support du chargeur du haut.

Visualisation 3D interactive : https://titouanfrn.github.io/magsafe.html

---

## Auteur

Titouan Fourneau, étudiant ingénieur en systèmes embarqués à l'ESIEE Paris
([LinkedIn](https://www.linkedin.com/in/titouan-fourneau-4245a0288/) · [Portfolio](https://titouanfrn.github.io)).

## Licence

Distribué sous licence MIT, voir [LICENSE](LICENSE).
