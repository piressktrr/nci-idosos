# NCI Idade Dourada

**English** · [Português](README.pt-BR.md)

[![CI](https://github.com/piressktrr/nci-idosos/actions/workflows/django.yml/badge.svg?branch=main)](https://github.com/piressktrr/nci-idosos/actions/workflows/django.yml)
![Python 3.14](https://img.shields.io/badge/Python-3.14-39685a?logo=python&logoColor=white)
![Django 6.1](https://img.shields.io/badge/Django-6.1-39685a?logo=django&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-39685a?logo=postgresql&logoColor=white)
![Render](https://img.shields.io/badge/deploy-Render-39685a?logo=render&logoColor=white)
[![License Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-39685a)](LICENSE)

A web system for the **NCI Idade Dourada de Pinheiros**, a senior community center (Núcleo de Convivência de Idosos)
run in partnership with the São Paulo city government. Today the NCI staff consolidate paper attendance sheets by hand
to fill in the **FMR**, the city's monthly report. The system keeps participant records and attendance and computes the
FMR from them. Built as an academic capstone project (Projeto Integrador). The interface and the code are in
Portuguese.

## What it does

| Module | Purpose |
|---|---|
| **Participants** | Records, social status and history of admissions, leaves and exits |
| **Activities** | Schedule, classes, enrollment, roll call typed from the signed sheets, attendance and waiting list |
| **FMR** | The city's monthly report, computed from the records and the attendance |
| **Staff accounts** | Accounts for the NCI team, with two profiles: **Equipe** (team) and **Administrador** |

Every change is kept in an immutable audit log, with who did it and when. Personal data is handled with Brazil's data
protection law (LGPD) in mind: access by profile and exports recorded in the audit log.

## How it was built

Requirements engineering with the client came before the first line of code. We interviewed the NCI twice, studied
the FMR and the attendance sheets, and built two prototypes: a visual one with the screens and a
[business-rules prototype in Python](prototipos/conceito_console/). The visual prototype was reviewed with the NCI in
the second interview. That work produced more than 100 requirements (functional, non-functional and business rules),
each marked Confirmed or Pending. Open questions went back to the NCI, and their answers updated the requirements
during development.

![Timeline: immersion at NCI, prototypes, second interview, requirements, coding, NCI answers, test environment and production](docs/img/timeline.svg)

In the code, the workflow is one branch per requirement and a PR to `develop`, with CI and review. A requirement is
only marked done with a test that proves it, and there are more than 800 automated tests.

## Architecture

![Architecture: GitHub and CI, web service on Render with the Django apps on top of core, and Render's PostgreSQL](docs/img/architecture.svg)

- **Application:** a Django monolith with one app per module. Modules connect through contracts and settings, not
  through foreign keys to each other, and the FMR only reads the other modules. Audit and profiles live in `core`.
- **Delivery:** every PR runs on GitHub Actions (lint, checks, migrations and tests). Merging to `main` deploys to
  Render: `collectstatic` at build, `migrate` at start, `gunicorn` serving Django and `whitenoise` serving static
  files.
- **Environments:** Render is for testing only, with fictitious data. Production with real data, in 2027, will run on
  hosting agreed with the NCI.

## Run locally (Windows / PowerShell)

Requires Python 3.14 and Docker. Only the database runs in Docker; Django runs from the `.venv`.

```powershell
Copy-Item .env.example .env        # replace the example values
docker compose up -d               # PostgreSQL on 127.0.0.1:5433
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py runserver
```

Open <http://localhost:8000/entrar/>. Tests: `.\.venv\Scripts\python.exe manage.py test`, with the container running.

## Documentation (in Portuguese)

- [Requirements](docs/requisitos/) and [progress per requirement](docs/progresso/)
- [Contracts between modules](docs/dependencias.md)
- [Branch and PR workflow](docs/workflow_git.md)
- [Operations](docs/operacao/manutencao.md), [backup](docs/operacao/backup.md) and
  [Render test environment](docs/operacao/deploy-teste.md)

## License

[Apache 2.0](LICENSE).
