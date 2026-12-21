<p align="center">
  <img src="docs/banner.svg" alt="Estimia : l'estimation immobilière qui montre ses sources" width="100%">
</p>

<p align="center">
  <a href="https://github.com/antoineMllt1/Estimia/actions/workflows/ci.yml"><img src="https://github.com/antoineMllt1/Estimia/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Node.js-%E2%89%A5%2020-339933?logo=nodedotjs&logoColor=white" alt="Node.js 20 ou plus">
  <img src="https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue" alt="Licence MIT"></a>
</p>

# Estimia

Un poste de travail d'estimation immobilière pour agents. Pour un bien donné, Estimia rassemble
**les ventes réelles autour de l'adresse (DVF), les annonces en ligne (SeLoger) et le profil du
quartier**, laisse l'analyste trier les références et ajuster le prix, puis produit **un rapport PDF
où chaque euro est justifié**.

Application web (React + Express), hébergée en ligne, avec comptes agents et historique des dossiers.
Elle existe aussi en application de bureau (Electron).

## En bref

- **Des sources, pas une boîte noire.** Chaque estimation repose sur des références visibles,
  géolocalisées sur une carte, triables et excluables une par une.
- **Deux prix.** Le prix de marché calculé par l'outil, et le prix confirmé par l'analyste après ses
  ajustements. Les deux figurent dans le rapport, avec l'écart.
- **Un dossier par bien.** Adresse, caractéristiques, références retenues, filtres, notes,
  ajustements : tout est sauvegardé et rechargeable.
- **Appartement, maison ou immeuble entier.** Pour un immeuble, une grille de prix par lot
  (étage, vue, état, occupé ou vacant) à partir d'un prix pivot.
- **Un rapport client en un clic.** PDF avec synthèse, références, graphiques et ajustements.
- **La rédaction assistée.** Les notes brutes de l'analyste sont réécrites en synthèse propre par
  Claude, sans rien inventer.

## Comment ça marche

<p align="center">
  <img src="docs/architecture.svg" alt="Schéma : quatre sources publiques alimentent une API Express, qui nourrit le poste de travail React et produit un rapport PDF ; les comptes et dossiers sont dans Postgres" width="100%">
</p>

1. **Créer un dossier.** Une adresse, un type de bien, une surface, les caractéristiques (étage,
   ascenseur, extérieur, DPE, état, vue…). L'adresse est géocodée.
2. **Collecter.** L'API va chercher les ventes DVF dans un rayon choisi (250 m à 5 km), les annonces
   en vente autour, le profil de la commune et les commodités du quartier (commerces, transports,
   écoles) via OpenStreetMap.
3. **Trier.** L'onglet Analyste fusionne ventes et annonces en une seule liste de références
   (prix au m², surface, date, étage, DPE). Une plage de prix au m² est proposée automatiquement par
   la méthode de l'écart interquartile ; l'analyste resserre, exclut, pondère une source par rapport
   à l'autre.
4. **Estimer.** Le prix au m² de référence (moyenne pondérée des références retenues) est corrigé par
   une série de coefficients explicites : étage et ascenseur, orientation, extérieur, parking et cave,
   DPE, état, vue, prime de quartier. L'analyste ajoute ses propres ajustements, en pourcentage ou en
   euros, chacun commenté.
5. **Livrer.** Synthèse rédigée, rapport PDF, prix confirmé. Le dossier passe au statut « confirmé ».

## Les décisions techniques

### 1. Les ventes réelles comme socle, les annonces comme indicateur

Une annonce est un prix demandé ; une vente DVF est un prix payé. Les deux sont utiles mais ne
disent pas la même chose. Estimia les garde distinctes (source visible sur chaque ligne), applique
par défaut une décote de négociation de 5 % aux annonces, et laisse l'analyste régler le poids de
chaque source dans la moyenne.

### 2. Une plage de prix proposée, jamais imposée

