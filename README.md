# Écolia : logiciel de gestion scolaire

Prototype interactif d'un logiciel complet de gestion d'école, pensé d'abord pour le **téléphone** et utilisable aussi sur **ordinateur**.

## Ouvrir la démo

- **Sur téléphone ou ordinateur :** ouvrir `index.html` dans un navigateur (Chrome, Safari, Edge, Firefox). Rien à installer.
- Au premier lancement, la démo demande le **nom de l'école**. Il apparaît ensuite partout : menu, bulletins, reçus.

## Modules

| Module | Ce qu'il permet |
|---|---|
| Tableau de bord | Présences du jour, frais encaissés, moyenne générale, agenda, alertes |
| Élèves | Liste, recherche, fiche détaillée, inscription d'un nouvel élève |
| Enseignants | Équipe pédagogique, classes et contacts |
| Emploi du temps | Semaine type par classe (vue « jour » sur téléphone) |
| Notes et bulletins | Classement, bulletin trimestriel avec coefficients, rang et appréciation |
| Présences | Appel du jour en un geste : présent, absent, retard |
| Finances | Frais de scolarité, encaissements avec reçu numéroté, relances |
| Communication | Messages aux parents (SMS, application, e-mail) avec modèles |
| Paramètres | Nom de l'école, slogan, année scolaire, monnaie, couleur |

## Téléphone et ordinateur

- **Téléphone :** barre d'onglets en bas de l'écran (Accueil, Élèves, Appel, Finances, Plus), fenêtres qui montent depuis le bas, emploi du temps jour par jour.
- **Ordinateur :** menu latéral avec tous les modules, tableaux complets des notes, emploi du temps de la semaine entière.

## À savoir

- Il s'agit d'un **prototype de démonstration** : toutes les données (élèves, notes, paiements) sont **fictives**.
- Les modifications faites pendant la démo sont gardées uniquement dans le navigateur utilisé. Le bouton **Paramètres → Réinitialiser la démo** remet tout à zéro.
- Aucun message n'est réellement envoyé depuis le module Communication.

## Technique

Un seul fichier `index.html` (HTML, CSS et JavaScript, sans dépendance).
La version complète prévoit une base de données partagée, des comptes par rôle (direction, enseignants, comptabilité, parents) et l'envoi réel de SMS.
