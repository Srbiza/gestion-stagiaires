# Gestion des stagiaires et des absences

Application web de gestion des stagiaires, des séances de cours, des présences et des statistiques. Projet individuel réalisé avec HTML, CSS et JavaScript.

## Aperçu

![Capture de l'application de gestion des stagiaires](screenshots/gestion-stagiaires.png)

## Fonctionnalités

- Ajouter, modifier, supprimer, rechercher et filtrer les stagiaires
- Gérer les séances de cours
- Enregistrer les présences et les motifs d'absence
- Afficher des statistiques de présence
- Conserver les données dans le `localStorage` du navigateur

## Lancer le projet

Aucune installation ni dépendance externe n'est nécessaire. Depuis ce dossier, lancez un petit serveur local :

```sh
python3 -m http.server 8000
```

Puis ouvrez [http://localhost:8000](http://localhost:8000).

Les données sont enregistrées uniquement dans le navigateur utilisé. Effacer les données du navigateur les supprimera; elles ne sont pas partagées avec d'autres utilisateurs ni sauvegardées sur un serveur.

## Technologies

- HTML5
- CSS3
- JavaScript
- `localStorage` du navigateur

Les valeurs préremplies sont des données de démonstration fictives. N'utilisez pas de vraies informations personnelles dans cette application.

Le rapport de cours contient des informations d'identification et la vidéo d'explication est volumineuse; ils sont gardés hors du dépôt par `.gitignore`.
