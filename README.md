# Assistant intelligent de premiers secours

**Chatbot agentique de TALN, vocal et multilingue, pour l'assistance pré-hospitalière au Maroc.**
Projet d'équipe, ENSA de Tanger, Équipe 11, 2026–2027.

> ⚠️ **Prototype académique non validé médicalement.** Il ne remplace jamais un appel aux secours :
> **141** (SAMU), **15** (Protection civile), **112** (depuis un mobile).

## L'équipe

| Membre | Rôle | Responsabilités |
|---|---|---|
| **Soukaina ELOUANSAIDI** | Scrum Master et DevOps | Planning, Docker, sécurité, déploiement |
| **Rahma ELYAHYAI** | Responsable agent et TALN | LangGraph, LLM, garde-fous, évaluation |
| **Sara LAAROUSSI** | Responsable données et protocoles | Fiches, traductions, Qdrant, validation |
| **Manar OUAHABI** | Responsable interface et voix | PWA, Whisper, audios, tests utilisateurs |

**Encadrant :** Pr Khalide AMECHNOUNE

## Le projet en bref

Lors d'une urgence, le premier témoin n'est souvent pas formé. L'application le guide **une consigne
courte à la fois** jusqu'à l'arrivée des secours, par écrit ou à la voix, en **français, arabe et darija**.

**Principe de sécurité : « L'IA comprend, les règles décident, les fiches parlent. »**

- Le LLM local sert uniquement à **comprendre** le message (cas d'urgence, oui / non, langue).
- Un **arbre de décision LangGraph** à nœuds fixes choisit l'étape suivante.
- Chaque consigne vient **mot pour mot d'une fiche validée** (ERC 2025, Croix-Rouge / FICR 2025),
  contrôlée par empreinte SHA-256 avant affichage. **Aucune consigne n'est générée par l'IA.**

**Six cas couverts (adulte) :** arrêt cardiaque, étouffement, hémorragie externe, inconscience, AVC, brûlure.

## Architecture

Déploiement souverain avec **Docker Compose** : aucune donnée n'est envoyée vers le cloud.

| Service | Technologie | Rôle |
|---|---|---|
| `caddy` | Caddy | HTTPS, limite de débit (seul service exposé) |
| `api` | FastAPI + LangGraph | Agent, garde-fous (Presidio, Pydantic), fiches (SQLite) |
| `ollama` | Qwen2.5 + bge-m3 | Compréhension et embeddings, en local |
| `qdrant` | Qdrant | Recherche hybride dans les fiches |
| `voice` | faster-whisper | Transcription de la voix, en local |
| `web` | React (PWA) | Interface mobile : numéros, GPS, micro, boutons |

## Arborescence

```
assistant-premiers-secours-ia/
├── docker-compose.yml
├── Caddyfile
├── api/                  # FastAPI, agent LangGraph, garde-fous, ingestion Qdrant
├── voice/                # Service faster-whisper
├── web/                  # PWA React
├── data/
│   ├── protocoles/       # Sources officielles : SOURCES.md, SHA256SUMS.txt, synthèse
│   ├── fiches/           # Fiches JSON versionnées (ex. CARD-ADULTE-01.json)
│   └── evaluation/       # Phrases annotées
├── outils/               # Scripts (vérification des fiches, téléchargements)
└── validation_medicale/  # Grilles de relecture
```

Les PDF officiels **ne sont pas versionnés** (droits d'auteur) : voir `data/protocoles/SOURCES.md`
pour les liens, et `SHA256SUMS.txt` pour vérifier les fichiers téléchargés.

## Planning (Scrum)

| Sprint | Dates | Objectif |
|---|---|---|
| Sprint 0 | 7 → 13 déc. 2026 | Cadrage, besoins, conception (terminé) |
| Sprint 1 | 14 → 20 déc. 2026 | Socle Docker, arrêt cardiaque en français par texte |
| Sprint 2 | 21 → 27 déc. 2026 | Six cas, Qdrant, administration, bilan |
| Sprint 3 | 28 déc. 2026 → 3 janv. 2027 | Voix, arabe, darija, mode dégradé |
| Sprint 4 | 4 → 10 janv. 2027 | Tests, sécurité, livraison et soutenance |

Le suivi des tâches se fait dans le GitHub Project lié à ce dépôt (onglet **Projects**).

## Vérifier une fiche

```bash
python outils/verifier_fiche.py data/fiches/CARD-ADULTE-01.json
```

## Données et confidentialité

Les données de santé sont sensibles (loi marocaine 09-08, CNDP). Le prototype utilise **uniquement des
données fictives** : l'audio est supprimé après transcription, la position GPS reste sur le téléphone,
et la session expire après 2 heures.
