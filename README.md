<h1>Adrien Dzikowski</h1>

<p>
  <strong>Je résous des problèmes de processus métier, par l’automatisation et par l’IA.</strong><br>
  D’une tâche précise à une chaîne complète, quel que soit le secteur.
</p>

<p>
  <a href="https://adriendzikowski.com"><img alt="Site" src="https://img.shields.io/badge/adriendzikowski.com-111111?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://42.fr"><img alt="42 Lyon" src="https://img.shields.io/badge/42-Lyon-000000?style=flat-square&logo=42&logoColor=white"></a>
  <img alt="Disponible" src="https://img.shields.io/badge/Statut-Disponible-2ea44f?style=flat-square"></p>

---

Développeur. Je choisis la techno selon le problème, pas l’inverse, et je code avec l’IA pour être efficace quelle que soit la stack. Deux ans d’IA en production chez **Vade** (groupe Hornetsecurity) sur la détection de menaces dans les e-mails, une formation en automatisme industriel, et plus de vingt projets personnels livrés de bout en bout. La sécurité et le RGPD font partie du travail, pas d’une annexe.

```text
2 ans     d’IA en production chez Vade, détection de menaces e-mail
20+       projets personnels, du prototype à la mise en production
7 → 1     étapes à la main sur un traitement de devis, après automatisation
```

## Ce sur quoi je travaille

- **[Baremio](https://adriendzikowski.com/#projets)** : correction de copies manuscrites assistée par un modèle de vision. Deux passes indépendantes, sortie JSON contrainte, et aucune note sans validation de l’enseignant. Mise en ligne prévue en 2027.
- **Rubric** : le design system de Baremio, des composants React fondés sur des tokens, avec une documentation lisible par les agents de code.
- **En ce moment, j’approfondis** l’évaluation des RAG et des agents (jeux de tests, LLM-as-judge, suivi des régressions), Microsoft Graph et Google Apps Script.

## Projets choisis

```text
~/projets
│
├── baremio               Corrige des copies manuscrites avec un modèle de vision.
│                         Deux passes indépendantes, aucune note sans validation humaine.
│                         Go · ConnectRPC · OpenRouter · Docker
│
├── pydantic-ai-triage    Trie les tickets de support avec deux agents : un qui
│                         catégorise et décide de l’escalade, un qui rédige la réponse.
│                         Coût compté à chaque exécution, testable sans appeler de modèle.
│                         Python · Pydantic AI · FastAPI
│
├── driverag              Un drive d’entreprise interrogeable en langage naturel.
│                         RAG adaptatif, Mistral 7B en local, vérificateur d’hallucinations.
│                         Aucun document ne part chez un tiers.
│                         Python · Qdrant · Ollama · Go · React
│
├── terrain               Transforme les marchés publics du BTP en signaux de chantier.
│                         69 000 avis et 182 000 attributions ingérés à mémoire constante.
│                         Go · PostgreSQL · React · open data
│
├── datastream            Pipeline distribué de veille immobilière, éprouvé contre un
│                         simulateur de portails hostiles (captcha, rate limit, pannes).
│                         Go · NATS JetStream · ClickHouse · gRPC · OpenTelemetry
│
└── club-analytics        Site et analytics d’un club de foot amateur, branché sur l’API
                          de la FFF. Rejoué sur 92 matchs : 7,3 titulaires sur 11 prédits.
                          React · TypeScript · Decap CMS
```

<sub>Et aussi : <b>Veo Moment Recorder</b> (extension Chrome MV3), <b>Livestock</b> (API de billetterie hexagonale, Go · Valkey · SSE), <b>Prompteer</b> (Tauri · Rust), des sites vitrines sur mesure avec Three.js et GSAP. La plupart de ces dépôts sont privés : le détail est sur <a href="https://adriendzikowski.com/#projets">adriendzikowski.com</a>.</sub>

## Comment je travaille

L’IA est un outil parmi d’autres, et rarement le premier.

```mermaid
flowchart LR
    A[Cartographier<br/>ce qui se fait vraiment] --> B[Repérer<br/>les points de fragilité]
    B --> C[Chiffrer<br/>avant de construire]
    C --> D[Choisir<br/>le bon outil]
    D --> E[Prototyper<br/>avec des garde-fous]
    E --> F[Mesurer, industrialiser,<br/>transmettre]
```

<details>
<summary><b>Règle, script ou LLM ?</b></summary>
<br>

- Déterministe, règles stables, données structurées → **Une règle métier ou un script**
- Des flux entre applications, des déclencheurs → **Une intégration par API et webhooks**
- Du texte libre à classer, extraire ou reformuler → **Un LLM avec sortie structurée et validation**
- Des questions sur une base documentaire interne → **Un RAG qui cite ses sources, évalué**
- Une tâche en plusieurs étapes, avec des outils → **Un agent au périmètre restreint, avec validation humaine et journal**
- Une erreur coûteuse ou irréversible → **Une décision humaine ; l’IA prépare seulement**

```text
Gain net = volume × temps unitaire × coût horaire × part automatisable
         − (exécution + maintenance + coût des erreurs)
```

</details>

## Stack

```yaml
Langages:      [Go, Python, TypeScript, SQL]
IA:            [LLM, RAG, Agents, MCP, Sorties structurées, Pydantic AI, Ollama, Qdrant]
Intégration:   [API REST, Webhooks, OAuth, Microsoft Graph, Apps Script]
Backend:       [FastAPI, gRPC, ConnectRPC, PostgreSQL, ClickHouse, NATS JetStream, Valkey]
Front:         [React, TypeScript, Tailwind CSS, Three.js]
Ops:           [Docker, GitLab CI/CD, ArgoCD, OpenTelemetry, Grafana, Prometheus]
Data / ML:     [Pandas, scikit-learn, XGBoost, TensorFlow]
Sécurité:      [RGPD, OWASP Top 10 LLM, Moindre privilège pour les agents, AI Act]
```

## Parcours

```text
2024 →        Développeur, IA appliquée et automatisation        Projets personnels
2022 – 2024   Développeur backend Go, en alternance               Vade · Hornetsecurity
2023 – 2024   Développeur full-stack                              OpenClassrooms
2022 – 2023   Développeur en intelligence artificielle            École IA Microsoft by Simplon
2020 – 2021   Cursus de programmation                             École 42 Lyon
2017 – 2019   BTS Assistance technique d’ingénieur                Pôle supérieur Baudimont
```

<sub>De l’automatisme industriel à l’IA appliquée. Les projets 42 (C, C++) et de l’École IA sont dans les dépôts publics ci-dessous.</sub>

---

<p align="center">
  <sub><a href="https://adriendzikowski.com/#contact">Me contacter</a></sub>
</p>
