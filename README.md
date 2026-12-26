### Responsable d'études · Logiciels libres en Rust & Python, pilotés par l'IA

Je travaille dans l'industrie, sur des études techniques et de la recherche de pannes. Je suis autodidacte en informatique. Sur ce compte, je publie des logiciels libres et locaux que je conçois et que je teste moi-même ; **le code est écrit par des modèles d'IA sous ma direction**.

Mon rôle sur chaque projet : définir le besoin, écrire la spécification, relire et orienter le code produit, tester sous Windows, puis corriger et publier.

#### Projets

| Projet | Ce qu'il fait | Statut |
|---|---|---|
| [**€scarcell**](https://github.com/ChatCarbo/escarcell) | Suivi local de l'épargne (anciennement Escarcelle) : livrets réglementés (intérêts par quinzaine, meilleur moment pour verser ou retirer), PEA et PEA-PME (dividendes, plan de versements avec les frais de votre courtier, rééquilibrage, analyse technique), simulation fiscale d'un retrait du PEA et d'un versement sur un PER, tableau de bord unifié, analyse des actions Euronext, évolution du patrimoine en euros constants ; import des relevés, sauvegarde chiffrée automatique, mode démo. Pour Windows, Linux et Raspberry Pi | Développement repris (décembre 2026), tests en cours ; v0.8 utilisable ; spécification publiée, recette avant chaque version avec journal des mesures, 370+ tests (dont les exemples officiels de service-public et 600 scénarios de livrets vérifiés par un calcul indépendant), intégration continue |
| [**PlotFlora**](https://github.com/ChatCarbo/plotflora) | Planification de jardin sur vue aérienne IGN ou plan dessiné : massifs, haies, plantes isolées, et un algorithme explicable qui classe les plantes adaptées sur 100 points et calcule les quantités | v1.2 (détection du contour du jardin, ambiances, mode d'emploi), spécification publiée, 35+ tests unitaires |
| [**CarboGO**](https://github.com/ChatCarbo/CarboGO) 🆕 | Vos trajets en Île-de-France, CO₂ économisé : application Android de transports pour tout le réseau Navigo (Transilien compris), itinéraires calculés sur le téléphone sans réseau ou composés à la main, avec des lignes, modes et gares à éviter ; temps réel et info trafic avec contournements, guidage avec alerte « Descends à la prochaine », Vélib et vélo, affluence estimée à partir des validations publiées par IDFM, carte hors ligne en option, CO₂ évité par rapport à la voiture (facteurs ADEME), horaires mis à jour chaque semaine ; aucune statistique, aucune collecte, aucun service Google | [**v1.0.3 publiée**](https://github.com/ChatCarbo/CarboGO/releases/latest) (décembre 2026), APK signés avec empreintes SHA-256, carte hors ligne de l'Île-de-France allégée de 276 à 105 Mo, la plus légère en mémoire et en taille des cinq applis de transport comparées sur un même téléphone (10 essais par app), publication sur Google Play en cours, prête pour F-Droid (demande prévue en juin 2027) ; V2 en [**préversion publique**](https://github.com/ChatCarbo/CarboGO/releases/tag/v2.0.0-beta.1) : toute la France métropolitaine et cinq départements d'outre-mer, plus de 350 réseaux, chacun marqué « vérifié » ou « au mieux », trajets comparés automatiquement aux calculateurs officiels (IDFM, SNCF, Grenoble) ; testée en conditions réelles par 3 testeurs ; spécification publiée, calculateur RAPTOR vérifié contre un calcul exhaustif, audit de 43 points avec corrections, application Kotlin/Compose, quota temps réel accordé par Île-de-France Mobilités, 140+ tests (Rust et Kotlin), intégration continue |
| [**Veloquin**](https://github.com/ChatCarbo/Veloquin) | Navigateur web minimaliste à onglet unique sur le moteur Servo, avec la WebView du système en secours : aucune trace conservée après fermeture, blocage des publicités, des traqueurs et des cookies tiers (EasyList et EasyPrivacy, moteur de Brave), téléchargements avec reprise automatique, une barre unique pour les adresses, la recherche et les favoris | En pause depuis décembre 2026 (v0.6), builds de test Windows ; audit de sécurité interne et corrections, 90+ tests, intégration continue |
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

- **[€scarcell](https://github.com/ChatCarbo/escarcell)** (formerly Escarcelle; development resumed in December 2026, testing in progress; v0.8 usable): local savings tracker for French regulated savings accounts, PEA and PEA-PME: fortnight-based interest, dividends, contribution plan using your broker's fees, rebalancing, tax simulation for a PEA withdrawal and a PER contribution, unified dashboard, Euronext stock analysis, net worth history in constant euros, statement import, automatic encrypted backup, demo mode. Windows, Linux and Raspberry Pi. Specification published, acceptance testing before each release with a log of measured results, 370+ tests (including official service-public examples and 600 generated scenarios checked against an independent calculation), continuous integration.
- **[PlotFlora](https://github.com/ChatCarbo/plotflora)** (v1.2): garden planner on IGN aerial imagery or a drawn plan, with an explainable 100-point plant suitability score; specification published.
- **[CarboGO](https://github.com/ChatCarbo/CarboGO)** (new, main project: [**v1.0.3 released**](https://github.com/ChatCarbo/CarboGO/releases/latest) in December 2026, signed APKs with SHA-256 checksums, Île-de-France offline map reduced from 276 to 105 MB, lightest in memory and size of the five transit apps compared on the same phone (10 runs each), Google Play release in progress, ready for F-Droid (submission planned for June 2027), tested in real conditions by 3 testers; V2 in [**public beta**](https://github.com/ChatCarbo/CarboGO/releases/tag/v2.0.0-beta.1), covering all of metropolitan France and five overseas departments, 350+ networks, each marked as verified or best effort, journeys automatically compared with official journey planners): your Île-de-France journeys, CO₂ saved. Android public transport app for the whole Navigo network (including Transilien): routes computed on the phone without network or built by hand, with lines, modes and stations to avoid; real-time departures and traffic info with detours, step-by-step guidance with a "get off at the next stop" alert, Vélib and cycling, crowding estimated from ridership data published by IDFM, optional offline map, CO₂ avoided compared with driving (ADEME emission factors), timetables updated every week; no statistics, no data collection, no Google services. RAPTOR router checked against an exhaustive calculation, 43-point audit with fixes, Kotlin/Compose app, real-time quota granted by Île-de-France Mobilités, specification published, 140+ tests (Rust and Kotlin), continuous integration.
- **[Veloquin](https://github.com/ChatCarbo/Veloquin)** (on hold since December 2026, v0.6): minimalist single-tab web browser on the Servo engine, with the system WebView as a fallback; no trace kept after closing, built-in blocking of ads, trackers and third-party cookies (EasyList and EasyPrivacy through Brave's engine), downloads with automatic resume, one bar for addresses, search and bookmarks. Windows test builds, internal security audit with fixes, 90+ tests, continuous integration.
- **[Kip](https://github.com/ChatCarbo/Kip)** (archived): local password manager (Argon2id + XChaCha20-Poly1305), a learning project, no longer maintained, 150+ unit tests.


</details>
