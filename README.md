# ArchiveList PDF

Une application web **single-page** pour générer des PDF illustrés de vos listes de films et séries, dans un style inspiré de Jellyfin.

![Capture d'écran](CAPTURE%20JELLYFIN.png)

## Fonctionnalités

- 📂 **Import** d'une liste `.txt` ou d'un fichier `.json` exporté précédemment
- 🔀 **Fusion intelligente** — ajouter à une liste existante ou la remplacer
- 🔍 **Détection des doublons** — certains (titre + année) ignorés automatiquement, probables soumis à confirmation
- 🔎 **Recherche automatique** des affiches et métadonnées via l'API TMDB
- ✅ **Validation** interactive — cocher/décocher, modifier titre/année/saisons, changer l'affiche
- 🎨 Choix d'affiche TMDB ou fichier local
- 📄 **Génération PDF** style Jellyfin — 7 colonnes, fond noir, affiches haute qualité
- 📚 **Historique** des PDF générés (localStorage) avec export par session ou global
- 🗑 **Vidage** de l'historique en un clic

## Format du fichier `.txt`

Le fichier doit comporter deux sections (`Série` / `Films`), une entrée par ligne :

```
Série

Breaking Bad (intégrale)
Cobra Kai (intégrale)
The Mandalorian (intégrale)
Mercredi (2 saisons)
Below (mini série)

Films

Inception 2010
Dune 2021
Fantômas 1964
```

**Syntaxe reconnue par ligne :**

| Mot-clé dans la ligne | Effet |
|---|---|
| `(mini série)` / `mini-série` | Série, label "Mini-série" |
| `(intégrale)` / `intégrale` | Série, label "Intégrale" |
| `(série)` | Force le type série |
| `(film)` | Force le type film |
| `2 saisons` / `3 saisons` | Nombre de saisons affiché |
| `2010` / `1998` | Année de sortie |

## Import JSON

L'application accepte deux formats JSON :

- **Session unique** (`_metadata.json`) — généré automatiquement après chaque PDF  
  Format : `{ "generated": "...", "filename": "...", "items": [...] }`

- **Historique complet** — exporté depuis la page Historique via "Exporter tout"  
  Format : tableau de sessions `[{ "id": "...", "date": "...", "items": [...] }]`  
  → La session la plus récente est extraite automatiquement.

Les items chargés depuis JSON ont déjà leurs affiches : la recherche TMDB est **sautée**, l'app passe directement à la validation.

## Fusion de listes

Si une liste est déjà en mémoire quand vous chargez un nouveau fichier, une bannière apparaît :

- **➕ Ajouter** — fusionne les deux listes (doublons exacts dédoublonnés automatiquement)
- **🔄 Remplacer** — écrase la liste actuelle

## Détection des doublons

À chaque import, l'app compare les nouveaux éléments à ceux déjà en liste :

- **Doublon certain** (titre + année identiques) → exclu silencieusement, compteur affiché dans le toast
- **Doublon probable** (titre similaire ≥ 75%, années différentes) → modal de confirmation avec case à cocher pour choisir quoi exclure

## Installation

> L'application ne nécessite aucun serveur ni installation Node.js.  
> Elle fonctionne directement dans le navigateur via un simple fichier HTML.

### 1. Cloner le dépôt

```bash
git clone https://github.com/<votre-pseudo>/ArchivelistPDF.git
cd ArchivelistPDF
```

### 2. Configurer la clé TMDB

1. Créez un compte sur [themoviedb.org](https://www.themoviedb.org/)
2. Allez dans **Paramètres → API** et copiez votre **Bearer token (v4)**
3. Copiez le fichier exemple et renseignez votre token :

```bash
cp config.example.js config.js
```

Ouvrez `config.js` et remplacez `VOTRE_TOKEN_TMDB_ICI` par votre token.

> ⚠️ `config.js` est listé dans `.gitignore` — il ne sera jamais committé.  
> ⚠️ Si `config.js` est absent ou mal configuré, un message d'erreur s'affiche au chargement.

### 3. Ouvrir l'application

Ouvrez simplement `index.html` dans votre navigateur (double-clic ou `File > Open`).

## Structure du projet

```
ArchivelistPDF/
├── index.html            # Application complète (HTML + CSS + JS)
├── config.js             # 🔒 Votre clé TMDB (ignorée par git)
├── config.example.js     # Template de configuration à copier
├── .gitignore
└── README.md
```

## Dépendances

- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) — génération PDF côté client (chargé via CDN)
- [TMDB API v3](https://developer.themoviedb.org/) — affiches et métadonnées

## Licence

MIT
