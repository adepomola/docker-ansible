# Critical Thinking Project 5 — Configuring Docker Containers with Ansible

**Infrastructure and Configuration Automation using Ansible to manage Docker-based services across Development, Staging, and Production environments.**

---

## 1. Project Overview

This project demonstrates Infrastructure as Code (IaC) principles by automating the installation, configuration, and lifecycle management of Docker containers with Ansible. The goal is to replace manual, error-prone Docker host setup and container operations with declarative, repeatable, and maintainable automation.

Docker provides consistent, isolated runtime environments for services. Ansible supplies the configuration management layer that ensures those environments are provisioned and maintained in a known desired state. Together they address configuration drift, environment inconsistency, and the operational overhead of managing multi-container deployments manually.

The solution separates environment-specific configuration (Development, Staging, Production) from reusable automation logic (Ansible roles). This separation improves maintainability, reduces the risk of accidentally targeting the wrong environment, and enables consistent application of best practices.

The implementation focuses on:

- Docker Engine installation and basic configuration
- Integration of Ansible with Docker via the `community.docker` collection
- Deployment of three core services: Nginx (web), MySQL (database), and Redis (caching)
- Environment-specific inventories and variables
- Playbook syntax validation and check-mode simulation
- Container monitoring and logging configuration
- A GitHub Actions workflow for automated validation
- Professional repository organization and documentation

The project deliberately distinguishes between what was **implemented**, **configured**, **validated**, **tested in check mode**, and what remains as a **future improvement**. No claim is made of successful remote production deployment unless supporting evidence exists.

---

## 2. Project Scenario

As a DevOps engineer, the objective is to automate the deployment and configuration of Docker containers using Ansible.

Manual Docker installation and ad-hoc container configuration introduce several real-world problems:

- Inconsistent Docker versions and configurations across hosts
- Configuration drift over time
- Human error when starting, stopping, or updating containers
- Difficulty reproducing the same environment in Development, Staging, and Production
- Lack of auditability and repeatability

This project addresses those problems by introducing:

- Ansible playbooks that declare the desired state of Docker and containers
- Reusable Ansible roles that encapsulate installation and service-specific logic
- Separate inventories for Development, Staging, and Production
- Group variables that isolate environment-specific settings
- The `community.docker` collection for native Docker resource management
- Syntax checking and check-mode validation before real changes are applied
- Basic monitoring and logging configuration
- A GitHub Actions workflow that automates validation of the playbooks

The resulting architecture prioritizes consistency, repeatability, maintainability, and clear separation of environment-specific configuration from shared automation code.

---

## 3. Project Objectives

1. Automate Docker Engine installation and basic configuration.
2. Integrate Ansible with Docker using the `community.docker` collection.
3. Deploy and manage an Nginx web server container.
4. Deploy and manage a MySQL database container.
5. Deploy and manage a Redis caching container.
6. Separate Development, Staging, and Production environments using distinct inventories and group variables.
7. Implement reusable Ansible roles for Docker installation and each service.
8. Apply environment-specific variables for container names, ports, image versions, and configuration.
9. Validate Ansible playbooks with syntax checking and check mode.
10. Demonstrate Docker monitoring procedures.
11. Configure Docker logging and log rotation.
12. Introduce a GitHub Actions workflow for automated playbook validation.
13. Document testing, validation results, and troubleshooting steps honestly.
14. Maintain a clean, professional GitHub repository structure.

---

## 4. Key Features

| Feature                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| Docker Automation        | Automates Docker Engine installation and basic host configuration           |
| Ansible                  | Declarative configuration and deployment automation                         |
| Nginx                    | Web server container managed via Ansible role                               |
| MySQL                    | Database container with environment-specific configuration                  |
| Redis                    | Caching container                                                           |
| Reusable Roles           | Docker installation, web, database, and Redis roles                         |
| Inventories              | Separate inventories for Development, Staging, and Production               |
| Environment Variables    | Group variables isolating ports, images, names, and settings per environment|
| Monitoring               | Container status and resource validation procedures                         |
| Logging                  | Docker logging driver and log rotation configuration                        |
| GitHub Actions           | CI workflow for syntax validation and collection installation               |
| Validation               | Syntax-check and check-mode testing of playbooks                            |

