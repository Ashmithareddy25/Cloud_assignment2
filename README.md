# Assignment 2: Docker Containers

Two-service stack using Docker Compose:
- **PostgreSQL** with seeded `trips(city, minutes, fare)`
- **Python app** that queries stats and writes `out/summary.json`

## Run
```bash
make all
# or:
docker compose up --build

