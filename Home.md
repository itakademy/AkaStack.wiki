# AkaStack
## Enterprise-grade development & learning environment
### Executive summary
AkaStack is a production-oriented development box designed to provide teams and learners with a stable, reproducible, and scalable environment for modern web applications.

It is the reference stack used for onboarding our students. It is not designed as a simple demo, but as a professional foundation that simulates production conditions and teaches:

* Collaborative workflows (Gitflow, CI/CD).

* Strict Separation of Concerns (SoC).

* Management of long-lived projects.

* Environmental parity (Dev/Staging/Prod).

### Dual-Path Learning Methodology
AkaStack uniquely offers two distinct virtualization approaches. This dual-path architecture is intentionally designed for pedagogical excellence:

* **Vagrant Approach (Low-Level Mastery):** Utilizes Shell provisioning scripts and Ansible. This path allows students to understand the "bare metal" of Linux administration, manual service orchestration, and configuration management. Mastering this level ensures the ability to operate in any legacy or highly customized environment.

* **Docker Approach (Modern Industry Standards):** Utilizes containerization and Docker Compose. This path aligns with current industry best practices for microservices, portability, and cloud-native deployment.

By mastering both, students bridge the gap between understanding how things work (infrastructure fundamentals) and how things are deployed (modern DevOps automation).

## What this box provides
AkaStack delivers a Full-Stack environment based on proven industry standards, capable of hosting any modern framework.

### Core stack (Framework Agnostic)
* Apache – Single HTTP entry point, SSL management, and Reverse Proxy.

* Backend Service – API server and business logic (compatible with PHP, Node.js, Python, Go, etc.).

* Frontend Service – Modern UI (compatible with React, Vue, Angular, Svelte, etc.).

* Relational Database – Structured data storage (MariaDB).

* NoSQL Database – Document-oriented data storage (MongoDB).

* Caching & Queuing – Cache management and background task queuing (Redis).

### Process management
* Supervisor – Supervision of background processes (queues, workers).

* PM2 – Runtime management for JavaScript/SSR services.

### Tooling & observability
* API Documentation – Test interface and entry-point documentation (Swagger UI).

* MailHog – Interception and testing of local email flows.

* Database Administration – Simplified data access (phpMyAdmin / Mongo Express).

* Quality & automation
* GitHub Actions CI – Automated validation on every commit.

* Static Analysis – Integrated linters and code analyzers.

* Versioning Tooling – Automated releases and CHANGELOG generation.

### Architecture philosophy
This box enforces non-negotiable engineering principles:

* One responsibility per service: Every component is isolated.

* No manual background processes: Every process must be supervised.

* Production Parity: No development shortcuts allowed to leak into production.

* Infrastructure separation: Application code and server configuration live in separate lifecycles.

## High-level flow:
```text
Browser
↓
Apache (reverse proxy)
├── (domain.tld) → Documentation & Infra status
├── www.(domain.tld) → Client Application (Frontend)
├── back.(domain.tld) → Client Application (Backend)
├── api.(domain.tld) → Business Logic (Backend API)
├── swagger.(domain.tld) → API documentation
├── *.(domain.tld)/phpmyadmin → MariaDb administration
├── mongo.(domain.tld) → NoSQL DB Management
├── mail.(domain.tld) → Email testing interface
```

## Repository responsibilities
This repository is the heart of orchestration. It does not contain business code, but the infrastructure intelligence:

* Vagrant / VirtualBox & Docker configuration.

* Automated provisioning scripts (Shell & Ansible).

* Service configuration (Apache, Redis, etc.).

* Operational documentation and onboarding guides.

Applications (Frontend & Backend) are integrated via dedicated repositories (typically as Git submodules), allowing for independent versioning and distinct CI pipelines.

## CI / Quality gates
Continuous Integration is enforced via GitHub Actions to guarantee stack stability:

* Static analysis of provisioning code and Ansible playbooks.

* Verification of submodule consistency.

* Service integration tests.

* Fail-fast feedback: No change is validated if it breaks the environment for the team or students.

## Intended audience
AkaStack is the preferred tool for:

* Our Students: To learn how to handle a complex stack from the ground up, moving from low-level scripts to high-level containerization.

* Technical Leads: To ensure consistency across all developer workstations.

* Organizations: Requiring total traceability and reproducibility of their environments.

## License
This project is distributed under the MIT License.

You are free to use, modify, and share it.