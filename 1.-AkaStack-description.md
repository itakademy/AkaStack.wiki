# AkaStack
**Enterprise-grade development environment**
---

## Executive summary

**AkaStack** is a **production-oriented development box** designed to provide teams with a **stable, reproducible and scalable** environment for modern web applications.

It is not a demo stack, nor a quick local setup.  
It is a **professional foundation** meant to support:

- serious development workflows
- team onboarding
- long-lived projects
- pre-production parity

The box enforces **clear separation of concerns**, **process supervision**, and **operational discipline** from day one.

---

## What this box provides

AkaStack delivers a **full-stack, production-like environment** based on proven standards:

### Core stack
- **Apache** – single HTTP entry point, reverse proxy
- **Laravel** – backend API & admin panel (PHP-FPM)
- **Next.js** – frontend application
- **MariaDB** – relational database
- **MongoDB** – NoSQL database
- **Redis** – cache & queue backend

### Process management
- **Supervisor** – PHP/Laravel background processes
- **PM2** – Node.js / Next.js runtime management

### Tooling & observability
- **Laravel Horizon** – queue monitoring & control
- **Swagger UI** – API documentation
- **MailHog** – email testing
- **phpMyAdmin** – database access (dev only)

### Quality & automation
- **GitHub Actions CI**
- Automated tests & static analysis
- Versioning, release and changelog tooling

---

## Architecture philosophy

This box follows a few non-negotiable principles:

- **One responsibility per service**
- **No manual background processes**
- **No dev shortcuts leaking into production**
- **Single source of truth for configuration**
- **Infrastructure separated from application code**

High-level flow:
```text
Browser
↓
Apache (reverse proxy)
├── (domain.tld) → This file (README)
├── www.(domain.tld) →  Next.js Front(PM2)
├── back.(domain.tld) → Laravel Front 
├── back.(domain.tld)/admin → Laravel Back (Filament)
├── back.(domain.tld)/api → Laravel Api Platform 
├── back.(domain.tld)/horizon → Queue monitoring
├── swagger.(domain.tld) → API documentation
├── *.(domain.tld)/phpmyadmin → MariaDb administration
├── mongo.(domain.tld) → MongoDb administration
├── mail.(domain.tld) → Mail monitoring
```

---

## Repository responsibilities

This repository focuses on **infrastructure and orchestration**.

It is designed to host:
- Vagrant configuration
- provisioning scripts
- service configuration
- documentation entry points

Application code (backend & frontend) lives in **dedicated repositories**, typically integrated as Git submodules.

This separation allows:
- independent versioning
- clearer CI pipelines
- cleaner ownership boundaries



### What you will find there
- architecture details
- service responsibilities
- operational runbooks
- onboarding guides
- development workflows
- release & versioning policy

👉 The documentation is intentionally **kept outside the README** to remain structured, versioned and extensible.

---

## Versioning & releases

- The project follows **Semantic Versioning**
- The current version is defined in a single `VERSION` file
- Releases are tagged and documented automatically
- A generated `CHANGELOG.md` tracks all notable changes

This ensures:
- traceability
- reproducibility
- CI alignment
- team-wide clarity

---

## CI / Quality gates

Continuous Integration is handled via **GitHub Actions** and enforces:

- backend tests & static analysis
- frontend linting & build
- submodule consistency
- fail-fast feedback

No change is considered acceptable without passing CI.

---

## What this box is not

To avoid ambiguity, AkaStack is **not**:
- a quick local demo
- a Docker playground
- a one-off dev machine
- a framework tutorial

It is an **engineering asset**, not a shortcut.

---

## Intended audience

AkaStack designed for:

- engineering teams
- technical leads
- training & certification platforms
- SaaS and API-first projects
- organizations requiring reproducibility and auditability

It assumes **basic familiarity with Git, Linux and web stacks**.


---

## License

This project is distributed under the **MIT License**.  
You are free to use, modify and share it.


