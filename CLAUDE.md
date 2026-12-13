# To Oumou

## Rôle
PharmaLab Pro : plateforme de révision en pharmacologie (DFGSP2/3) faite pour Oumou ; site statique déployé sur Vercel.

## Stack
HTML/JS statique (PWA), scripts Python de génération du contenu, Vercel.

## Lancer
```bash
python3 -m http.server 8080      # puis http://localhost:8080/
python3 build_clean_dfgsp3.py     # régénère le portail après modification des données
```

## Tester
Pas de tests : ouvrir apprendre.html et lire.html via le serveur local. Déploiement : voir DEPLOY.md.
