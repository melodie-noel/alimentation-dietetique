# Architecture du projet — site de Mélodie Noël

Documentation technique destinée à toute personne qui reprend le développement du site.

> Ce fichier vit dans le dépôt (`docs/`) et **n'est pas publié** sur le site : il n'est pas copié dans `_site/` et n'est donc jamais accessible publiquement. Le guide destiné à Mélodie, lui, est servi dans `/admin` (voir plus bas).

---

## 1. En bref

Site **vitrine** statique : il présente l'activité, ne vend rien en ligne et ne stocke aucune donnée sensible. Les visiteurs contactent Mélodie via le formulaire, Doctolib ou le téléphone.

- **URL de prod** : <https://www.alimentation-dietetique.com>
- **Dépôt** : `melodie-noel/alimentation-dietetique`
- **Édition du contenu** : Decap CMS sur `/admin` (auth DecapBridge)

---

## 2. Stack

| Rôle | Outil | Détail |
|---|---|---|
| Générateur de site statique | **Eleventy v3** | `eleventy.config.js` ; gabarits **Nunjucks** (`.njk`) |
| Interface d'édition (CMS) | **Decap CMS** | servi sur `/admin` ; config `src/admin/config.yml` |
| Authentification du CMS | **DecapBridge** | PKCE + git-gateway, sans serveur à héberger |
| Hébergement / build | **Netlify** | build depuis les sources, Node 20 |
| Code source | **GitHub** | `melodie-noel/alimentation-dietetique` |

### Branches

| Branche | Environnement | Comportement |
|---|---|---|
| `main` | **Production** → www.alimentation-dietetique.com | indexable (robots ouverts, sitemap, canoniques) |
| `preprod` | **Préproduction** (aperçu) | `noindex`, robots fermés |

**Modèle mental** : un commit poussé sur une branche déclenche un build Netlify, qui exécute `npm run build` (→ Eleventy génère `_site/`), puis publie. Le CMS écrit lui-même des commits via DecapBridge : éditer le contenu = commit = redéploiement.

---

## 3. Arborescence

```
alimentation-dietetique/
├── eleventy.config.js      # config Eleventy : filtres + transform typo FR
├── netlify.toml            # build = "npm run build", publish = "_site", Node 20
├── package.json            # "build": "eleventy", "serve": "eleventy --serve"
├── docs/
│   └── ARCHITECTURE.md     # CE FICHIER (non publié)
└── src/
    ├── _data/              # LE CONTENU (JSON) de chaque page
    │   ├── home.json
    │   ├── entreprise.json
    │   ├── accompagnements.json
    │   ├── apropos.json
    │   ├── contact.json
    │   └── site.js         # détection d'environnement (prod / preprod)
    ├── _includes/
    │   ├── base.njk        # gabarit HTML global (head, header, footer)
    │   └── blocks.njk      # macro des "blocs libres"
    ├── admin/
    │   ├── index.html      # charge Decap + bouton/panneau "Guide"
    │   ├── config.yml      # config Decap CMS (collections, champs, backend)
    │   └── guide.html      # guide pédagogique de Mélodie (servi dans /admin)
    ├── assets/
    │   ├── css/style.css   # styles du site + tokens de design (:root)
    │   ├── js/             # scripts front
    │   ├── img/            # médias (media_folder du CMS)
    │   └── flyers/         # PDF (plaquettes)
    ├── index.njk           # page Accueil
    ├── entreprise.njk
    ├── accompagnements.njk
    ├── apropos.njk
    ├── contact.njk
    ├── mentions-legales.njk
    ├── confidentialite.njk
    ├── robots.njk          # robots.txt (dépend de l'environnement)
    └── sitemap.njk         # sitemap.xml (dépend de l'environnement)
```

> **Jamais versionnés / jamais commités** : `_site/` (sortie du build) et `node_modules/`. Ils sont régénérés par Netlify à chaque build. Si Git « ne voit pas » une modif de config, vérifier qu'on édite bien `src/admin/config.yml` et non la copie générée `_site/admin/`.

---

## 4. Modèle de données (pièce maîtresse)

Le contenu n'est pas écrit en dur dans les templates. Il circule entre **trois fichiers** qui doivent rester cohérents :

```
config.yml  ↔  src/_data/*.json  ↔  *.njk
(champs CMS)    (valeurs stockées)   (affichage)
```

Exemple : un champ `hero.title` déclaré dans `config.yml` (collection `pages` → fichier `home`) est stocké dans `src/_data/home.json` et rendu dans `src/index.njk` par `{{ home.hero.title | rich | safe }}`.

> **Règle d'or** : si on ajoute/renomme un champ, le modifier aux **trois** endroits. Un `name:` en double dans `config.yml` casse le CMS avec `YAMLSemanticError: Map keys must be unique` — valider avec le parser **eemeli/yaml** (celui qu'utilise Decap), pas seulement PyYAML.

### Filtres Nunjucks personnalisés (`eleventy.config.js`)

| Filtre | Rôle |
|---|---|
| `rich` | Le « vocabulaire » : `**gras**`, `*italique*`, `==mot==` → `<span class="kw">`, `__mot__` → `<span class="hand">`, saut de ligne → `<br>` |
| `nl2br` | Échappe le HTML et convertit les retours ligne en `<br>` |
| `md` | Markdown complet (markdown-it) pour les **blocs libres** ; liens externes en `target="_blank" rel="noopener"` |

