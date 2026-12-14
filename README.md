# LinkPocket Chrome Extension

Extension MV3 qui enregistre la page courante dans LinkPocket et donne accès à la
bibliothèque de liens.

## Fichiers

| Fichier | Rôle |
|---------|------|
| `manifest.json` | Manifest V3 : permissions, menu contextuel, raccourcis suggérés |
| `background.js` | Service worker : menus contextuels, sauvegarde rapide, notifications |
| `popup.html` / `popup.css` / `popup.js` | Interface du popup (400×600) et du panneau latéral (`popup.html?mode=panel`, pleine hauteur) |
| `content.js` | Retour visuel injecté dans la page après une sauvegarde rapide |
| `locales.js` | Traductions du popup **et** du service worker (en / fr / de) |
| `_locales/` | Chaînes lues par Chrome (nom, description, menus) |

Aucune étape de build : le dossier est chargé tel quel.

## Session et connexion

Le jeton Sanctum est stocké dans `chrome.storage.local` (`apiKey`), avec un cache
de la dernière session connue (`cachedUser`, `cachedFolders`, `cachedTags`).

Règles :

- Le popup s'affiche immédiatement à partir du cache, puis se resynchronise.
- **Seul un `401` efface le jeton.** Réseau injoignable, timeout, `403` (plan sans
  accès API), `429` (throttle) et `5xx` affichent le bandeau de connexion et
  conservent la session.
- Chaque requête a un timeout de 12 s et jusqu'à 2 nouvelles tentatives avec
  backoff exponentiel sur les erreurs transitoires (réseau, `429`, `5xx`).

Le login envoie un `device_id` stable (`crypto.randomUUID`, stocké dans
`chrome.storage.local`, il survit au logout). L'API nomme le jeton
`chrome-extension:<device_id>` et ne remplace que le jeton du même appareil :
une connexion depuis un autre navigateur ne déconnecte plus les autres
installations. Les jetons Sanctum n'expirent pas côté serveur.

## Langue

`detectLanguage()` (dans `locales.js`) lit `chrome.i18n.getUILanguage()`, avec
`navigator.language` en secours, et retombe sur `en` pour toute langue non
traduite. C'est la valeur par défaut : `settings.language` vaut `null` tant que
l'utilisateur n'a pas choisi explicitement dans les réglages. Le service worker
importe le même fichier (`importScripts('locales.js')`), donc les entrées du menu
contextuel et les notifications suivent la langue choisie — et non plus
uniquement celle de l'interface du navigateur. `_locales/` ne sert plus qu'au
`manifest.json` (nom, description, libellé de la commande).

## Affichage : popup ou panneau latéral

Réglage **Ouvrir LinkPocket dans** (`settings.openMode`, `"popup"` par défaut ou
`"panel"`) : ce qu'ouvre l'icône de la barre d'outils — et le raccourci
`_execute_action`. Le panneau est la même page que le popup, déclarée dans
`side_panel.default_path` avec `?mode=panel` : `IS_SIDE_PANEL` pose la classe
`side-panel` sur `<html>`, qui passe le `body` de 400×600 à 100 % × 100vh.

- **Service worker** — `applyOpenMode()` (à l'installation, au démarrage et à
  chaque écriture de `settings`) vide le popup (`action.setPopup({ popup: '' })`)
  et active `sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`, ou
  l'inverse. Sans API `sidePanel` complète (Chrome < 116), tout reste en popup.
- **Bascule** — choisir le panneau depuis le popup ouvre aussitôt le panneau
  (`sidePanel.open()` doit partir dans le clic, avant tout `await`) puis ferme le
  popup. En mode popup, un bouton de l'en-tête ouvre le panneau ponctuellement.
- **Menu contextuel « Sauvegarder »** — `sidePanel.open()` exige le geste
  utilisateur, qui ne survit pas à un `await` : après un réveil du service
  worker, lire le réglage serait trop tard. L'identifiant de l'entrée porte donc
  le mode (`saveToLinkPocket` / `saveToLinkPocket:panel`), et les menus sont
  reconstruits à chaque changement de réglage. Le panneau, déjà ouvert ou non,
  réclame le lien en attente dès qu'il est écrit (`storage.onChanged`).
