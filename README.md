# Coupe des Filières · Live

Page web de classement en direct pour la Coupe des Filières (GL contre ARS).

## Équipes

- Compilateurs
- Routeurs
- Debuggers
- Pare-feu

## Fichiers

- `index.html` : structure de la page et tableau du classement.
- `donnees.js` : résultats des matchs (contribution Dev A).
- `classement.js` : calcul et affichage du classement (contribution Dev B).
- `style.css` : présentation de la page (contribution Dev C).

## Règles de classement

Une victoire rapporte 3 points, un match nul 1 point à chaque équipe et une défaite 0 point. Les équipes sont classées par nombre de points décroissant, puis par différence de buts décroissante.

## Lancer le site

Ouvrir `index.html` dans un navigateur. Une fois les contributions intégrées, les données et le calcul sont chargés depuis les fichiers JavaScript et le style depuis `style.css`.

## Travail en équipe

Chaque développeur pousse sa branche et ouvre une Pull Request vers `main`. Une autre personne relit les changements avant leur fusion. La version livrée est identifiée par le tag `v1.0`.
