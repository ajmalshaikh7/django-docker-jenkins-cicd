# Django on AWS EC2 — Jenkins CI/CD with Docker Compose

Deploy a two-tier Django application from GitHub to an Amazon Linux EC2 instance. Jenkins builds the web image, starts the application with Docker Compose, runs Django’s system checks and tests the HTTP endpoint.

Gunicorn serves Django in one container. PostgreSQL runs in another and stores its data in a named volume. This lets the pipeline replace the web container while keeping registered users and application data.

## Contents

[Architecture](#architecture) · [Prerequisites](#prerequisites) · [Repository Structure](#repository-structure) · [Quick Start](#quick-start) · [Recovery Workflow](#recovery-workflow) · [Deployment Permissions](#deployment-permissions) · [Verified Results](#verified-results) · [Troubleshooting](#troubleshooting) · [Credits](#credits)

## Architecture

```mermaid
flowchart TD
    Git["GitHub · main"] -->|Checkout| J
    subgraph EC2["AWS EC2 · Amazon Linux 2023"]
        J["Jenkins · 8080"] -->|Build and deploy| C["Docker Compose"]
        C -->|Start database| DB["db · PostgreSQL 16"]
        C -->|Start web after database is healthy| W["web · Gunicorn and Django"]
        J -->|HTTP check| P["Host port 8000"]
        P -->|Forward to port 5005| W
        W -->|db:5432| DB
        DB -->|Read and write| V[("Volume · db_data")]
    end
    B["Browser"] -->|HTTP| P
```

The browser connects to port **8000** on EC2. Docker forwards the request to Gunicorn on port **5005** inside the web container. Django reaches PostgreSQL at `db:5432` using the Compose service name. The database requires no public port.

### Pipeline stages

| Stage | Action | Purpose |
| --- | --- | --- |
| Checkout | `checkout scm` | Retrieve the selected Git revision. |
| Build Docker Image | `docker compose build` | Build the web image from the Dockerfile. |
| Deploy Application | `docker compose up -d` | Start the services and recreate containers whose configuration or image changed. |
| Django Check | `docker compose exec -T web python manage.py check` | Detect common Django configuration problems. |
| Health Check | `curl -f http://localhost:8000/` | Check the published endpoint after a ten-second wait. |

The [Jenkinsfile](Jenkinsfile) prevents concurrent builds. The [Compose configuration](docker-compose.yml) uses `pg_isready` to check PostgreSQL every five seconds and waits for a healthy database before starting the web service.

## Prerequisites

- A Linux host with Git, Docker, Docker Compose and curl. The lab used Amazon Linux 2023 on EC2.
- Jenkins with Java 21, Pipeline and Git support. The lab uses the built-in node on the Docker host.
- A Jenkins service account that can run Docker and Compose.
- Port `8000` accessible to the intended browser clients. Restrict Jenkins administration on port `8080` to trusted clients.

## Repository Structure

```text
.
├── core/                       # Django settings and application configuration
├── home/                       # Django application
├── templates/
│   └── pages/dashboard.html    # Dashboard used to verify a release
├── static/                     # CSS, JavaScript and images
├── manage.py                   # Django management commands
├── requirements.txt            # Python dependencies
├── gunicorn-cfg.py             # Gunicorn listener and worker settings
├── Dockerfile                  # Web image
├── docker-compose.yml          # Web, database, volume and readiness check
├── Jenkinsfile                 # Pipeline definition
└── env.sample                  # Example environment settings
```

## Quick Start

### 1. Clone the repository

For local edits, clone the repository and enter the project directory.

```bash
git clone https://github.com/ajmalshaikh7/django-docker-jenkins-cicd.git
cd django-docker-jenkins-cicd
```

### 2. Configure the database credential

In Jenkins, open **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**.

| Field | Value |
| --- | --- |
| Kind | Secret text |
| ID | `django-db-password` |
| Secret | The PostgreSQL password for the application user |

Jenkins supplies the secret as `DB_PASSWORD`. Compose passes it to Django as `DB_PASS` and to PostgreSQL as `POSTGRES_PASSWORD`. For an existing database, use the password already configured for its database user.

### 3. Create the pipeline

Choose **New Item → Pipeline** and save the following settings.

| Setting | Value |
| --- | --- |
| Job name | `django-cicd-pipeline` |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/ajmalshaikh7/django-docker-jenkins-cicd.git` |
| Branch | `*/main` |
| Script Path | `Jenkinsfile` |

Select **Build Now** and follow **Console Output**. For automatic builds on push, configure the GitHub hook trigger in Jenkins and a corresponding webhook in GitHub. Check the delivery and confirm that the triggered build uses the pushed commit.

### 4. Verify the deployment

Run these commands on the Docker host.

```bash
docker ps
curl -i http://localhost:8000/
```

Look for `python-app` with port mapping `8000->5005/tcp` and a healthy `python-db`. Open `http://<ec2-public-ip>:8000/` in a browser. Register a disposable test account, sign in and sign out.

For a fresh database, apply pending migrations if the application reports missing tables.

```bash
docker exec python-app python manage.py migrate
```

### 5. Verify a release and database persistence

1. Change the visible heading in [dashboard.html](templates/pages/dashboard.html).
2. Commit and push the change. Run the pipeline or confirm that the webhook started it.
3. Sign in with the original test account and check the new heading.

The new heading confirms that the updated template reached the browser. Signing in again checks that the application can still read the existing account. The pipeline’s HTTP check alone cannot establish either result.

## Recovery Workflow

During the lab, the original project directory was missing. The stopped web container still held a copy of the application under `/app`.

```mermaid
flowchart TD
    A["Project directory missing"] --> B["Inspect stopped containers"]
    B --> C["Copy /app from python-app"]
    B --> D["Identify the PostgreSQL volume"]
    C --> E["Review recovered files and Git changes"]
    D --> F["Keep the original Compose project name"]
    E --> G["Deploy through Jenkins"]
    F --> G
    G --> H["Check HTTP, dashboard and login"]
```

The following commands recover the application into a new directory and identify the database mount.

```bash
docker ps -a
docker inspect python-app --format '{{.Config.WorkingDir}}'
docker cp python-app:/app ./python-recovered
docker inspect python-db --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{println}}{{end}}'
```

The pipeline sets `COMPOSE_PROJECT_NAME=python_docker` so Jenkins uses the same project name across workspaces. The named volume `python_docker_db_data` stores PostgreSQL files at `/var/lib/postgresql/data`.

**Backup boundary:** The volume survives container replacement on the same host. Before terminating EC2, save a database backup outside the instance if the data matters. Copying the web container recovers application files only.

## Deployment Permissions

Verify Docker access under the same Linux account that runs Jenkins.

```bash
sudo -u jenkins docker ps
sudo -u jenkins docker compose version
```

Docker group membership grants extensive control over the host. Restrict access to the job and its source branch. Keep real credentials, local `.env` files and Git metadata out of the image build context.

## Verified Results

| Check | Result |
| --- | --- |
| Source recovery | Recovered Django source, templates and deployment files from a stopped container. |
| Jenkins pipeline | Completed all five stages after correcting the port mapping. |
| Browser access | Loaded the application through EC2 port 8000. |
| Authentication | Registered a test user, signed in and signed out. |
| Storage | Confirmed the original Compose project name and PostgreSQL volume on the host. |

## Troubleshooting

| Symptom | Diagnosis and resolution |
| --- | --- |
| Docker build failed with permission denied | Jenkins could not access `/var/run/docker.sock`. The service account received Docker group access and Jenkins was restarted to load its group membership. |
| Django check passed but curl returned exit code 56 | `docker logs --tail 40 python-app` showed Gunicorn listening on `0.0.0.0:5005`. Changing the mapping from `8000:8000` to `8000:5005` fixed the connection reset. |
| Existing users appear missing after a deployment | Inspect the database mount and Compose project name before initializing another database. A different project name can select a new volume. |

## Credits

The application is based on [AmalkumarG’s Django container project](https://github.com/AmalkumarG/python-django-container-app). The deployment work covers Docker Compose, PostgreSQL persistence, Jenkins automation and HTTP verification on AWS EC2.