---

## 5. Architecture Overview

```mermaid
flowchart TD
    Developer[Developer] --> GitHub[GitHub Repository]
    GitHub --> GHA[GitHub Actions<br/>Syntax Validation]
    GitHub --> Controller[Ansible Controller]
    Controller --> Inv[Environment Inventory]
    Inv --> Host[Docker Host]
    Host --> Nginx[Nginx Container]
    Host --> MySQL[MySQL Container]
    Host --> Redis[Redis Container]

    subgraph Environments
        Dev[Development]
        Stg[Staging]
        Prod[Production]
    end
```

The architecture follows a clear flow:

1. Source code and automation live in a GitHub repository.
2. GitHub Actions performs automated validation (syntax checking and collection installation) on changes.
3. An Ansible controller targets the appropriate environment inventory.
4. The inventory selects the correct Docker host(s) and loads the corresponding group variables.
5. Reusable roles install Docker (if required) and manage the three containers.
6. Development, Staging, and Production remain isolated through separate inventories and variable files.

**Important distinction:** The current GitHub Actions workflow focuses on validation. It does not perform a full remote production deployment. Full end-to-end remote deployment remains a documented future improvement.

---

## 6. Technologies and Tools

| Technology / Tool              | Purpose                                                                 |
|--------------------------------|-------------------------------------------------------------------------|
| Ansible                        | Configuration management and orchestration                              |
| Docker                         | Container runtime                                                       |
| Docker SDK for Python          | Required by `community.docker` modules                                  |
| community.docker               | Ansible collection providing Docker modules (container, image, etc.)    |
| Nginx                          | Web server container                                                    |
| MySQL                          | Relational database container                                           |
| Redis                          | In-memory caching container                                             |
| Git / GitHub                   | Version control and repository hosting                                  |
| GitHub Actions                 | CI workflow for playbook validation                                     |
| YAML                           | Playbook, inventory, and variable definition language                   |
| Linux / Ubuntu                 | Target operating system for Docker hosts                                |

The `community.docker` collection supplies the modules used to manage images and containers declaratively. It is installed via `ansible-galaxy` and is a core dependency of the automation.

---

## 7. Prerequisites

The following must be present on the Ansible controller and target hosts (where applicable):

- Linux / Ubuntu environment
- Ansible (recent stable version)
- Docker Engine
- Python 3
- Docker SDK for Python (`docker` Python package)
- `community.docker` Ansible collection
- Git
- GitHub account
- SSH access to managed hosts (when targeting remote systems)

Verification commands (run on the controller):

```bash
ansible --version
docker --version
python3 --version
ansible-galaxy collection list | grep community.docker
```

Each command confirms the presence and version of a required component. The `community.docker` check verifies that the collection providing Docker modules is available.

---

## 8. Repository Structure

```
docker-ansible/
├── .github/
│   └── workflows/
│       └── ansible-deployment.yml
├── group_vars/
│   ├── development/
│   ├── staging/
│   └── production/
├── host_vars/
├── inventories/
│   ├── development/
│   │   └── hosts.yml
│   ├── staging/
│   │   └── hosts.yml
│   └── production/
│       └── hosts.yml
├── playbooks/
│   └── deploy-docker.yml
├── roles/
│   ├── docker_install/
│   ├── web_container/
│   ├── database_container/
│   └── redis_container/
├── screenshots/
├── ansible.cfg
└── README.md
```

**Purpose of major directories:**

- `.github/workflows/` — GitHub Actions CI definition
- `group_vars/` — Environment-specific variables loaded automatically by inventory group
- `inventories/` — Environment isolation (Development / Staging / Production)
- `playbooks/` — Entry-point playbooks that orchestrate roles
- `roles/` — Reusable, self-contained automation units
- `screenshots/` — Evidence used for documentation and mentor review
- `ansible.cfg` — Project-level Ansible configuration

Ansible roles follow the standard structure (tasks, handlers, defaults, vars, templates, etc.), promoting reuse and clear separation of concerns.

