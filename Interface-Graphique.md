# Interface Graphique - LabView & NiVision

## Mise en place Vision Assistant

Le logiciel Vision Assistant permet de mettre en place des fonctions réfléchies afin d'analyser une image suivant différents critères. De cette façon lorsque l'on débute avec ce logiciel la fenêtre s'ouvre avec une nouvelle inspection.
{Figure 4.1} 
Lorsque l'on décide d'installer une fonction, il suffit de se diriger vers le bas gauche de la fenêtre où l'on trouve une liste de fonctions suggérées. Si l'on décide d'insérer une fonction, on la sélectionne et elle s'affiche dans la barre juste à côté. On peut choisir plusieurs fonctions, elles s'affichent alors les unes à la suite des autres. Pour une suite de fonctions au préalablement choisies on obtient un premier résultat, présent à la figure 4.2.
{Figure 4.2}
Nous concernant les fonctions choisies sont représentées à la figure 4.3.
{Figure 4.3}

### Fonction Get Image / Acquire Image

Lorsque l'on décide de lancer une suite d'opération il est nécessaire de s'assurer que l'image dont on souhaite faire des analyses soit bien acquise par le logiciel. Ainsi on charge l'image par l'intermédiaire de la fonction Get Image. Utiliser cette fonction permettra par la suite de charger plusieurs images pour une analyse plus conséquente. Cependant cette fonction reste provisoire puisqu'elle n'a pas un rendu efficacité très important. C'est pourquoi on préférera la fonction Acquire Image qui aura pour but de capturer des images à partir d'un fichier vidéo.

### Fonction Threshold

Le but de cette fonction est de convertir l'image acquise en binaire prenant des valeurs comprises entre 0 et 1 (noir ou blanc) pour permettre un traitement image plus performant. Suivant si un pixel atteint une valeur limite on considérera la présence d'un marron, alors le pixel changera de couleur et sera affiché en bleu. Le résultat de cette opération est visible à la figure 4.5.
{Figure 4.5}

### Fonction Look Up Table

Ainsi grâce à la fonction précédente, on obtient un ensemble de pixels sélectionnés qui déterminent la présence d'un marron. L'objectif est alors d'associer à ces pixels une seule et même valeur pour permettre de mieux les distinguer. Ici on choisira de les afficher en blanc comme à la figure 4.6.
{Figure 4.6}

### Fonction Adv. Morphology

L'ensemble des pixels blancs ne définissent pas tous le contour ou la forme d'un marron. On relève la présence de trous et de contours pas ou peu rectilignes. Ainsi cette fonction va utiliser des opérations morphologiques pour combler ces défauts.
Le résultat alors obtenu est présent à la figure 4.7.
{Figure 4.7}

### Fonction Particle Analysis

Finalement après avoir lisser et détecter les marrons il ne reste plus qu'a les analyser. C'est grâce à cette dernière fonction que nous allons pouvoir sélectionner différents critères pour déterminer la position relative de ces marrons par exemple. Une fenêtre s'ouvre alors et la sélection peut avoir lieu.
{Figure 4.8}

### Interface graphique

Le résultat de cette suite d'opération peut être vu dans une interface graphique regroupant différents sous ensembles:
- Une fenêtre pour permettre le chargement d'une image 
- Une fenêtre informant le nombre d'éléments détectés
- Une fenêtre pour les dimensions des éléments
- Un aperçu du résultat après traitement
- Un tableau récapitulant les positions relatives des éléments
{Figure 4.9}



