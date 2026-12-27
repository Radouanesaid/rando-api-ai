# Rando Club — API IA

Backend IA de **Rando Club**, un club de randonnée et de vélo à Paris et en Île-de-France.

Il fait deux choses :

- **Chatbot RAG :** répond aux questions sur le club à partir de ses propres documents.
- **Messages WhatsApp :** rédige le message envoyé à un membre accepté à une sortie.

Le site web est dans un second repo, `rando-club`.

## Sommaire

1. [Où en est le projet](#où-en-est-le-projet)
2. [Architecture](#architecture)
3. [Lancer en local](#lancer-en-local)
4. [Variables d'environnement](#variables-denvironnement)
5. [Endpoints](#endpoints)
6. [Comment marche le RAG](#comment-marche-le-rag)
7. [Déploiement](#déploiement)
8. [Connexion avec le site](#connexion-avec-le-site)
9. [Tester](#tester)

## Où en est le projet

_Dernière mise à jour : 26 décembre 2026._

### ✅ Fait

- API FastAPI avec 3 endpoints
- RAG complet : indexation, recherche, réponse avec ses sources
- Base vectorielle locale : 16 documents indexés (9 sorties, 7 dates de l'histoire du club)
- Génération de messages WhatsApp
- Traçage des appels avec Langfuse
- Collection Postman

### 🔲 À faire

- **Protéger l'API** : pas d'authentification ni de limite de requêtes, donc à ne pas exposer telle quelle
- **Gérer les erreurs** des services externes (Groq, Gemini)
- **Déployer** : pas de Dockerfile, pas de CI/CD, l'API tourne uniquement en local
- **Enrichir le corpus** : il est écrit à la main et ne contient pas les prochaines sorties
- **Tests automatisés et évaluation des réponses** : rien pour l'instant

## Architecture

```
                    FastAPI (main.py)
                           │
          ┌────────────────┴─────────────────┐
          ▼                                  ▼
      POST /ask              POST /generate/whatsapp-message
          │                                  │
          ▼                                  ▼
    chains/rag.py               chains/whatsapp_message.py
          │                                  │
   ┌──────┼───────────┐                      │
   ▼      ▼           ▼                      ▼
Gemini  ChromaDB     Groq                  Groq
(vecteur) (recherche) (réponse)            (message)

Langfuse trace chaque appel.

Indexation, lancée à la main :
corpus/*.json ──► index_corpus.py ──► Gemini ──► ChromaDB (chroma_data/)
```

### Stack

| Brique | Technologie |
|---|---|
| Langage | Python 3.12 |
| API | FastAPI, Uvicorn |
| Orchestration | LangChain |
| LLM | Groq, modèle `openai/gpt-oss-120b` |
| Embeddings | Google Gemini, modèle `gemini-embedding-001` |
| Base vectorielle | ChromaDB, stockée sur disque |
| Observabilité | Langfuse |
| Dépendances | uv |

### Fichiers

| Fichier | Rôle |
|---|---|
| `main.py` | Endpoints et traçage Langfuse |
| `config.py` | Charge `.env.{APP_ENV}` |
| `chains/rag.py` | Recherche des documents et réponse |
| `chains/whatsapp_message.py` | Rédaction du message WhatsApp |
| `index_corpus.py` | Indexe le corpus dans ChromaDB |
| `corpus/` | Documents sources en JSON (`id`, `type`, `text`) |
| `chroma_data/` | Base vectorielle générée, **non versionnée** |
| `postman/` | Collection et environnement Postman |

## Lancer en local

Prérequis : [uv](https://docs.astral.sh/uv/), et des clés Groq, Gemini et Langfuse.

```powershell
# 1. Installer les dépendances
uv sync

# 2. Créer le fichier d'environnement, puis remplir les clés
#    (à sauter si .env.local existe déjà)
Copy-Item .env.example .env.local

# 3. Indexer le corpus (au premier lancement et après chaque changement du corpus)
uv run python index_corpus.py

# 4. Lancer l'API
uv run uvicorn main:app --reload --port 8081
```

- API : http://localhost:8081
- Documentation interactive : http://localhost:8081/docs

**Erreur `Errno 10048` ?** Le port 8081 est déjà pris : l'API tourne sans doute dans un autre terminal.

## Variables d'environnement

| Variable | Rôle |
|---|---|
| `APP_ENV` | Choisit le fichier chargé : `local` (par défaut), `rec` ou `prod` |
| `GROQ_API_KEY` | LLM |
| `GEMINI_API_KEY` | Embeddings |
| `LANGFUSE_PUBLIC_KEY` | Traçage |
| `LANGFUSE_SECRET_KEY` | Traçage |
| `LANGFUSE_HOST` | `https://cloud.langfuse.com` par défaut |

- `APP_ENV` se définit dans le terminal, pas dans le fichier : c'est lui qui choisit le fichier à lire.
- Seul `.env.example` est versionné. Ne jamais commiter les autres.

## Endpoints

### `GET /health`

Répond `{"status": "ok"}`.

### `POST /ask`

```json
{ "question": "une rando facile" }
```

Réponse :

```json
{ "answer": "...", "sources": ["etretat-aout-2025", "..."] }
```

`sources` contient les identifiants des 3 documents fournis au modèle.

### `POST /generate/whatsapp-message`

| Champ | Obligatoire |
|---|---|
| `title`, `date`, `time`, `location` | Oui |
| `distance`, `duration`, `elevation`, `maps_url`, `places_left`, `group_link` | Non |

Tous les champs sont des chaînes de caractères, y compris `places_left`.

```json
{
  "title": "Randonnée à Fontainebleau",
  "date": "samedi 25 juillet",
  "time": "09h00",
  "location": "Gare de Fontainebleau-Avon",
  "distance": "15 km",
  "places_left": "4",
  "group_link": "https://chat.whatsapp.com/exemple123"
}
```

Réponse :

```json
{ "message": "👋 *Randonnée à Fontainebleau*\n📅 ..." }
```

## Comment marche le RAG

1. La question est transformée en vecteur par Gemini.
2. ChromaDB renvoie les 3 documents les plus proches (`TOP_K = 3`).
3. Ces documents sont ajoutés au prompt.
4. Groq répond, avec la consigne de n'utiliser que ces documents et de dire quand il ne sait pas.
5. L'API renvoie la réponse et ses sources.

**Limites**

- La consigne réduit les inventions, mais ne les empêche pas totalement.
- La recherche renvoie toujours 3 documents, même s'ils n'ont aucun rapport avec la question.
- Un document retiré de `corpus/` reste dans la base : supprimer `chroma_data/`, puis réindexer.

## Déploiement

**État : non déployé.** Aucune URL, aucun pipeline. `rec` et `prod` sont prévus dans `config.py`, mais rien n'est en place derrière.

Étapes proposées :

1. Protéger l'API avec une clé partagée avec le site.
2. Écrire un `Dockerfile`.
3. Générer `chroma_data/` pendant le build ou au déploiement, car le dossier n'est pas dans git.
4. Choisir l'hébergement (le site est déjà sur AWS, région `eu-west-3`).
5. Stocker les clés dans AWS Parameter Store.
6. Ajouter un workflow GitHub Actions, comme pour le site.

## Connexion avec le site

**État : connecté en local**, branche `connect-front-to-back` des deux repos.

- **Chatbot et bouton « Envoyer lien » :** le navigateur appelle l'API en direct. CORS autorise `http://localhost:3000`, seulement si `APP_ENV=local`.
- **Bouton « Prévisualiser » du calendrier :** passe par une route serveur Nuxt (`/api/ai/*`).

Avant toute mise en ligne, l'API doit être protégée : elle n'a pas d'authentification.

## Tester

- **Postman :** importer les deux fichiers de `postman/`, puis choisir l'environnement local.
- **Script :** `bash test_ask.sh` pose 4 questions, dont une hors sujet (la météo).
- **WhatsApp :**

```powershell
curl.exe -X POST http://localhost:8081/generate/whatsapp-message -H "Content-Type: application/json" -d "@test_payload.json"
```
