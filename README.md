### Responsable d'études · Logiciels libres en Rust & Python, pilotés par l'IA

Je travaille dans l'industrie, sur des études techniques et de la recherche de pannes. Je suis autodidacte en informatique. Sur ce compte, je publie des logiciels libres et locaux que je conçois et que je teste moi-même ; **le code est écrit par des modèles d'IA sous ma direction**.

Mon rôle sur chaque projet : définir le besoin, écrire la spécification, relire et orienter le code produit, tester sous Windows, puis corriger et publier.

#### Projets

| Projet | Ce qu'il fait | Statut |
|---|---|---|
| [**€scarcell**](https://github.com/ChatCarbo/escarcell) 🆕 | Suivi local de l'épargne (anciennement Escarcelle) : livrets réglementés (intérêts par quinzaine, meilleur moment pour verser ou retirer), PEA et PEA-PME (dividendes, rééquilibrage, simulation d'un retrait, analyse technique), tableau de bord unifié avec variation du jour, analyse des actions Euronext, évolution du patrimoine en euros constants comparée aux grands indices ; import des relevés, sauvegarde chiffrée automatique, mode démo. Pour Windows, Linux et Raspberry Pi | v0.7.5, 0.8 en cours ; spécification publiée, recette avant chaque version avec journal des mesures (intérêts d'un livret : écart 0,00 € avec le relevé de la banque), 360+ tests dont 600 scénarios de livrets vérifiés par un calcul indépendant et des tests de compatibilité avec chaque version publiée, intégration continue |
| [**PlotFlora**](https://github.com/ChatCarbo/plotflora) | Planification de jardin sur vue aérienne IGN ou plan dessiné : massifs, haies, plantes isolées, et un algorithme explicable qui classe les plantes adaptées sur 100 points et calcule les quantités | v1.2 (détection du contour du jardin, ambiances, mode d'emploi), spécification publiée, 35+ tests unitaires |
| **Veloquin** | Navigateur web minimaliste sur le moteur Servo : un seul onglet, aucune trace conservée après fermeture, blocage des publicités et des traqueurs (EasyList et EasyPrivacy, moteur de Brave), une barre unique pour les adresses, la recherche (DuckDuckGo) et les favoris | Prétest, dépôt privé pour l'instant : étude de faisabilité de Servo, interface et blocage des publicités fonctionnels, 50+ tests, intégration continue |
| [**Kip**](https://github.com/ChatCarbo/Kip) | Gestionnaire de mots de passe local : Argon2id + XChaCha20-Poly1305, verrouillage automatique, import CSV / Bitwarden / KeePassXC | Archivé : projet d'apprentissage, non maintenu, 150+ tests unitaires |

#### Ma méthode

1. **Cadrage** : partir d'un besoin réel et le traduire en spécification.
2. **Développement assisté** : faire produire le code par l'IA, le relire, imposer les choix d'architecture et de sécurité.
3. **Recette** : tester moi-même sous Windows, y compris les cas limites.
4. **Livraison** : corriger, documenter (README, CHANGES) et publier une version.

**Prochaines étapes :** étendre l'intégration continue (fmt, clippy, tests), déjà en place sur €scarcell, à tous les dépôts, et vérifier les calculs d'€scarcell sur de vrais relevés.

**Outils :** Rust (egui, iced, Slint, Tauri, Servo), Svelte, SQLite, Python, Git, PowerShell, Notepad++, Windows.

---

<details>
<summary><b>English</b></summary>

### Study Manager · AI-driven free software in Rust & Python

I work in industry on technical studies and troubleshooting, and I am self-taught in computer science. On this account I publish free, local-first software that I design and test myself; **the code is written by AI models under my direction**.

My role on each project: define the need, write the specification, review and steer the generated code, test on Windows, then fix and release.

- **[€scarcell](https://github.com/ChatCarbo/escarcell)** (formerly Escarcelle; new, v0.7.5, 0.8 in progress): local savings tracker for French regulated savings accounts, PEA and PEA-PME: fortnight-based interest, dividends, rebalancing, withdrawal tax simulation, unified dashboard with daily change, Euronext stock analysis, net worth history in constant euros compared with major indices, statement import, automatic encrypted backup, demo mode. Windows, Linux and Raspberry Pi. Specification published, acceptance testing before each release with a log of measured results (savings account interest: €0.00 difference from the bank statement), 360+ tests including 600 generated scenarios checked against an independent calculation and compatibility tests against every released version, continuous integration.
- **[PlotFlora](https://github.com/ChatCarbo/plotflora)** (v1.2): garden planner on IGN aerial imagery or a drawn plan, with an explainable 100-point plant suitability score; specification published.
- **Veloquin** (pre-test, private repository for now): minimalist single-tab web browser on the Servo engine, with no trace kept after closing, built-in ad and tracker blocking (EasyList and EasyPrivacy through Brave's engine), and one bar for addresses, search (DuckDuckGo) and bookmarks. 50+ tests, continuous integration.
- **[Kip](https://github.com/ChatCarbo/Kip)** (archived): local password manager (Argon2id + XChaCha20-Poly1305), a learning project, no longer maintained, 150+ unit tests.

**Next:** extend CI (already on €scarcell) to every repo, and check €scarcell's figures against real bank statements.

</details>
