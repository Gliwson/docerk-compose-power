# docerk-compose-power

Docker Compose uruchamiający całe środowisko aplikacji **Power** (monitoring elektrowni): PostgreSQL + Keycloak (realm z `keycloakConfig/gliwson-realm.json`), MySQL, Redis, RabbitMQ, backend (`gliwson/backend`) i frontend (`gliwson/frontend`). Kod backendu/frontendu: [Power-mic](https://github.com/Gliwson/Power-mic) (wersja z Keycloak/Redis/RabbitMQ) i [power](https://github.com/Gliwson/power) (pierwsza wersja REST API).

## Uruchomienie
    cp .env.example .env   # ustaw hasla
    docker compose up -d

Keycloak: http://localhost:8080 (realm importowany z `keycloakConfig/gliwson-realm.json`).
Obrazy `gliwson/backend` i `gliwson/frontend` pochodza z Docker Hub (tag `latest` – przypnij wersje).

Frontend: http://localhost:4200, backend: http://localhost:8085.
