# Blog du CAPE — Cercle d'analyse politique et électorale

Site Quarto (blog) des billets du CAPE.

## Structure

```
_quarto.yml                 configuration du site (thème, navigation, options)
index.qmd                   page d'accueil : liste des billets
a-propos.qmd                page « À propos » (à compléter)
favicon.svg                 icône du site
styles/cape.scss            mise en page (polices, couleurs, figures)
styles/cape-dark.scss       variante mode sombre
styles/progress.html        barre de progression de lecture
assets/js/cape-viz.js       bibliothèques graphiques (Observable Plot 0.6.19 + d3 7.9.2) hébergées localement
posts/AAAA-MM-JJ-slug/      un dossier par billet (index.qmd + images)
```

## Ajouter un billet

1. Créer un dossier `posts/AAAA-MM-JJ-titre-court/` avec un fichier `index.qmd` :

   ```yaml
   ---
   title: "Titre du billet"
   subtitle: "Chapô"
   description: "Chapô (affiché dans la liste des billets)"
   date: AAAA-MM-JJ
   categories: [Sondages]
   image: une-image.png
   ---
   ```

   L'auteur (CAPE), le sommaire et le bloc « Citer ce billet » sont ajoutés automatiquement (`posts/_metadata.yml`).

2. Écrire le texte en Markdown ; notes de bas de page : `texte[^1]` puis `[^1]: Référence.`

3. Prévisualiser : `quarto preview`

## Publication (GitHub Pages)

Site en ligne : <https://raiv947-spec.github.io/cape-blog/>

Le dépôt contient :

- `site.zip` : le site généré par Quarto (contenu du dossier `_site/`) ;
- `cape-blog-sources.zip` : les sources du projet Quarto ;
- `.github/workflows/deploy.yml` : à chaque envoi sur `main`, GitHub décompresse `site.zip` et publie le site.

Pour mettre à jour le site : modifier les sources, lancer `quarto render`, zipper le contenu de `_site/` en `site.zip`, puis remplacer `site.zip` dans le dépôt (« Add file » → « Upload files »).