Et un **transform** `frenchTypography` qui applique les espaces insécables avant `: ; ! ?` et dans les guillemets `« »`, sur tout le HTML sauf `<script>`/`<style>`.

> `markdown-it` est une dépendance transitive d'Eleventy : le filtre `md` fonctionne sans l'ajouter à `package.json`.

### Blocs libres

Widget `list` Decap avec `types` (`text` / `imageText`), stocké dans le champ `blocks` de chaque page, rendu par la macro `freeBlocks()` de `src/_includes/blocks.njk`. Le corps passe par le filtre `md`.

### Design

Tokens dans `:root` (`src/assets/css/style.css`). Polices : **Hanken Grotesk** (texte) + **Caveat** (classe `.hand`, manuscrit).

```
--soleil #F2CA47   --clem #F4863F   --corail #EE5B47   --terra #B85420
--vert #4E9D3F     --noir #1E1B17   --ink #34312A
--creme #FFFBF2    --sable #FBF4E4  --line #ECE3D2
```

---

## 5. Build, environnement & déploiement

### Développer en local

```bash
npm install              # installe les dépendances
npm run serve            # (ou npx @11ty/eleventy --serve) → http://localhost:8080
npm run build            # génère _site/ (ce que fait Netlify)
```

### Détection d'environnement (`src/_data/site.js`)

Netlify expose la variable `BRANCH`. Le fichier calcule : `isProd = (BRANCH === "main" || SITE_ENV === "prod")`. Selon `isProd`, le site bascule : robots ouverts/fermés, `noindex`, canoniques, sitemap. Cache-busting des assets via `?v={{ build }}`. On peut forcer la prod en local avec `SITE_ENV=prod`.

### Netlify (`netlify.toml`)

```toml
[build]
  command = "npm run build"
  publish = "_site"
[build.environment]
  NODE_VERSION = "20"
```

### Decap CMS + DecapBridge

Backend `git-gateway`, `auth_type: pkce`, points d'entrée DecapBridge sur le site d'ID `195a58bc-fe46-462c-903f-3be9e7eb38fe`. `publish_mode: editorial_workflow` (brouillon → contrôle → publication). Médias dans `src/assets/img` (`public_folder: /assets/img`).

> **À vérifier côté DecapBridge (decapbridge.com)** : le site doit pointer vers le dépôt `melodie-noel/alimentation-dietetique` et **autoriser l'URL de prod** `https://www.alimentation-dietetique.com`. Sinon la connexion au `/admin` échoue.

### Le guide de Mélodie dans `/admin`

`src/admin/index.html` charge Decap puis ajoute un bouton flottant « 📖 Guide d'utilisation » et un panneau latéral (iframe) qui affiche `src/admin/guide.html`. Ces éléments sont en `position:fixed`, **hors du conteneur CMS** (`#nc-root`), donc ils n'interfèrent pas avec l'éditeur et survivent aux mises à jour de Decap.

**Le bouton n'apparaît qu'une fois l'utilisateur connecté à Decap.** La détection se fait via le `localStorage` : Decap y conserve l'utilisateur authentifié sous la clé `decap-cms-user` (ou `netlify-cms-user` sur d'anciennes versions). Un `setInterval` (800 ms) + un écouteur `storage` basculent la classe `.is-visible` sur le bouton et referment le panneau à la déconnexion.

> **Important — ce n'est PAS une vraie barrière de sécurité.** `guide.html` reste un fichier statique accessible en direct par URL (`/admin/guide.html`), comme `config.yml`. Le gating est purement visuel/UX (il ne s'affiche qu'après connexion). C'est acceptable ici parce que le guide **ne contient aucune information sensible** — tout le technique est dans ce `docs/ARCHITECTURE.md`, lui non publié. Pour une vraie protection côté serveur, il faudrait servir le document via une fonction Netlify avec mot de passe (non retenu).

---

## 6. Pièges à connaître

- **Cohérence config.yml ↔ branche** : `backend.branch` et `backend.repo` doivent correspondre à la prod réelle (`main` / `melodie-noel/alimentation-dietetique`). Une divergence = CMS qui édite le mauvais dépôt.
- **Clé YAML en double** : cause n°1 de CMS cassé. Chaque entrée de section commence par `- label:` ; un `- label:` oublié fait glisser un `name:` au mauvais niveau.
- **Les aides (hints) du CMS** : Decap interprète le markdown dans les hints. Pour montrer la syntaxe `**`/`==` sans qu'elle soit « rendue », l'encadrer de backticks dans le hint.
- **Piège Finder (macOS)** : remplacer un dossier par glisser-déposer peut écraser au lieu de fusionner. Vérifier ensuite avec `git status`.
- **Ne jamais committer** `_site/` ni `node_modules/` (déjà dans `.gitignore`).
- **Deux documents, deux publics** : `src/admin/guide.html` (pédagogique, public par URL) et ce `docs/ARCHITECTURE.md` (technique, non publié). Les garder à jour en parallèle.

---

*Projet réalisé et maintenu par NAO INSIGHT — Adeline.*
