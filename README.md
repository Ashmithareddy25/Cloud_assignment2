# Assignment 2: Docker Containers

Two-service stack using Docker Compose:
- **PostgreSQL** with seeded `trips(city, minutes, fare)`
- **Python app** that queries stats and writes `out/summary.json`

## Run
```bash
make all
# or:
docker compose up --build
2. Stop & Clean Up
docker compose down -v

Check Outputs

After the app finishes:

Console will print JSON summary

./out/summary.json will contain the same structured data

📊 Example Output

Console / stdout:

{
  "total_trips": 6,
  "avg_fare_by_city": [
    {"city": "Charlotte", "avg_fare": 16.25},
    {"city": "New York", "avg_fare": 19.0},
    {"city": "San Francisco", "avg_fare": 20.25}
  ],
  "top_by_minutes": [
    {"city":"San Francisco","minutes":28,"fare":29.3},
    {"city":"New York","minutes":26,"fare":27.1},
    {"city":"Charlotte","minutes":21,"fare":20.0}
  ]
}


File written to out/summary.json: same JSON content.

🧪 Testing & Verification

Verified that the app container waits until the database is healthy before executing.

Confirmed that output file is persisted in the out/ folder after every run.

Tested changing the environment variable APP_TOP_N in compose.yaml to verify top-N logic works.

Ran make clean to confirm that cleanup removes and recreates the out/ directory.

⚠️ Troubleshooting

IndentationError in Python: Fixed by aligning code blocks with 4 spaces consistently.

Dockerfile not found: Ensure filenames are exactly Dockerfile (case-sensitive, no extensions).

Port 5432 already in use: Edit compose.yaml and change the line to 5433:5432.

Image pull errors: If python:3.11-slim fails, try python:3.12-slim or use a VPN if behind a firewall.

📚 Lessons Learned

Learned how Docker Compose enables multiple containers to communicate easily.

Gained practice in writing Dockerfiles for both Python and Postgres services.

Understood the importance of health checks and retry logic for dependent services.

Experienced how small syntax issues (e.g., indentation in Python, file naming in Docker) can cause build/run failures.


