# docerk-compose-power

Stos docker-compose: Keycloak (+ Postgres), backend Spring, frontend, MySQL, Redis, RabbitMQ.

## Uruchomienie
    cp .env.example .env   # ustaw hasla
    docker compose up -d

Keycloak: http://localhost:8080 (realm importowany z `keycloakConfig/gliwson-realm.json`).
Obrazy `gliwson/backend` i `gliwson/frontend` pochodza z Docker Hub (tag `latest` – przypnij wersje).
