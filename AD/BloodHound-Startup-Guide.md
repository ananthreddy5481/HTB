# BloodHound Community Edition — macOS Startup Guide

For the existing Apple Silicon Mac installation (BloodHound CE v9.11.2). This guide restarts the installed local services after a Mac reboot; it does not reinstall them.

## 1. Start Docker Desktop

```bash
open -a Docker
```

Wait for Docker Desktop to finish starting, then run:

```bash
docker ps
```

If the Docker daemon is unavailable, wait and retry. An empty table is normal when no containers are running.

## 2. Start the existing containers

```bash
docker ps -a
docker start bloodhound-app-db-1 bloodhound-graph-db-1
```

Run `docker ps` and wait until both databases report healthy. Then run:

```bash
docker start bloodhound-bloodhound-1
docker ps
```

If the containers are already running, there is no need to start them again.

## 3. Open BloodHound

```bash
open http://127.0.0.1:8080
```

Sign in with your existing local BloodHound credentials. Allow the application time to initialize if the page is not immediately available.

## 4. Stop BloodHound after use

```bash
docker stop bloodhound-bloodhound-1
docker stop bloodhound-app-db-1 bloodhound-graph-db-1
```

You can then quit Docker Desktop. Stopping containers does not delete their stored data.

## Configuration reference

| Component | Configuration |
|---|---|
| Installation directory | `~/Tools/BloodHound-CE` |
| BloodHound | `bloodhound-bloodhound-1` |
| PostgreSQL | `bloodhound-app-db-1` |
| Neo4j | `bloodhound-graph-db-1` |
| Web interface | `http://127.0.0.1:8080` |
| Neo4j ports | 7474 (HTTP), 7687 (Bolt) |
| PostgreSQL port | 5432 (container) |

## Troubleshooting and precautions

- Docker connection error: start Docker Desktop and wait for its engine.
- Container not found: run `docker ps -a` to verify the names. The names above are from the existing installation and may change after a reinstall.
- Web interface unavailable: verify the three containers are running and allow initialization to finish.
- Do not delete Docker volumes or reset Docker Desktop unless you intend to erase stored data.
- No standalone Java or Neo4j startup is needed for this deployment.