![Screenshot 01 — Project Structure](screenshots/01-project-structre.png)

---

## 9. Environment Architecture

| Environment   | Purpose                                      |
|---------------|----------------------------------------------|
| Development   | Initial testing, rapid iteration, validation |
| Staging       | Pre-production verification                  |
| Production    | Intended production target                   |

Separate inventories and group variable directories ensure that a playbook run targeting Development cannot accidentally affect Staging or Production. This is a fundamental safety practice in multi-environment automation.

---

## 10. Ansible Inventory Design

```
inventories/
├── development/
│   └── hosts.yml
├── staging/
│   └── hosts.yml
└── production/
    └── hosts.yml
```

Inventories define the hosts (or host groups) that Ansible will manage and associate them with variable groups. Using one inventory per environment is the recommended pattern for preventing cross-environment accidents.

![Screenshot 04 — Environment Inventories](screenshots/04-environment-inventories.png)

![Screenshot 19 — Production Inventory](screenshots/19-production-invenory.png)

![Screenshot 20 — Staging Inventory](screenshots/20-stagig-inventory.png)

![Screenshot 21 — All Environments](screenshots/21-all-environmets.png)

---

## 11. Environment-Specific Variables

Environment-specific variables allow the same roles to behave differently depending on the target environment. Typical variables include:

- Container names
- Image tags / versions
- Published ports
- Environment variables passed into containers
- Database credentials (placeholders only)
- Redis configuration
- Resource limits and restart policies

Example (safe placeholder values only):

```yaml
# group_vars/development/docker.yml (illustrative)
nginx_container_name: "nginx-dev"
nginx_image: "nginx:1.25"
nginx_port: 8080

mysql_container_name: "mysql-dev"
mysql_image: "mysql:8.0"
mysql_root_password: "{{ vault_mysql_root_password | default('changeme') }}"

redis_container_name: "redis-dev"
redis_image: "redis:7"
```

**Security note:** Real passwords, tokens, and private keys must never be committed. Production credentials should be supplied via Ansible Vault, GitHub Secrets, or an external secret manager.

![Screenshot 05 — Environment Variables](screenshots/05-environment-variables.png)

![Screenshot 11 — Development Docker Variables](screenshots/11-development-docker-vars.png)

---

## 12. Ansible Roles

Roles encapsulate related tasks, handlers, defaults, and templates. Using roles instead of a monolithic playbook improves:

- Reusability
- Readability
- Separation of responsibility
- Maintainability
- Testability

### Docker Installation Role (`docker_install`)

Responsible for ensuring Docker Engine is installed and the Docker service is running.

![Screenshot 06 — Docker Install Role](screenshots/06-docker-install-role.png)

### Web Container Role (`web_container`)

Manages the Nginx container (image pull, container creation/update, port mapping, restart policy).

![Screenshot 07 — Web Container Role](screenshots/07-web-contaier-role.png)

### Database Container Role (`database_container`)

Manages the MySQL container, including environment variables and volume considerations.

![Screenshot 08 — Database Container Role](screenshots/08-database-container-role.png)

### Redis Container Role (`redis_container`)

Manages the Redis caching container.

![Screenshot 09 — Redis Container Role](screenshots/09-redis-container-role.png)

### Role Task Organization

![Screenshot 17 — Role Task Files](screenshots/17-role-task-files.png)

Roles improve reuse, separation of responsibility, readability, and maintainability ([Ansible Roles Documentation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)).

---

## 13. Docker Installation and Configuration

The `docker_install` role ensures Docker Engine is present and the service is active. After role execution, verification is performed with:

```bash
docker --version
docker ps
docker info
```

Successful verification confirms that the Docker client can communicate with the Docker daemon and that the engine is operational.

![Screenshot 02 — Docker Installation Verification](screenshots/02-docker-installation-verification.png)

---

## 14. Ansible Docker Collection

The `community.docker` collection provides the modules used to manage Docker resources declaratively (`docker_container`, `docker_image`, etc.).

Installation / verification:

