# Le pipeline CI/CD

```mermaid
graph LR
  A[PR] --> B[lint markdownlint]
  B --> C[build mkdocs --strict]
  C --> D[link-check lychee]
  D --> E[merge main]
  E --> F[deploy GitHub Pages]
```

## Jobs

| Job | Rôle | Outil |
|-----|------|-------|
| lint | Style Markdown | markdownlint-cli2 |
| build | Détecte liens / images cassés | `mkdocs build --strict` |
| link-check | Liens externes | Lychee |
| deploy | Publication | deploy-pages |

## Pourquoi `--strict` ?

Sans `--strict`, un lien mort passe inaperçu. Avec, la CI échoue et bloque le merge.
C'est la clé du Docs-as-Code.
