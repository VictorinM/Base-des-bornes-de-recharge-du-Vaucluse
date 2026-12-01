# Bornes de recharge du Vaucluse, de l'open data à la carte

Projet de géomatique. À partir du fichier national ouvert des bornes de recharge,
je construis une base propre et fiable du Vaucluse avec FME, je la charge dans
PostGIS, je l'analyse, et je publie une carte.

![Bornes de recharge par commune dans le Vaucluse](docs/carte_bornes_vaucluse.png)

## Objectif
Transformer une donnée publique en vrac en une base sûre et exploitable, pour
voir où le Vaucluse est équipé en bornes et où tout reste à faire.

## Données
- Fichier consolidé national des bornes de recharge, IRVE, open data data.gouv.fr. 169 279 bornes au départ.
- Communes du Vaucluse, IGN ADMIN EXPRESS.

## Méthode, avec FME
Une chaîne de traitement complète et reproductible.
1. Lecture du fichier national.
2. Sélection du Vaucluse par le code INSEE de la commune.
3. Suppression des doublons sur l'identifiant unique de borne.
4. Contrôle qualité, je garde seulement les positions fiables.
5. Écriture dans un GeoPackage et dans une base PostGIS, en points WGS84.
6. Croisement des bornes avec les communes, et calcul des indicateurs.

![Chaîne de traitement FME](docs/workspace_fme.png)

## Une découverte de qualité des données
En cartographiant, j'ai repéré des bornes loin du Vaucluse, à Vouziers dans les
Ardennes. Leur code postal 08400 avait perdu son zéro et était écrit 8400, qui
commence par 84. Et beaucoup de vraies bornes du Vaucluse n'avaient pas de code
postal. En filtrant par le code INSEE, plus fiable, ma base est passée de 645 à
883 bornes, plus juste et plus complète.

## Résultats
- 883 bornes fiables, toutes rattachées à une commune.
- 51 communes équipées, et 100 communes sur 151 sans aucune borne.
- Forte concentration dans les grandes villes, Avignon 276 bornes, Orange 115, Le Pontet 78.
- L'analyse montre où installer de nouvelles bornes en priorité, dans les communes sans équipement.

## Outils
FME Form, PostGIS et PostgreSQL, GeoPackage, SQL, ArcGIS Online.

## Structure du dépôt
- data/raw, données sources. Le fichier national n'est pas inclus car trop volumineux, voir le lien de téléchargement plus bas.
- data/processed, données nettoyées et résultats.
- fme, le workspace FME.
- docs, documentation détaillée et captures.

## Reproduire le projet
1. Télécharger le fichier consolidé IRVE sur data.gouv.fr, https://www.data.gouv.fr/datasets/5448d3e0c751df01f85d0572/, et le placer dans data/raw.
2. Ouvrir le workspace fme/irve_vaucluse.fmw.
3. Lancer le traitement. Il produit la base propre et les résultats.

## Auteure
Victorine Maximilienne Djetcheu Toko

Portfolio, https://portfolio-victorine-djetcheu.netlify.app

LinkedIn, https://linkedin.com/in/victorine-maximilienne-djetcheu-toko

GitHub, https://github.com/VictorinM
