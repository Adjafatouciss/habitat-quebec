# Habitat Québec – Gestion immobilière (version web)

Application de gestion d'une agence immobilière : maisons, clients et agents, avec un accès différent selon le rôle (administrateur, agent, client).

C'est la version web de mon projet de session en C# Windows Forms (cours de programmation, DEC en Techniques de l'informatique). L'agence et toutes les données sont fictives.

## Démo

Comptes de test :

| Rôle | Numéro | Mot de passe |
|------|--------|--------------|
| Administrateur | ADM01 | admin123 |
| Agent | AG01 | agent123 |
| Client | C001 | client123 |

Les modifications sont enregistrées dans le navigateur (localStorage). Le bouton « Réinitialiser les données de démo », en bas de page, remet les données de départ.

## Fonctionnalités

- **Connexion par rôle** avec messages d'erreur clairs et comptes de démonstration.
- **Tableau de bord** propre à chaque rôle : indicateurs, valeur des maisons à vendre par ville, commission potentielle pour l'agent.
- **Maisons** : catalogue en fiches, recherche (ville, numéro, province), filtres (type, modèle, statut) et tri par prix. Ajout, modification et suppression pour l'admin et les agents ; lecture seule pour les clients (sans le propriétaire).
- **Clients** : l'admin voit tous les clients et choisit leur agent dans une liste. L'agent ne voit que ses propres clients, qui lui sont assignés automatiquement.
- **Agents** : l'admin gère l'équipe et les commissions. Les agents et les clients voient l'annuaire, sans les mots de passe.
- **Mon profil** : l'agent ou le client modifie ses propres informations.
- **Validation** : numéros uniques, courriel, téléphone à 10 chiffres, prix > 0, commission entre 0 et 15 %, mot de passe d'au moins 4 caractères.
- **Suppression sûre** : confirmation, gestion des liens (une maison sans client devient « sans propriétaire », un client sans agent devient « non assigné ») et bouton **Annuler** pendant quelques secondes.
- Interface responsive (ordinateur et mobile), thème clair et sombre.

## Améliorations par rapport à la version Windows Forms

| Version WinForms | Version web |
|---|---|
| Mots de passe visibles dans les grilles et les formulaires | Jamais affichés dans les listes ; champ masqué avec bouton « Afficher » |
| Plantage si le prix ou le pourcentage n'est pas un nombre (`Convert.ToDecimal`) | Validation avec message d'erreur |
| Propriétaire et agent saisis à la main | Choisis dans une liste déroulante |
| Navigation fiche par fiche (Premier / Suivant…) | Recherche, filtres et tri instantanés |
| Plantage si une table est vide après une suppression | États vides gérés |
| Chaîne de connexion répétée dans chaque formulaire | Une seule couche de données |
| Pas d'annulation possible | Confirmation et bouton Annuler |

## Technologies

HTML, CSS et JavaScript, sans framework et sans serveur : tout tient dans un seul fichier `index.html`.

## Mettre en ligne sur GitHub Pages

1. Créer un dépôt public et y déposer `index.html` et `README.md`.
2. Dans *Settings → Pages*, choisir la branche `main` et le dossier `/ (root)`.
3. Le site sera disponible à `https://<utilisateur>.github.io/<depot>/`.
