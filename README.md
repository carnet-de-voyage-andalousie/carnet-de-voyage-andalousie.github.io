# Carnet de voyage · Andalousie

Carnet de voyage familial (séjour du 23 au 27 février 2027) : programme, charte, journées, lexique espagnol avec note de prononciation, la finca.

Page statique unique (`index.html`, `sw.js` pour le hors-connexion, `manifest.webmanifest`), publiée par GitHub Pages. Aucune donnée de la famille dans ce dépôt : la page lit une feuille Google Sheets dont l'identifiant arrive par le lien (`?k=<identifiant>`).

## Lancer en local

```
python3 -m http.server 8000
```

puis ouvrir `http://localhost:8000/?k=<identifiant>`.