Pour un rayon donné, les références contiennent toujours des cas aberrants (vente de parking
enregistrée comme appartement, bien d'exception, saisie erronée). La plage par défaut est calculée
par l'écart interquartile (Q1 − 1,5 × IQR ; Q3 + 1,5 × IQR), affichée sur un histogramme, et
modifiable à la main. Ce qui sort de la plage reste visible, grisé.

### 3. Des coefficients lisibles plutôt qu'un modèle opaque

Le prix final est le produit de facteurs nommés (par exemple « 4ᵉ étage sans ascenseur : −6 % »).
Chaque facteur apparaît dans le rapport avec son effet en euros. Un agent peut le contester, le
retirer ou le remplacer par son propre ajustement. La formule est reproductible devant un client.

### 4. Un prix pivot pour les immeubles

Pour un immeuble entier, l'analyste fixe un prix pivot au m² (par défaut celui d'un T3, étage de
référence au coefficient 1), puis une grille applique à chaque lot des coefficients d'étage, de vue, d'état et de
surface pondérée (extérieurs comptés en partie). Un lot occupé est décoté selon l'écart entre loyer en place et loyer de marché, l'âge du locataire et la durée restante. Des alertes
signalent les lots dont la saisie est incohérente.

### 5. Le profil du quartier chiffré

Scores de la commune (services, sécurité, transports, éducation, dynamisme…) tirés de Villes à Vivre,
distances aux commodités via OpenStreetMap, tendance trimestrielle des prix calculée sur les ventes
DVF du secteur. Le tout rend une prime ou une décote de quartier, affichée en radar, et un graphe de
tendance dans le rapport.

### 6. Un rapport généré côté serveur

Le PDF est rendu par un vrai navigateur (Puppeteer) à partir d'un gabarit HTML : mise en page
fidèle, graphiques inclus, logo de l'agence remplaçable. Le navigateur du serveur ne reçoit que le
dossier allégé, sans les jeux de données bruts.

### 7. Postgres partout, sans installation en local

En production, un Postgres Railway attaché au service. En local, sans variable `DATABASE_URL`,
le backend démarre une base Postgres embarquée (PGlite, Postgres compilé en WebAssembly) : les
comptes et l'historique fonctionnent sans Docker ni installation. Les migrations s'appliquent au
démarrage.

### 8. Comptes agents simples

Inscription par e-mail et mot de passe (bcrypt), session par jeton signé (JWT), code d'invitation
optionnel pour limiter la bêta. Les dossiers sont privés à chaque compte.

## Le code

```
backend/
  main.js                       Serveur Express, sert aussi le frontend construit
  db.js                         Postgres (pg) ou PGlite embarqué, migrations
  routes/                       Une route par domaine : immobilier, seloger, villesavivre,
                                enrich, claude, pdf, auth, dossiers
  controllers/
    immobilier.controller.js    Ventes DVF et géocodage
    seloger.controller.js       Annonces en vente autour d'un point
    villesavivre.controller.js  Profil de la commune
    enrich.controller.js        Quartier : commodités, distances, scores
    auth.controller.js          Inscription, connexion, profil
    dossiers.controller.js      Historique des dossiers
  utils/                        Session navigateur, cookies, auth, polylignes

frontend/src/
  App.jsx                       Navigation, authentification, chargement des dossiers
  components/
    NewDossierForm.jsx          Création d'un dossier : adresse, bien, rayon, sources
    DossierView.jsx             Le dossier : onglets Données, Quartier, Analyste, Synthèse, Grille
    DataWorkbench.jsx           Tableaux DVF et annonces, carte
    MapView.jsx                 Carte Leaflet des références
    AnalystWorkbench.jsx        Filtres, exclusions, pondération, ajustements
    EdmView.jsx                 Étude de marché : plage IQR, histogramme, prix pivot
    NeighborhoodWorkbench.jsx   Profil du quartier, radar, tendance
    SyntheseView.jsx            Notes, réécriture par Claude, confirmation du prix
    GdpView.jsx                 Grille de prix par lot (immeubles)
    HomeView.jsx                Portefeuille de dossiers
  utils/
    model.js                    Coefficients et calcul de l'estimation
    edm.js                      Fusion des références, filtres, métriques, IQR
    gdp.js                      Calcul des lots : coefficients, surface pondérée, occupation
    trend.js                    Tendance trimestrielle des prix
    nlp.js                      Lecture des descriptions d'annonces (état, vue)
    report.js                   Appel au générateur de PDF
    api.js                      Client de l'API

electron/main.js                Enveloppe bureau : lance le backend et ouvre la fenêtre
scripts/windows/                Installation et lancement en un double-clic sous Windows
```

