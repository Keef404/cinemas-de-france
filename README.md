# Cartographie des cinémas en France

Notebook Python qui collecte sur Allociné des cinémas et leurs films à l'affiche, géolocalise chaque cinéma et les affiche sur une carte interactive.

> **English summary.** A Python notebook that scrapes cinema listings and current films from Allociné, geocodes each venue with Nominatim (OpenStreetMap), saves the result as JSON and renders an interactive Folium map. Solo university project.

![Carte des cinémas](docs/captures/carte-cinemas.jpg)

## Contexte

Projet du module R4.C.12 « Initiation au GéoWeb et au Mashup », BUT Informatique, IUT de Créteil-Vitry (UPEC), 2026.

## Rôle

Projet individuel : conception, collecte, géolocalisation, export et cartographie.

## Stack

Python, Requests, BeautifulSoup, pandas, Folium, API Nominatim, Jupyter.

## Architecture

```
Allociné (départements -> villes -> cinémas -> films)
        |  Requests + BeautifulSoup, pause de 3 s entre les pages
        v
Liste de dictionnaires Python
        |  Géocodage Nominatim (nom du cinéma + ville)
        v
carte_cinemas.html (Folium)  +  donnees_cinemas.json
```

Le notebook limite volontairement la collecte à un échantillon : 25 départements, puis 50 villes.

L'exécution conservée a recueilli 146 cinémas dans 49 villes ; 65 ont été géolocalisés et placés sur la carte. Améliorer le géocodage (recherche par adresse, solution de repli) est la principale piste.

## Lancement

```bash
python -m venv .venv
.venv\Scripts\activate      # Linux / macOS : source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Projet_Films_France.ipynb
```

Exécutez les cellules dans l'ordre. L'exécution est longue à cause des pauses entre requêtes.

## Données et usage responsable

Les données collectées ne sont pas publiées dans ce dépôt. Respectez les conditions d'utilisation d'Allociné et la [politique d'usage de Nominatim](https://operations.osmfoundation.org/policies/nominatim/). La structure des pages peut avoir changé depuis le projet. Fond de carte : OpenStreetMap et CARTO.

## Licence

Code sous licence MIT (voir `LICENSE`). La licence ne couvre pas les données issues de services tiers.

## Contact

Enock KUEVI : enock.kuevi@gmail.com
