# docerk-compose-power

Docker Compose uruchamiający całe środowisko aplikacji **Power** (monitoring elektrowni):
PostgreSQL + Keycloak (realm z `keycloakConfig/gliwson-realm.json`), MySQL, Redis, RabbitMQ,
backend (`gliwson/backend`) i frontend (`gliwson/frontend`). Kod backendu/frontendu: repozytoria
[Power-mic](https://github.com/Gliwson/Power-mic) (wersja z Keycloak/Redis/RabbitMQ) i
[power](https://github.com/Gliwson/power) (pierwsza wersja REST API).

## Uruchomienie

```bash
cp .env.example .env   # ustaw hasła
docker compose up -d
```

Frontend: http://localhost:4200, backend: http://localhost:8085, Keycloak: http://localhost:8080.