Environ 8 600 lignes côté frontend et 3 300 côté backend.

## Essayer

Il faut [Node.js](https://nodejs.org) 20 ou plus récent, et Chrome ou Edge installé (pour les
annonces et le PDF).

```bash
git clone https://github.com/antoineMllt1/Estimia.git
cd Estimia
npm run setup        # installe racine, backend et frontend
npm run dev          # API sur :5000, interface sur :5173
```

Sans configuration, l'application fonctionne avec une base locale embarquée. Pour la synthèse
rédigée, ajouter une clé `ANTHROPIC_API_KEY` dans un fichier `.env` à la racine (modèle dans
[`.env.example`](.env.example)).

| Commande | Effet |
| --- | --- |
| `npm run dev` | Backend et frontend en mode développement, rechargement à chaud |
| `npm run build` | Construit le frontend dans `frontend/dist` |
| `npm start` | Lance le backend seul (sert `frontend/dist` si `SERVE_STATIC=true`) |
| `npm run electron:dev` | Application de bureau en développement |
| `npm run dist:win` / `dist:mac` | Installeur Windows ou macOS |
| `npm --prefix frontend run lint` | ESLint sur le frontend |

Sous Windows sans terminal : `scripts/windows/setup.bat` puis `scripts/windows/start.bat`.

### Déploiement

- **Backend** : Railway, configuration dans [`railway.json`](railway.json) et
  [`nixpacks.toml`](nixpacks.toml) (Chromium installé pour Puppeteer). Variables :
  `DATABASE_URL` (plugin Postgres), `JWT_SECRET`, `ANTHROPIC_API_KEY`, `BETA_INVITE_CODE` (optionnel).
- **Frontend** : Vercel, [`vercel.json`](vercel.json) construit `frontend/` et redirige `/api/*`
  vers le backend Railway.

## Limites et usage responsable

- Les ventes DVF sont lues via meilleursagents.com et les annonces via seloger.com, qui n'exposent
  pas d'accès officiel. Ces sites peuvent changer ou restreindre l'accès à tout moment, et leurs
  conditions d'utilisation ne prévoient pas ce type d'usage automatisé. Projet personnel et
  d'apprentissage : à chacun de vérifier avant de s'en servir.
- Les prix des annonces sont des prix demandés, pas des prix de vente.
- L'estimation est une aide à la décision pour un professionnel, pas une expertise.
- Pensé pour le marché français (DVF, DPE, usages de l'estimation en agence).

## À propos

Projet personnel réalisé en 2026, né d'un besoin concret : produire une estimation défendable devant
un client, avec les références sous les yeux, en moins d'une heure.

<details>
<summary>English summary</summary>

A real-estate valuation workbench for agents. For a given property, Estimia gathers actual sales
around the address (French DVF records), current listings and a neighbourhood profile, lets the
analyst sort references and adjust the price, then produces a client-ready PDF report where every
euro is accounted for.

- References from sales and listings are kept distinct, with a per-source weight and a default
  negotiation discount on asking prices.
- The default price-per-m² range is the interquartile range, shown on a histogram and editable.
- The final price is a product of named, visible coefficients (floor, lift, outdoor space, energy
  rating, condition, view, neighbourhood premium) plus the analyst's own adjustments.
- Whole-building mode: a pivot price and per-unit grid (floor, view, condition, occupied or vacant).
- React 19 + Vite frontend, Express 5 backend, Postgres (embedded PGlite in development), PDF
  rendered by Puppeteer, optional Claude-assisted write-up. Deployed on Railway and Vercel, also
  packaged as an Electron desktop app.

</details>

## Licence

[MIT](LICENSE)
