# Pages de test du widget Atvisor

Une page par commune, protégée par mot de passe avec StatiCrypt et publiée par GitHub Pages depuis `docs/`.

- Source en clair : `src/<commune>/index.html`, jamais commitée (`src/` est ignoré).
- Page publiée : `docs/<commune>/index.html`, chiffrée.

Chiffrer une page :

```bash
npx staticrypt src/jodoigne/index.html -d docs/jodoigne
```

URL : `https://atvisor.github.io/public-widget/jodoigne/`. Le domaine `atvisor.github.io` doit figurer dans les domaines autorisés du site, en staging uniquement.
