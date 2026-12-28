### Responsable d'études · Logiciels libres en Rust & Kotlin, pilotés par l'IA

Je travaille dans l'industrie, sur des études techniques et de la recherche de pannes. Je suis autodidacte en informatique. Sur ce compte, je publie des logiciels libres que je conçois et que je teste moi-même ; **le code est écrit par des modèles d'IA sous ma direction**.

## 🚆 CarboGO, mon projet principal

<img src="https://raw.githubusercontent.com/ChatCarbo/CarboGO/main/docs/captures/telephone-rapide.jpg" alt="CarboGO : trajet Gare Montparnasse vers Gare de Lyon" width="180" align="right">

**Application Android libre de transports en commun : itinéraires calculés sur le téléphone, même sans réseau, et CO₂ économisé par rapport à la voiture. Sans publicité, sans pistage, sans services Google.**

[**📥 Télécharger la v1.0.3**](https://github.com/ChatCarbo/CarboGO/releases/latest) (Île-de-France) · [**🧪 Essayer la bêta**](https://github.com/ChatCarbo/CarboGO/releases/tag/v2.0.0-beta.1) (toute la France) · [Code source](https://github.com/ChatCarbo/CarboGO)

- **Tous les transports d'Île-de-France** : métro, RER, Transilien, tram, bus, Vélib et vélo, avec temps réel, info trafic, guidage « Descends à la prochaine » et affluence estimée.
- **Moteur vérifié** : calculateur RAPTOR contrôlé contre un calcul exhaustif, et trajets comparés automatiquement aux calculateurs officiels (Île-de-France Mobilités, SNCF, Grenoble).
- **Sobriété mesurée** sur un même téléphone, face à quatre applis concurrentes : la plus légère des quatre testées en mémoire (230 Mo en moyenne sur 10 essais) et en taille (57 Mo installés) ; carte hors ligne en option de 105 Mo.
- **Toute la France en bêta** : plus de 350 réseaux de métropole et d'outre-mer, horaires publiés automatiquement chaque semaine et contrôlés auprès des sources officielles ; chaque ligne est marquée « essayée à bord », « comparée au calculateur officiel » ou « au mieux ». Chiffres du CO₂ contrôlés chaque mois face à l'ADEME.
- **Distribution** : APK signés sur GitHub, publication sur Google Play en cours, F-Droid prévu en juin 2027. 

<br clear="right">

## Autres projets

| Projet | Ce qu'il fait | Statut |
|---|---|---|
| [**€scarcell**](https://github.com/ChatCarbo/escarcell) | Suivi local de l'épargne : livrets réglementés, PEA et PEA-PME, simulation fiscale. Windows, Linux, Raspberry Pi | Archivé : non maintenu, v0.8 disponible, 370+ tests |
| [**PlotFlora**](https://github.com/ChatCarbo/plotflora) | Planification de jardin sur vue aérienne IGN, avec un classement explicable des plantes adaptées | Archivé : non maintenu, v1.2 disponible |
| [**Veloquin**](https://github.com/ChatCarbo/Veloquin) | Navigateur web minimaliste sur le moteur Servo, sans trace et avec blocage des traqueurs | Archivé : non maintenu |
| [**Kip**](https://github.com/ChatCarbo/Kip) | Gestionnaire de mots de passe local (Argon2id, XChaCha20-Poly1305) | Archivé : projet d'apprentissage |

## Ma méthode

1. **Cadrage** : partir d'un besoin réel et l'écrire dans une spécification.
2. **Développement assisté** : faire produire le code par l'IA, le relire, imposer les choix d'architecture et de sécurité.
3. **Vérification** : tests automatiques, comparaison à un calcul de référence, mesures répétées, essais sur de vrais appareils, y compris anciens.
4. **Livraison** : documenter ce qui a été vérifié et ce qui ne l'a pas été, puis publier une version signée.

**Outils :** Rust, Kotlin et Jetpack Compose, Android, MapLibre, Cloudflare Workers, Tauri, Slint, Servo, Svelte, SQLite, Python, Git.

---

<details>
<summary><b>English</b></summary>

### Study Manager · AI-driven free software in Rust & Kotlin

I work in industry on technical studies and troubleshooting, and I am self-taught in computer science. On this account I publish free software that I design and test myself; **the code is written by AI models under my direction**.

#### 🚆 CarboGO, my main project

**Free Android public transport app: journeys computed on the phone, even without network, and CO₂ saved compared with driving. No ads, no tracking, no Google services.**

[**📥 Download v1.0.3**](https://github.com/ChatCarbo/CarboGO/releases/latest) (Île-de-France) · [**🧪 Try the beta**](https://github.com/ChatCarbo/CarboGO/releases/tag/v2.0.0-beta.1) (all of France) · [Source code](https://github.com/ChatCarbo/CarboGO)

- **All Île-de-France transport**: metro, RER, Transilien, tram, bus, Vélib and cycling, with real-time departures, traffic info, "get off at the next stop" guidance and estimated crowding.
- **Verified router**: RAPTOR checked against an exhaustive calculation, and journeys automatically compared with official journey planners (Île-de-France Mobilités, SNCF, Grenoble).
- **Measured frugality** on the same phone against four competing apps: lightest of the four tested in memory (230 MB on average over 10 runs) and size (57 MB installed); optional 105 MB offline map.
- **All of France in beta**: 350+ networks in metropolitan France and overseas, timetables published automatically every week and checked against official sources; each line is marked as tested on board, compared with the official planner, or best effort. CO₂ figures checked monthly against ADEME data.
- **Distribution**: signed APKs on GitHub, Google Play release in progress, F-Droid planned for June 2027.

#### Other projects

- **[€scarcell](https://github.com/ChatCarbo/escarcell)** (archived, no longer maintained, v0.8 available): local savings tracker for French regulated savings accounts, PEA and PEA-PME, with tax simulation. Windows, Linux, Raspberry Pi. 370+ tests.
- **[PlotFlora](https://github.com/ChatCarbo/plotflora)** (archived, no longer maintained, v1.2 available): garden planner on IGN aerial imagery, with an explainable plant suitability ranking.
- **[Veloquin](https://github.com/ChatCarbo/Veloquin)** (archived, no longer maintained): minimalist web browser on the Servo engine, with no trace kept and tracker blocking.
- **[Kip](https://github.com/ChatCarbo/Kip)** (archived): local password manager, a learning project.

#### My method

1. **Scoping**: start from a real need and write it down as a specification.
2. **AI-assisted development**: have the code produced by AI, review it, set the architecture and security choices.
3. **Verification**: automated tests, comparison with a reference calculation, repeated measurements, testing on real devices, including old ones.
4. **Delivery**: document what was verified and what was not, then publish a signed release.

**Tools:** Rust, Kotlin and Jetpack Compose, Android, MapLibre, Cloudflare Workers, Tauri, Slint, Servo, Svelte, SQLite, Python, Git.

</details>
