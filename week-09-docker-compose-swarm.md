# Week 9: Docker Compose and Docker Swarm

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-9-docker-compose-swarm-lab.html>

## Concise description

Move from five manually linked voting-app containers to a declarative Compose stack, then create a three-node Swarm, scale/reschedule Nginx, and place an AWS ALB in front of workers. The challenge adds application-level Prometheus metrics and failure observation.

The source installs the legacy standalone `docker-compose`, so the commands below use that form. If you instead install the current Compose v2 plugin and verify `docker compose version`, replace `docker-compose` with `docker compose`. `depends_on` controls start order, not readiness. The tutorial's PostgreSQL 9.4, Python 3.9, .NET Core 3.1, Node 10, weak credentials, and mutable tags are educational legacy components, not production choices.

## Challenge: Add Prometheus monitoring with Docker Compose

**Goal.** Instrument Vote with `app_votes_total{choice=...}`, expose `/metrics`, scrape `vote:80` every two seconds, run Prometheus on 9090, vote and query the counter, stop Vote, and see its target become down.

Add `prometheus_client` to `vote/requirements.txt`. In `app.py`:

```python
from prometheus_client import Counter, CONTENT_TYPE_LATEST, generate_latest

vote_counter = Counter(
    "app_votes_total",
    "Total number of successfully recorded votes",
    ["choice"],
)

# After redis.rpush successfully records a submitted vote:
vote_counter.labels(choice=vote).inc()

@app.route("/metrics")
def metrics():
    return generate_latest(), 200, {"Content-Type": CONTENT_TYPE_LATEST}
```

Increment after `redis.rpush`, not before, so failed writes are not counted. The repository starts four Gunicorn workers, but normal Prometheus counters are process-local. For this small lab use one worker; production should configure Prometheus multiprocess mode correctly.

Change the Vote Dockerfile's final command to one worker before rebuilding:

```dockerfile
CMD ["gunicorn", "app:app", "-b", "0.0.0.0:80", "--log-file", "-", "--access-logfile", "-", "--workers", "1", "--keep-alive", "0"]
```

`prometheus.yml`:

```yaml
global:
  scrape_interval: 2s
scrape_configs:
  - job_name: vote_app
    metrics_path: /metrics
    static_configs:
      - targets: ["vote:80"]
```

Compose addition:

```yaml
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
    depends_on:
      - vote
```

`vote:80` is internal Compose DNS/port; 8080 is only the host-published port. Rebuild and verify:

```bash
cd /root/simple-voting-application/vote
docker build --pull -t voting-app .
cd /root                          # contains docker-compose.yml and prometheus.yml
docker-compose config
docker-compose up -d --force-recreate
docker-compose ps
curl -fsS http://127.0.0.1:8080/metrics | grep app_votes
curl -fsS http://127.0.0.1:9090/-/ready
```

Cast at least one vote (a label appears only after increment), open `/targets`, and query:

```promql
app_votes_total
sum by (choice) (app_votes_total)
rate(app_votes_total[1m])
up{job="vote_app"}
```

```bash
docker-compose stop vote
# After failed scrapes, up{job="vote_app"} becomes 0.
docker-compose start vote
```

Prometheus's unprotected UI should not be world-open; restrict TCP 9090 to your IP/VPN or use an authenticated proxy. A two-second interval is useful for a demo but aggressive in many production systems.

**Alternative.** Node Exporter and cAdvisor provide host/container resource metrics but not business vote counts. Blackbox Exporter tests availability but not internals. Grafana visualizes data but does not collect/store it. CloudWatch or managed Prometheus is operationally stronger on AWS, but the local service teaches instrumentation and Compose DNS directly.
