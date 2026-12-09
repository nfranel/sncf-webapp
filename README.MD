# sncf-webapp

Application web de suivi ferroviaire construite au-dessus des marts dbt du projet [sncf-pipeline](../sncf-pipeline) : API ASP.NET Core (.NET 10) et front Angular (à venir), organisés selon la Clean Architecture.

## Prérequis

- .NET SDK 10
- Docker et Docker Compose v2
- Le projet `sncf-pipeline` démarré : l'API lit la base `sncf-db` via son réseau Docker
- Node LTS et Angular CLI (front, à venir)

## Structure

```
sncf-webapp/
├── src/
│   ├── SncfWebApp.Domain/           # entités et règles métier, sans dépendance
│   ├── SncfWebApp.Application/      # cas d'usage et interfaces (ports)
│   ├── SncfWebApp.Infrastructure/   # accès PostgreSQL (implémente les ports)
│   └── SncfWebApp.Api/              # API HTTP, composition root, Dockerfile
├── tests/
│   ├── SncfWebApp.Domain.Tests/
│   ├── SncfWebApp.Application.Tests/
│   ├── SncfWebApp.Infrastructure.IntegrationTests/
│   ├── SncfWebApp.Api.IntegrationTests/
│   └── SncfWebApp.Architecture.Tests/
├── docker-compose.yml
├── .env.example
└── SncfWebApp.slnx
```

Sens des dépendances : `Api → Application ← Infrastructure`, `Application → Domain`. L'Api ne référence Infrastructure que pour l'injection de dépendances.

## Configuration

```bash
cp .env.example .env
```

Renseigner dans `.env` les identifiants de la base (mêmes valeurs que dans `sncf-pipeline`) et le nom réel du réseau Docker :

```bash
docker network ls | grep sncf_net
```

Le fichier `.env` n'est jamais commité.

## Lancement

```bash
# 1. Démarrer le pipeline (base de données)
cd ../sncf-pipeline && docker compose up -d

# 2. Démarrer l'API
cd ../sncf-webapp && docker compose up --build -d

# 3. Vérifier
curl http://localhost:5080/health
```

| Service | Hôte | Réseau Docker |
|---|---|---|
| API | `localhost:5080` | `sncf-webapp-api:8080` |
| PostgreSQL | `localhost:5433` | `sncf-db:5432` |

## Tests

```bash
dotnet test
```

## Arrêt

```bash
docker compose down
```