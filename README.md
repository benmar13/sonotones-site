# sonotones.com

Site statique de Sonotones : sélection de la semaine, playlist de tous les épisodes, archives.

- `index.html` : la page (aucune étape de build).
- `data/sonotones.json` : `selections` (n, date, title, plain, lead) et `episodes`.
- `img/` : visuels (sNN-XX.jpg pour les coups de cœur de la sélection NN).

## Ajouter une sélection (chaque lundi)
1. Ajouter la sélection dans `selections` (n suivant, date du lundi).
2. Ajouter ses épisodes dans `episodes`, avec `w` = numéro de la sélection, `k` = 1 pour les 5 coups de cœur.
   Champs : id, t (titre exact), s (émission · diffuseur), d (date de sortie), c (Récit vrai, Documentaire, Nature, Philosophie, Art & littérature), m (minutes), a (URL du mp3 de l'enclosure RSS, vide si introuvable), u (page de l'épisode), h (accroche des coups de cœur), i (image).
3. N'ajouter que des épisodes vérifiés dans le flux RSS ou l'API iTunes (`lookup?id=…&entity=podcastEpisode`).
