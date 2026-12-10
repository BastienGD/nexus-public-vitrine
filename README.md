# Vitrine publique NEXUS

Page statique indépendante destinée à présenter le projet et à fournir une URL publique lorsque le formulaire Sign in with ChatGPT la demande.

## Contenu

Le dépôt ne doit contenir que cette vitrine statique et ses instructions de publication. Il ne contient ni code applicatif NEXUS, ni données utilisateur, ni authentification, ni paiement, ni tarifs. La page indique clairement que le produit est en développement privé et qu’aucun accès public n’est proposé.

Le contenu reprend la direction éditoriale de la présentation commerciale existante dans `NEXUS-LANDING-01` (commit `2f820876dd7b9aff711450be827039b8d81277d0`), avec un texte et une mise en forme statiques propres à cette page. Aucun code applicatif, screenshot, style applicatif ou comportement dynamique de NEXUS n’est inclus.

## Publication gratuite sur GitHub Pages

GitHub Pages est gratuit pour un dépôt public avec GitHub Free. Le dépôt et les fichiers sources de la vitrine seront donc publics. Son contenu ne doit jamais être mélangé au dépôt NEXUS.

Après autorisation de publication :

1. Créer un dépôt GitHub dédié, public, par exemple `nexus-public-vitrine`.
2. Y pousser uniquement les fichiers présents dans ce dossier (`index.html`, `site.css`, `halo.svg`, `.nojekyll`, `README.md`).
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, la branche `main` et le dossier `/(root)`.
4. Attendre la publication, vérifier l’URL `https://<compte>.github.io/nexus-public-vitrine/` et activer **Enforce HTTPS**.
5. Vérifier la page publiée et reporter son URL dans le formulaire Sign in with ChatGPT.

GitHub précise que Pages n’est pas destiné à l’hébergement d’un service SaaS commercial ni aux transactions sensibles. La présente version reste une page d’information sans transaction ni collecte. Confirmer l’adéquation avec les règles GitHub et avec les exigences du formulaire avant de s’en servir comme page officielle.

Aucun dépôt distant n’a été créé, aucun code n’a été poussé et Pages n’a pas été activé.
