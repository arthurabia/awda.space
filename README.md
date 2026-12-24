# a.w.d.a.

Blog personnel d’a.w.d.a., généré avec Hugo. Les articles sont des fichiers Markdown versionnés dans GitHub ; il n’y a ni base de données, ni JavaScript côté visiteur, ni asset servi par un tiers.

## Publier un article

1. Sur GitHub, ouvrir `content/posts/`.
2. Choisir **Add file → Create new file** ou **Upload files** pour déposer un `.md`.
3. Ajouter le front matter puis le contenu, par exemple :

```markdown
---
title: "Mon nouvel article"
date: 2026-12-24T10:00:00+01:00
description: "Une courte description de l’article."
slug: "mon-nouvel-article"
---

Le texte de l’article commence ici.
```

4. Committer sur la branche déployée, normalement `main` après fusion d’une PR.

Le titre, la date et la description sont affichés dans les métadonnées du site. Le `slug` détermine l’URL : `/mon-nouvel-article/`. Sans `slug`, Hugo utilise le nom du fichier. Les accents sont acceptés. Hugo ajoute un slash final aux URLs canoniques.

Les articles sont triés par date décroissante sur l’accueil et dans `/feed.rss`. Ajouter `draft: true` dans le front matter empêche sa publication le temps de le retravailler.

Pour modifier la page « à propos », éditer `content/a-propos.md`. Conserver son `url` pour ne pas changer son adresse.

## Développement local

Utiliser Hugo 0.141.0, la version épinglée dans `statichost.yml`, puis :

```sh
hugo server
```

Le site de prévisualisation est disponible sur `http://localhost:1313/`. Pour générer les fichiers statiques :

```sh
hugo --destination public
```

## Déploiement sur statichost.eu

Le fichier `statichost.yml` indique à statichost.eu l’image Docker, la commande `hugo` et le dossier `public` à publier.

1. Fusionner la PR dans `main`.
2. Dans [builder.statichost.eu](https://builder.statichost.eu), créer un site connecté à ce dépôt et à la branche `main`.
3. Lancer un premier build et vérifier le site sur son URL statichost temporaire.
4. Dans **Settings → Domains**, ajouter `awda.space`, et éventuellement `www.awda.space`, avant de modifier le DNS.
5. Configurer le webhook GitHub vers `https://builder.statichost.eu/VOTRE_SITE` pour rebuild à chaque push, comme décrit dans [la documentation statichost.eu](https://www.statichost.eu/docs/integrations/webhooks/).
6. Quand le build et le domaine sont validés, faire pointer le DNS vers `SITENAME.statichost.page` : `ALIAS` ou `ANAME` pour le domaine racine, `CNAME` pour `www`. Les enregistrements `A` et `AAAA` de secours sont documentés dans [le guide des domaines](https://www.statichost.eu/docs/domains/).

Le site Blot reste en ligne jusqu’à cette dernière étape. HTTPS est généré par statichost.eu lors de la première requête sur le domaine configuré.

## Structure

```text
content/
├── posts/                 Un fichier Markdown par article
└── a-propos.md            Page « à propos » bilingue
layouts/                   Templates HTML et RSS
static/
├── css/style.css          Mise en forme du site
├── fonts/                 Golos Text auto-hébergé et licence OFL
└── _redirects             Anciennes URLs sans slash final
hugo.toml                  Configuration du site
statichost.yml             Build et publication statichost.eu
```

Le flux RSS complet est publié sur `/feed.rss` et le sitemap sur `/sitemap.xml`.
