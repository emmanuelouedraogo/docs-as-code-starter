# ADR 0001 : Docs-as-Code avec MkDocs

- Statut : accepté
- Date : 2026-11-30

## Contexte

La documentation était dispersée (wiki, Google Docs) et jamais à jour.

## Décision

Centraliser en Markdown dans Git, générer avec MkDocs Material, déployer via GitHub Actions.

## Conséquences

- Revue de doc en PR obligatoire
- Liens vérifiés en CI
- Site statique sur GitHub Pages