```bash
ansible-galaxy collection install community.docker
ansible-galaxy collection list | grep community.docker
```

![Screenshot 03 — Ansible Docker Collection](screenshots/03-ansible-docker-collection.png)

The collection is required for reliable, idempotent management of Docker containers and images from Ansible ([community.docker on GitHub](https://github.com/ansible-collections/community.docker)).

---

## 15. Web Container Deployment

The `web_container` role manages an Nginx container. Typical configuration includes:

- Official Nginx image
- Explicit container name
- Port mapping
- Restart policy
- Desired state (`started` / `present`)

The role uses `community.docker` modules to pull the image (if required) and ensure the container matches the declared configuration.

![Screenshot 07 — Web Container Role](screenshots/07-web-contaier-role.png)

---

## 16. Database Container Deployment

The `database_container` role manages a MySQL container. Configuration covers:

- Official MySQL image
- Environment variables (including credentials — handled securely)
- Port exposure
- Restart policy
- Consideration for persistent volumes

**Important:** Production credentials must never be stored in plain text in the repository. Ansible Vault or external secret management is required for real deployments.

![Screenshot 08 — Database Container Role](screenshots/08-database-container-role.png)

---

## 17. Redis Container Deployment

The `redis_container` role deploys Redis as the caching layer. Configuration is kept intentionally simple and environment-aware (container name, image tag, exposed port, restart policy).

![Screenshot 09 — Redis Container Role](screenshots/09-redis-container-role.png)

---

## 18. Main Ansible Playbook

The main playbook (`playbooks/deploy-docker.yml`) orchestrates the roles in a controlled order:

1. `docker_install` (ensure Docker is present)
2. `web_container`
3. `database_container`
4. `redis_container`

This ordering guarantees that the container runtime is ready before any container is managed.

![Screenshot 10 — Main Docker Playbook](screenshots/10-main-docker-playbook.png)

![Screenshot 18 — Main Playbook Role Orchestration](screenshots/18-main-playbooks-role.png)

---

## 19. Development Environment

Development is the primary environment used for iterative testing and validation. All initial syntax checks, check-mode runs, and monitoring procedures were performed against the Development inventory.

![Screenshot 11 — Development Docker Variables](screenshots/11-development-docker-vars.png)

![Screenshot 12 — Development Playbook Validation](screenshots/12-development-playbook-validation.png)

---

## 20. Staging Environment

Staging represents a pre-production environment. It uses its own inventory and group variables so that configuration differences (ports, resource limits, image tags, etc.) can be tested before any production change.

![Screenshot 20 — Staging Inventory](screenshots/20-stagig-inventory.png)

---

## 21. Production Environment

Production uses a dedicated inventory and group variables. The same roles are applied, but with production-appropriate settings. Full automated remote deployment to Production is treated as a future improvement; the current focus is correct configuration and validation.

![Screenshot 19 — Production Inventory](screenshots/19-production-invenory.png)

---

## 22. Playbook Validation

### Syntax Check

```bash
ansible-playbook playbooks/deploy-docker.yml \
  -i inventories/development/hosts.yml \
  --syntax-check
```

Syntax checking verifies that the playbook and all referenced files can be parsed correctly. No changes are applied to any host.

### Check Mode (Dry Run)

```bash
ansible-playbook playbooks/deploy-docker.yml \
  -i inventories/development/hosts.yml \
  --check
```

Check mode simulates supported changes rather than applying them. It is useful for detecting missing variables, incorrect module arguments, and other issues before a real run ([Ansible Check Mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)).

![Screenshot 12 — Development Playbook Validation](screenshots/12-development-playbook-validation.png)

---

## 23. Docker Deployment Validation

Validation focuses on confirming that the playbooks are syntactically correct, that required variables are present, and that the Docker host can be queried. Where a full `ansible-playbook` run (without `--check`) was not completed successfully due to privilege, variable, or connectivity issues, those outcomes are recorded under Troubleshooting rather than presented as successful deployments.

![Screenshot 13 — Docker Deployment Validation](screenshots/13-docker-deployment-validation.png)

---

## 24. Monitoring

Basic Docker monitoring procedures used in the project:

```bash
docker ps
docker ps -a
docker images
docker info
docker stats --no-stream
```

| Command                  | Purpose                                      |
|--------------------------|----------------------------------------------|
| `docker ps`              | Lists running containers                     |
| `docker ps -a`           | Lists all containers (including stopped)     |
| `docker images`          | Lists available images                       |
| `docker info`            | Shows Docker daemon information              |
| `docker stats --no-stream` | Snapshot of container resource usage       |

If no containers were running at the time of capture, the screenshots demonstrate the monitoring procedure rather than successful long-running production containers.

![Screenshot 14 — Docker Monitoring Validation](screenshots/14-docker-monitoring-validation.png)

---

## 25. Logging

Docker logging and log rotation are configured to prevent uncontrolled log growth, reduce disk consumption, and improve operational maintainability. Typical settings include a logging driver (usually `json-file`) together with `max-size` and `max-file` options.

![Screenshot 15 — Docker Logging Configuration](screenshots/15-docker-logging-configuration.png)

---

## 26. GitHub Actions / CI/CD

The GitHub Actions workflow (`.github/workflows/ansible-deployment.yml`) automates validation of the Ansible content. Typical steps include:

- Repository checkout
- Installation of Ansible
- Installation of the `community.docker` collection
- Syntax validation of the main playbook

**Current scope:** The workflow performs syntax and configuration validation. It does **not** perform a full remote deployment to Staging or Production. Extending the workflow to include authenticated remote deployment, environment protection rules, and approval gates is a future improvement.

![Screenshot 16 — GitHub Actions Workflow](screenshots/16-github-actions-workflow.png)

---

## 27. Error Handling and Troubleshooting

| Problem                        | Cause                                      | Resolution                                                                 |
|--------------------------------|--------------------------------------------|----------------------------------------------------------------------------|
| Docker permission error        | User lacks required privileges             | Add user to `docker` group or configure appropriate become privileges      |
| sudo password required         | Privilege escalation needs authentication  | Configure secure become methods (e.g., become_password via Vault or prompt)|
| Undefined variable             | Variable not loaded or incorrectly named   | Verify group_vars, defaults, and variable names                            |
| Docker SDK error               | Python Docker SDK missing/incompatible     | Install/verify `docker` Python package                                     |
| Playbook not found             | Incorrect path                             | Verify repository structure and command paths                              |
| GitHub authentication failure  | Invalid/expired credential or permissions  | Re-authenticate securely; use GitHub Secrets                               |
| Workflow failure               | YAML or configuration issue                | Validate workflow syntax and inspect Actions logs                          |

All credentials, tokens, and private keys were kept out of the repository and documentation.

---

## 28. Testing and Validation

| Test | Command | Expected Result |
|------|---------|-----------------|
| 1. Docker installation | `docker --version` | Version information displayed |
| 2. Docker service | `docker info` | Daemon information returned without error |
| 3. Ansible connectivity | `ansible docker_hosts -i inventories/development/hosts.yml -m ping` | Successful ping response |
| 4. Playbook syntax | `ansible-playbook playbooks/deploy-docker.yml -i inventories/development/hosts.yml --syntax-check` | `playbook: playbooks/deploy-docker.yml` with no errors |
| 5. Check mode | `ansible-playbook playbooks/deploy-docker.yml -i inventories/development/hosts.yml --check` | Simulated changes reported; no real changes applied |
| 6. Container validation | `docker ps` / `docker ps -a` | Container status visible (or empty list if none running) |

These tests confirm that the automation is syntactically correct and that the Docker host is reachable and queryable.

---

## 29. Security Considerations

- Never commit passwords, API keys, GitHub Personal Access Tokens, or SSH private keys.
- Use GitHub Secrets for any credentials required by CI/CD.
- Use Ansible Vault for sensitive variables in playbooks and group_vars.
- Apply the principle of least privilege for both Ansible become users and Docker socket access.
- Restrict production credentials to the Production environment only.
- Avoid displaying any credentials in screenshots.
- Rotate any credential that may have been exposed during development.
- Prefer environment-specific permissions and network isolation where possible.

No real secrets appear in this repository or in this README.

---

## 30. Project Requirements Mapping

| Requirement                  | Implementation                          | Evidence                          |
|------------------------------|-----------------------------------------|-----------------------------------|
| GitHub Repository            | Git repository structure                | Screenshot 01                     |
| Docker Installation          | Docker setup/verification               | Screenshot 02                     |
| Ansible Docker Collection    | community.docker                        | Screenshot 03                     |
| Environment Configuration    | Inventories / group_vars                | Screenshots 04, 05                |
| Docker Role                  | docker_install role                     | Screenshot 06                     |
| Web Container                | web_container role                      | Screenshot 07                     |
| Database Container           | database_container role                 | Screenshot 08                     |
| Redis Container              | redis_container role                    | Screenshot 09                     |
| Main Playbook                | deploy-docker.yml                       | Screenshot 10                     |
| Development Variables        | Development configuration               | Screenshot 11                     |
| Playbook Validation          | Development validation                  | Screenshot 12                     |
| Deployment Validation        | Docker deployment validation            | Screenshot 13                     |
| Monitoring                   | Docker monitoring                       | Screenshot 14                     |
| Logging                      | Docker logging                          | Screenshot 15                     |
| CI/CD                        | GitHub Actions                          | Screenshot 16                     |
| Role Tasks                   | Role task files                         | Screenshot 17                     |
| Role Orchestration           | Main playbook roles                     | Screenshot 18                     |
| Production                   | Production inventory                    | Screenshot 19                     |
| Staging                      | Staging inventory                       | Screenshot 20                     |
| Multi-environment setup      | All environments                        | Screenshot 21                     |

---

## 31. Screenshot Evidence

### Screenshot 01 — Project Structure
![Screenshot 01](screenshots/01-project-structre.png)

Shows the overall repository layout, including inventories, roles, playbooks, group_vars, and the GitHub Actions workflow directory. Demonstrates professional organization of an Ansible project.

### Screenshot 02 — Docker Installation Verification
![Screenshot 02](screenshots/02-docker-installation-verification.png)

Confirms that Docker Engine is installed and the client can communicate with the daemon (`docker --version`, `docker info`, etc.).

### Screenshot 03 — Ansible Docker Collection
![Screenshot 03](screenshots/03-ansible-docker-collection.png)

Verifies that the `community.docker` collection is installed and available to Ansible.

### Screenshot 04 — Environment Inventories
![Screenshot 04](screenshots/04-environment-inventories.png)

Displays the separate inventory directories for Development, Staging, and Production.

### Screenshot 05 — Environment Variables
![Screenshot 05](screenshots/05-environment-variables.png)

Shows environment-specific variable files used to customize container behaviour per environment.

### Screenshot 06 — Docker Install Role
![Screenshot 06](screenshots/06-docker-install-role.png)

Illustrates the structure and tasks of the reusable `docker_install` role.

### Screenshot 07 — Web Container Role
![Screenshot 07](screenshots/07-web-contaier-role.png)

Shows the Nginx / web container role responsible for image and container management.

### Screenshot 08 — Database Container Role
![Screenshot 08](screenshots/08-database-container-role.png)

Documents the MySQL / database container role.

### Screenshot 09 — Redis Container Role
![Screenshot 09](screenshots/09-redis-container-role.png)

Documents the Redis caching container role.

### Screenshot 10 — Main Docker Playbook
![Screenshot 10](screenshots/10-main-docker-playbook.png)

Shows the main playbook that orchestrates the four roles.

### Screenshot 11 — Development Docker Variables
![Screenshot 11](screenshots/11-development-docker-vars.png)

Displays Development-specific variable values used during validation.

### Screenshot 12 — Development Playbook Validation
![Screenshot 12](screenshots/12-development-playbook-validation.png)

Evidence of syntax-check / validation runs against the Development inventory.

### Screenshot 13 — Docker Deployment Validation
![Screenshot 13](screenshots/13-docker-deployment-validation.png)

Captures deployment-related validation steps. Distinguished from a guaranteed successful production deployment.

### Screenshot 14 — Docker Monitoring Validation
![Screenshot 14](screenshots/14-docker-monitoring-validation.png)

Shows the monitoring commands (`docker ps`, `docker stats`, etc.) used to inspect container state.

### Screenshot 15 — Docker Logging Configuration
![Screenshot 15](screenshots/15-docker-logging-configuration.png)

Documents logging driver and log-rotation settings applied in the project.

### Screenshot 16 — GitHub Actions Workflow
![Screenshot 16](screenshots/16-github-actions-workflow.png)

Shows the CI workflow definition that performs automated syntax validation.

### Screenshot 17 — Role Task Files
![Screenshot 17](screenshots/17-role-task-files.png)

Illustrates the internal task organization of the reusable roles.

### Screenshot 18 — Main Playbook Role Orchestration
![Screenshot 18](screenshots/18-main-playbooks-role.png)

Shows how the main playbook includes and orders the roles.

### Screenshot 19 — Production Inventory
![Screenshot 19](screenshots/19-production-invenory.png)

Displays the Production inventory definition.

### Screenshot 20 — Staging Inventory
![Screenshot 20](screenshots/20-stagig-inventory.png)

Displays the Staging inventory definition.

### Screenshot 21 — All Environments
![Screenshot 21](screenshots/21-all-environmets.png)

Provides an overview of the complete multi-environment structure.

---

## 32. References

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible Collections](https://docs.ansible.com/ansible/latest/collections_guide/index.html)
- [community.docker Collection](https://docs.ansible.com/ansible/latest/collections/community/docker/index.html)
- [community.docker on GitHub](https://github.com/ansible-collections/community.docker)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Documentation](https://docs.github.com/)

---

## 33. Lessons Learned

This project reinforced several core DevOps practices:

- **Infrastructure / configuration automation** removes repetitive manual work and reduces human error.
- **Idempotent automation** allows the same playbook to be run repeatedly with predictable results.
- **Role-based architecture** improves readability, reuse, and long-term maintainability.
- **Environment separation** (inventories + group_vars) is essential for safety in multi-stage pipelines.
- **Container management** with Ansible provides a consistent interface across hosts.
- **Validation before mutation** (syntax-check + check mode) catches many classes of error early.
- **Monitoring and logging** are operational necessities, not afterthoughts.
- **CI integration** (even at the validation level) catches regressions quickly.
- **Security hygiene** (no secrets in Git, least privilege, Vault/Secrets) must be applied from the start.
- **Clear documentation** is itself a deliverable; a mentor or future engineer should be able to understand the system without reverse-engineering it.

---

## 34. Future Improvements

The following items are explicitly **not** claimed as completed:

1. Fully automated remote deployment from GitHub Actions to Staging and Production.
2. GitHub Environment protection rules and required reviewers for Production.
3. Storage of all credentials in GitHub Secrets and Ansible Vault.
4. Container health checks and readiness probes.
5. Automated integration / smoke tests after deployment.
6. Centralized logging (e.g., ELK, Loki, or cloud logging).
7. Metrics and alerting with Prometheus + Grafana (or equivalent).
8. Automated rollback strategies.
9. Optional adoption of Docker Compose or a higher-level orchestrator where appropriate.
10. Deployment approval gates and change windows for Production.

---

## 35. Conclusion

This project successfully designed and implemented a professional Ansible-driven framework for managing Docker containers across multiple environments. Reusable roles handle Docker installation and the lifecycle of Nginx, MySQL, and Redis containers. Environment isolation is achieved through dedicated inventories and group variables. Playbook correctness is validated with syntax checking and check mode. Monitoring and logging procedures are documented, and a GitHub Actions workflow provides automated validation.

The work demonstrates practical understanding of configuration management, container automation, environment separation, CI validation, operational concerns (monitoring/logging), troubleshooting, and security hygiene. Remaining work — particularly full remote deployment automation, secret management hardening, and advanced observability — is clearly identified as future improvement rather than completed functionality.

The resulting repository and documentation are suitable for mentor review and form a solid foundation for further DevOps automation.

---
