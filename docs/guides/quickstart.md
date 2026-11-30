# Guide de démarrage

## 1. Éditer

Modifiez n'importe quel `.md` dans `docs/`.

Bonnes pratiques :

- Une phrase par ligne (facilite les diffs)
- Titres hiérarchiques `#`, `##`, `###`
- Liens relatifs : `[Pipeline](pipeline.md)`

## 2. Prévisualiser

```bash
mkdocs serve
```

## 3. Merger

1. Ouvrez une PR
2. Vérifiez les checks `lint / build / link-check`
3. Mergez vers `main` pour déployer