- **Le panneau reste ouvert** — ouvrir un lien ou enregistrer ne le ferme pas
  (retour à la Bibliothèque après une sauvegarde). Il suit l'onglet actif
  (`tabs.onActivated` / `onUpdated`) et remet à jour les boutons « Ajouter le site
  actuel ». Le formulaire, lui, ne bouge pas : il ne contient que ce que
  l'utilisateur a choisi.
- **Accès aux pages** — `activeTab` ne vaut que pour l'onglet du clic. Le panneau
  demande donc une fois les hôtes optionnels `https://*/*` et `http://*/*`
  (`optional_host_permissions`, aucun avertissement à l'installation) : tant
  qu'ils manquent et que l'onglet est illisible, la carte « Ajouter le site
  actuel » devient « Autoriser l'accès à cette page ».

## Onglets

Deux onglets dans la barre du bas : **Bibliothèque**, l'écran de démarrage, et
**Ajouter**. Le popup ouvre sur Bibliothèque, sauf quand un lien est en
attente (voir Menu contextuel).

## Haut de la bibliothèque (ex-écran d'accueil)

La Bibliothèque est une seule colonne qui défile (`#libraryScroll`) :

1. le bouton **Ajouter le site actuel**, qui remplit le formulaire avec l'onglet
   courant et bascule sur Ajouter. Il est désactivé sur les pages non
   enregistrables (tout ce qui n'est pas `http(s)`) ;
2. les **badges de bibliothèque** (voir Bibliothèques multiples) ;
3. **Favoris** puis **Récents** (derniers liens enregistrés), alimentés par
   `/api/links` et limités à la bibliothèque choisie dans les badges
   (« Toutes les bibliothèques » les prend toutes). Chacune se dimensionne dans
   les réglages par un dropdown de 0 à 10 ; **0 masque la section** et n'émet
   aucune requête. Les deux listes sont mises en cache (`cachedHomeRecent`,
   `cachedHomeFavorites`) pour s'afficher avant la réponse du réseau. Elles
   s'effacent après un « Voir tout », qui passe la liste du dessous sur
   Favoris ou Récents : la barre d'outils gagne alors une ligne **← Retour**
   (suivie du nom de la liste) qui ramène à la bibliothèque entière. Ce filtre
   est un détour, pas un réglage : il n'est pas mémorisé, chaque ouverture
   repart de la bibliothèque complète ;
   chaque section a son mode d'affichage, choisi par les 4 icônes de son
   en-tête et mémorisé (`homeViews`) : Normal, Compact, Liste (texte seul, sans
   favicon) ou Icônes (grille de favicons, titre sur deux lignes, complet au
   survol) ;
4. la barre d'outils, collée en haut de la colonne au défilement
   (`position: sticky`), puis les liens.

Les favoris affichés portent un numéro de 1 à 9 : **les touches 1 à 9 les
ouvrent**, comme sur la page d'accueil de la web app (`favoriteShortcutTargets()`).
La recherche a le focus à l'ouverture : tant qu'elle est vide, un chiffre est un
raccourci ; dès qu'on y a tapé quelque chose, c'est du texte. Ailleurs qu'un
champ de saisie, les chiffres restent des raccourcis.

L'ancien réglage « Afficher toutes les bibliothèques » (`homeAllLibraries`) est
supprimé au chargement des réglages : le filtre de bibliothèque le remplace.

## Bibliothèques multiples

Le filtre de bibliothèque est une rangée de **badges sous « Ajouter le site
actuel »** (`#libraryChips`, `renderLibraryChips()`), affichée **dès qu'il y a
plus d'une bibliothèque** à montrer. Choisir une de ses propres bibliothèques
passe par `selectPortfolio()`, comme le sélecteur du formulaire de l'onglet
Ajouter : les deux ne peuvent pas diverger. La bibliothèque courante est
persistée dans `chrome.storage.local` (`selectedPortfolioId`) et rouverte au
lancement suivant. Avec une seule bibliothèque à soi, aucun `portfolio_id` n'est
envoyé — ce qui laisse remonter les liens enregistrés avant l'existence des
bibliothèques.

Le premier badge est **Toutes les bibliothèques** (`ALL_LIBRARIES`, persisté dans
`libraryAllPortfolios`) : les favoris, les récents et la Bibliothèque n'envoient
plus de `portfolio_id` (`scoped()`), et la Bibliothèque groupe les liens par
bibliothèque, chacune avec son arbre de dossiers (un `GET /categories` par
bibliothèque, `fetchAllLibraryFolders()` — l'API ne renvoie les dossiers que
d'une bibliothèque à la fois). `selectedPortfolioId` reste la bibliothèque de
destination du formulaire : y choisir une autre bibliothèque (`keepAll`) ne quitte
pas « Toutes les bibliothèques ».

### Bibliothèques partagées

Le réglage **Afficher les bibliothèques partagées avec moi**
(`showSharedLibraries`, activé par défaut) ajoute les bibliothèques qu'une équipe
partage avec l'utilisateur : `GET /portfolios?include_shared=1` les renvoie
marquées `shared`, avec le `role` et `owner_name` (infobulle « Partagée par… » du
badge, icône `folder_shared`). Elles servent de **filtre seulement**, jamais de
destination d'enregistrement (`sharedPortfolios`, à part de `portfolios`) :
- un badge partagé pose `sharedViewId` (persisté dans `librarySharedView`) ;
  `scoped()` envoie alors son `portfolio_id`, et ses dossiers viennent de
  `fetchLibraryFolders()` ;
- « Toutes les bibliothèques » et la recherche envoient `include_shared=1` ;
- une bibliothèque en lecture seule n'a pas de bouton favori (`canFavorite()` :
  l'API répond 403).

Une bibliothèque partagée qui disparaît (partage retiré, réglage désactivé) cesse
d'être le filtre au `fetchPortfolios()` suivant.

## Avatar

Le popup affiche le même avatar que le site : `GET /api/user` renvoie
`avatar_url`, qui vaut une URL gravatar absolue, un chemin relatif
(`/storage/…`) pour une image téléversée, ou `null` quand le compte est réglé
sur les initiales. Le chemin relatif est résolu contre l'hôte de l'API, et une
image injoignable retombe sur l'initiale plutôt que de laisser un rond vide.

## Barre d'outils de la bibliothèque

Une ligne, de gauche à droite (1.2.1 — l'ancien menu « Filtrer, trier et
afficher » ne tenait plus) :

- **Trier** : un bouton qui affiche l'ordre en cours et ouvre un menu — Plus
  récents, A-Z, Z-A, Plus consultés. Côté client, à l'intérieur de chaque
  dossier, sans requête. À l'ouverture (`toggleViewMenu()`), la colonne défile
  pour amener la barre en haut ; une bibliothèque trop courte pour ça ouvre le
  menu vers le haut s'il y a plus de place au-dessus. `Échap` ou un clic ailleurs
  le ferme ;
- **Dossiers / Tous les liens** : l'arbre des dossiers (par défaut) ou une seule
  liste à plat, chaque lien une seule fois. Masqué sur Récents, toujours à plat ;
- **Affichage** : les 4 icônes des favoris et des récents — Normal (cartes),
  Compact (une ligne, petite favicon, domaine après le titre), Liste (texte seul)
  et Icônes (grille de favicons ; avec les dossiers, chaque dossier est sa propre
  grille).

Tri, regroupement et affichage sont mémorisés (`librarySort`, `libraryGrouping`,
`libraryView`). Avant 1.2.1, l'affichage Liste supprimait aussi les dossiers :
un `libraryView` à `list` sans `libraryGrouping` stocké démarre donc à plat.
`libraryFilter` n'est plus lu (il est seulement effacé à la déconnexion).

## Favoris depuis l'extension

- **Sur chaque lien** : un marque-page apparaît au survol, à gauche de l'icône
  d'ouverture (plein = favori). Le clic passe par `POST /links/{id}/favorite`, que
  l'API a toujours eu. Mise à jour optimiste : toutes les copies du lien (liste,
  favoris, récents, palette) changent aussitôt et reviennent en arrière si l'API
  refuse ; un nouveau favori relance ensuite la section Favoris pour prendre sa
  place dans l'ordre du serveur. Retiré pendant un « Voir tout » des favoris, le
  lien quitte la liste.
- **À l'enregistrement** : l'interrupteur « Ajouter aux favoris » du formulaire.
  Le lien est créé, puis basculé par le même appel — deux requêtes, mais aucune
  dépendance à une version récente de l'API. Si la seconde échoue, le lien reste
  enregistré et un message le dit.

Le toggle de l'API exige le droit de modifier le lien (`update`) : sur une
bibliothèque partagée en lecture seule, il répond 403 et l'état revient en
arrière (la web app, elle, n'exige que la lecture).

## Réglages

Pas de bouton Enregistrer : chaque changement d'un contrôle de l'écran Réglages
est stocké aussitôt (`commitSettings()`, sur l'événement `change`) et confirmé
par un toast. Choisir le panneau latéral depuis le popup l'ouvre dans la foulée :
`commitSettings()` reste synchrone jusqu'à `sidePanel.open()`, qui exige le geste
de l'utilisateur. La destination de sauvegarde rapide est un brouillon
(`quickSaveDraft`) : choisir une bibliothèque remet le dossier à zéro, et les deux
sont enregistrés ensemble.

## Onglet Ajouter

L'onglet s'ouvre **vide** : on peut y ajouter n'importe quelle adresse, pas
seulement la page affichée. Il n'est pré-rempli que par :

- le bouton **Ajouter le site actuel**, présent deux fois — en haut de la
  Bibliothèque (bascule sur Ajouter) et en haut du formulaire (le remplit) ;
  `renderCurrentSiteCard()` tient les deux copies à jour, désactivées sur une
  page non enregistrable (tout ce qui n'est pas `http(s)`) ;
- le menu contextuel « Sauvegarder dans LinkPocket » (lien en attente).

Une adresse tapée ou collée à la main est complétée quand on quitte le champ
(`completeTypedUrl()`) : `https://` ajouté s'il manque, le nom d'hôte comme titre
provisoire, puis titre et description réels via `/links/fetch-meta`. Favicon,
capture et indexation suivent côté serveur à l'enregistrement, comme pour tout
lien. L'ancien réglage « Remplir automatiquement avec les infos de la page »
(`autoGetSelection`) n'existe plus.

## Menu contextuel

Deux entrées, sur la page comme sur un lien, désactivées tant qu'aucun jeton
n'est stocké :

- **Sauvegarder dans LinkPocket** — dépose la cible dans `chrome.storage.local`
  (`pendingUrl`, `pendingTitle`, `pendingAt`) puis ouvre le popup. Celui-ci
  réclame ce lien au démarrage (`consumePendingLink()`) et **ouvre directement
  sur l'onglet Ajouter pré-rempli**, au lieu de l'accueil. Le lien en attente
  périme après `PENDING_LINK_TTL` (60 s) : `openPopup()` peut être refusé par le
  navigateur, et une cible oubliée ne doit pas détourner une ouverture manuelle
  ultérieure.
- **Sauvegarde rapide dans LinkPocket** — enregistre sans ouvrir le popup.

Un clic droit **sur un lien** n'a pas de titre propre (Chrome n'expose pas le
texte de l'ancre) : le titre est laissé vide et complété par les métadonnées de
la page cible (`/links/fetch-meta`), côté popup pour la sauvegarde normale,
côté service worker pour la sauvegarde rapide — le nom d'hôte en dernier
recours. Le titre de l'onglet ne décrit que la page, pas le lien.

Le réglage **Afficher LinkPocket dans le menu clic droit** retire les deux
entrées plutôt que de les griser : une entrée inerte occupe la même place. Toute
écriture de `settings` (`chrome.storage.sync`) déclenche une reconstruction
complète des menus — c'est aussi ce qui les retraduit après un changement de
langue.

## Sauvegarde rapide — destination

La sauvegarde rapide n'ouvre jamais le popup : sa destination se choisit une fois
dans les réglages (`quickSavePortfolioId`, `quickSaveFolderId`). Sans réglage,
l'API décide comme avant — aucun `portfolio_id` ni `categories` n'est envoyé.

Le sélecteur de dossier des réglages ne peut pas s'appuyer sur `this.folders`,
qui n'est peuplé que pour la bibliothèque active : `loadQuickSaveFolders()`
récupère à part les dossiers de la bibliothèque visée. Un dossier choisi épingle
sa propre bibliothèque (`portfolio_id`), donc les deux réglages ne peuvent pas se
contredire ; un dossier supprimé depuis retombe sur « Aucun dossier ».

## Raccourcis clavier

Ils appartiennent au navigateur : l'extension n'en réattribue aucun. Les réglages
affichent ce qui est réellement lié — `chrome.commands.getAll()`, chaque liaison
dans un `<kbd>`, « non défini » quand le navigateur a refusé la suggestion — et
un bouton ouvre la page de configuration du navigateur. Cette URL dépend du
navigateur (`browserShortcutsUrl()`) : `chrome://`, `edge://`, `opera://` ou
`vivaldi://extensions/shortcuts`.

## Ouverture des liens

La préférence **Ouvrir les liens dans un nouvel onglet** (activée par défaut)
vaut pour les listes comme pour la palette. Désactivée, le lien remplace
l'onglet courant. Dans les deux cas l'ouverture passe par l'API `tabs` et non
par la navigation de l'ancre : avec `target="_self"` la page se chargerait
*dans le popup*. Les clics modifiés (milieu, ctrl/cmd, maj) sont laissés au
navigateur.

## Bibliothèque — accordéon par dossier

Les liens sont groupés par dossier et imbriqués selon `parent_id`, chaque groupe
étant repliable. Détails qui comptent :

- un dossier vide, et dont aucun descendant ne contient de lien, n'est pas affiché ;
- le compteur d'un dossier inclut tout son sous-arbre, pour rester utile une fois replié ;
- un lien peut appartenir à plusieurs dossiers : il est listé sous chacun ;
- un lien sans dossier connu ici tombe dans **Sans dossier**, ce qui garantit
  qu'aucun lien n'est invisible ;
- les dossiers **repliés** sont mémorisés (`collapsedFolders`) — on ne stocke que
  les fermés, donc un dossier créé plus tard apparaît ouvert ;
- la vue charge une page de 100 liens (`per_page`), suffisant pour grouper.

## Recherche — palette de commande

La barre du haut prend le focus à l'ouverture du popup. Dès qu'on tape, une palette
s'ouvre en surcouche avec les 8 meilleurs résultats (`/api/links?search=`), le terme
recherché surligné :

- `↑` / `↓` déplacent la sélection (elle boucle) ;
- `↵` ouvre le lien sélectionné dans un nouvel onglet et ferme le popup ; dans le
  panneau latéral, qui peut rester ouvert, la palette se referme (un clic aussi) ;
- `Échap` ferme la palette, une seconde fois vide le champ ;
- survoler une ligne déplace aussi la sélection clavier, pour que `↵` ouvre
  toujours ce qui est sous le curseur.

Les réponses hors délai sont ignorées via un compteur de requête, donc une réponse
lente ne peut pas écraser les résultats d'une frappe plus récente. Fermer la palette
avance ce compteur et annule la recherche en attente : rien ne la rouvre ensuite.
La Bibliothèque n'est plus pilotée par ce champ : elle garde son propre menu de
filtres.

## Piège CSS

Une classe `hidden` ajoutée en JS n'a d'effet que si une règle la couvre. Le fichier
n'avait que des règles par composant (`.panel.hidden`, `.toast.hidden`…), si bien
qu'un élément sans la sienne restait visible. Une règle générique `.hidden` clôt
désormais `popup.css` — les règles par composant, plus spécifiques, continuent de
primer. **Elle doit rester en dernier.**

## Icônes de dossier

`category.icon` renvoyé par l'API dépend du thème d'icônes choisi dans l'app :
ligature Material Symbols, emoji, classe `ph-` / `ri-` / `ti-` / `bi-`, ou
`__image__` pour une icône téléversée. Le popup n'embarque que Material Symbols ;
`resolveFolderIcon()` (`popup.js`) traduit les autres formats via
`FOLDER_ICON_ALIASES` puis une correspondance par mot-clé, avec `folder` en
dernier recours. Ajouter un thème dans `resources/js/folderThemes.js` implique
d'étendre cette table.

## Statistiques de clics

Ouvrir un lien depuis le popup (favoris, récents, Bibliothèque, palette de recherche, y
compris clic du milieu ou Ctrl/Cmd+clic) incrémente son `click_count` comme dans
l'app web : `trackClick()` (`popup.js`) envoie un message `TRACK_CLICK` au script
d'arrière-plan, qui poste `POST /api/links/{id}/click`. Le relais est nécessaire
car le popup se ferme aussitôt le lien ouvert, ce qui annulerait une requête
partie de lui.
