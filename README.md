### Responsable d'études · Logiciels libres en Rust & Python, pilotés par l'IA

Je travaille dans l'industrie, sur des études techniques et de la recherche de pannes. Je suis autodidacte en informatique. Sur ce compte, je publie des logiciels libres et locaux que je conçois et que je teste moi-même ; **le code est écrit par des modèles d'IA sous ma direction**.

Mon rôle sur chaque projet : définir le besoin, écrire la spécification, relire et orienter le code produit, tester sous Windows, puis corriger et publier.

#### Projets

| Projet | Ce qu'il fait | Statut |
|---|---|---|
| [**€scarcell**](https://github.com/ChatCarbo/escarcell) | Suivi local de l'épargne (anciennement Escarcelle) : livrets réglementés (intérêts par quinzaine, meilleur moment pour verser ou retirer), PEA et PEA-PME (dividendes, plan de versements avec les frais de votre courtier, rééquilibrage, analyse technique), simulation fiscale d'un retrait du PEA et d'un versement sur un PER, tableau de bord unifié, analyse des actions Euronext, évolution du patrimoine en euros constants ; import des relevés, sauvegarde chiffrée automatique, mode démo. Pour Windows, Linux et Raspberry Pi ; Android en préparation | v0.8, 0.8.5 en cours (premiers essais sur Android) ; spécification publiée, recette avant chaque version avec journal des mesures, 370+ tests (dont les exemples officiels de service-public et 600 scénarios de livrets vérifiés par un calcul indépendant), intégration continue |
| [**PlotFlora**](https://github.com/ChatCarbo/plotflora) | Planification de jardin sur vue aérienne IGN ou plan dessiné : massifs, haies, plantes isolées, et un algorithme explicable qui classe les plantes adaptées sur 100 points et calcule les quantités | v1.2 (détection du contour du jardin, ambiances, mode d'emploi), spécification publiée, 35+ tests unitaires |
| [**CristoGo**](https://github.com/ChatCarbo/cristogo) 🆕 | Application Android de transports en commun pour tout le réseau Navigo (Île-de-France, Transilien compris) : itinéraires calculés hors ligne ou composés à la main, avec des lignes, modes et gares à éviter ; aucune statistique, aucune collecte, aucun service Google | Démarrage : construction des paquets de données à partir du GTFS d'Île-de-France Mobilités, intégration continue |
| [**Veloquin**](https://github.com/ChatCarbo/Veloquin) | Navigateur web minimaliste à onglet unique sur le moteur Servo, avec la WebView du système en secours : aucune trace conservée après fermeture, blocage des publicités, des traqueurs et des cookies tiers (EasyList et EasyPrivacy, moteur de Brave), téléchargements avec reprise automatique, une barre unique pour les adresses, la recherche et les favoris | v0.6 en développement, builds de test Windows ; audit de sécurité interne et corrections, 90+ tests, intégration continue |
| [**Kip**](https://github.com/ChatCarbo/Kip) | Gestionnaire de mots de passe local : Argon2id + XChaCha20-Poly1305, verrouillage automatique, import CSV / Bitwarden / KeePassXC | Archivé : projet d'apprentissage, non maintenu, 150+ tests unitaires |

#### Ma méthode

1. **Cadrage** : partir d'un besoin réel et le traduire en spécification.
2. **Développement assisté** : faire produire le code par l'IA, le relire, imposer les choix d'architecture et de sécurité.
3. **Recette** : tester moi-même sous Windows, y compris les cas limites.
4. **Livraison** : corriger, documenter (README, CHANGES) et publier une version.


**Outils :** Rust (egui, iced, Slint, Tauri, Servo), Svelte, SQLite, Python, Git, PowerShell, Notepad++, Windows.

---

<details>
<summary><b>English</b></summary>

### Study Manager · AI-driven free software in Rust & Python

I work in industry on technical studies and troubleshooting, and I am self-taught in computer science. On this account I publish free, local-first software that I design and test myself; **the code is written by AI models under my direction**.

My role on each project: define the need, write the specification, review and steer the generated code, test on Windows, then fix and release.

- **[€scarcell](https://github.com/ChatCarbo/escarcell)** (formerly Escarcelle; v0.8, 0.8.5 in progress with first Android test builds): local savings tracker for French regulated savings accounts, PEA and PEA-PME: fortnight-based interest, dividends, contribution plan using your broker's fees, rebalancing, tax simulation for a PEA withdrawal and a PER contribution, unified dashboard, Euronext stock analysis, net worth history in constant euros, statement import, automatic encrypted backup, demo mode. Windows, Linux and Raspberry Pi; Android in preparation. Specification published, acceptance testing before each release with a log of measured results, 370+ tests (including official service-public examples and 600 generated scenarios checked against an independent calculation), continuous integration.
- **[PlotFlora](https://github.com/ChatCarbo/plotflora)** (v1.2): garden planner on IGN aerial imagery or a drawn plan, with an explainable 100-point plant suitability score; specification published.
- **[CristoGo](https://github.com/ChatCarbo/cristogo)** (new, just started): Android public transport app for the whole Navigo network (Île-de-France, including Transilien): routes computed offline or built by hand, with lines, modes and stations to avoid; no statistics, no data collection, no Google services. Currently building the data packages from Île-de-France Mobilités' GTFS; continuous integration.
- **[Veloquin](https://github.com/ChatCarbo/Veloquin)** (v0.6 in development): minimalist single-tab web browser on the Servo engine, with the system WebView as a fallback; no trace kept after closing, built-in blocking of ads, trackers and third-party cookies (EasyList and EasyPrivacy through Brave's engine), downloads with automatic resume, one bar for addresses, search and bookmarks. Windows test builds, internal security audit with fixes, 90+ tests, continuous integration.
- **[Kip](https://github.com/ChatCarbo/Kip)** (archived): local password manager (Argon2id + XChaCha20-Poly1305), a learning project, no longer maintained, 150+ unit tests.


</details>
