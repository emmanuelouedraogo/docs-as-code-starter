# Docs-as-Code Starter

Exemple minimal et fonctionnel : **MkDocs Material + GitHub Actions + GitHub Pages**.

## Démarrage

```bash
pip install -r requirements.txt
mkdocs serve
```

Puis ouvrez <http://127.0.0.1:8000>.

## Pipeline

1. `lint` : markdownlint sur `docs/**/*.md`
2. `build` : `mkdocs build --strict` (échoue si lien mort / image manquante)
3. `link-check` : Lychee vérifie les liens externes
4. `deploy` : sur `main` uniquement, publie `./site` sur GitHub Pages

Activez Pages : `Settings > Pages > Source: GitHub Actions`.

## Structure

```text
docs/
  index.md
  guides/quickstart.md
  guides/pipeline.md
  adr/0001-docs-as-code.md
mkdocs.yml
requirements.txt
.github/workflows/docs.yml
```
