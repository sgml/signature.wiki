## Lessons
```
[nodejs.anti_patterns]

[nodejs.anti_patterns.installing_dev_dependencies_in_production]
description = "Dev dependencies included in production image"
impact = "Bloats image, exposes unnecessary tools"

[nodejs.anti_patterns.rebuilding_node_modules_every_build]
description = "Reinstalls dependencies after copying full source"
impact = "Breaks layer caching, slows builds"

[nodejs.anti_patterns.running_as_root]
description = "Container runs with root privileges"
impact = "Security risk, violates least privilege"

[nodejs.anti_patterns.using_latest_tag]
description = "Unpinned Node.js version"
impact = "Unpredictable builds, upstream breakage"

[nodejs.anti_patterns.not_using_multistage_builds]
description = "Single-stage Dockerfile includes build artifacts"
impact = "Larger image, reduced audit clarity"

[nodejs.anti_patterns.daemon_over_http]
description = "Docker daemon exposed via plain HTTP (e.g., tcp://host:2375)"
impact = "Unauthenticated root access, critical security risk"

---

[nodejs.design_theorems]

[nodejs.design_theorems.layering_theorem]
philosophy = "Layering should reflect dependency volatility"
principle = "Stable layers precede volatile ones for cache reuse"

[nodejs.design_theorems.privilege_boundary]
philosophy = "Containers must operate within least privilege"
principle = "Execution context must be explicitly bounded"

[nodejs.design_theorems.environmental_separation]
philosophy = "Configuration must be externalized"
principle = "Behavioral variance driven by declarative inputs"

[nodejs.design_theorems.build_composition]
philosophy = "Build stages reflect semantic roles"
principle = "Separate artifact generation from runtime execution"

[nodejs.design_theorems.health_visibility]
philosophy = "Health must be externally observable"
principle = "Use explicit probes for readiness/liveness"

---

[postgresql.anti_patterns]

[postgresql.anti_patterns.persist_data_in_container]
description = "Data stored inside ephemeral container"
impact = "Data loss on container removal"

[postgresql.anti_patterns.hardcoded_credentials]
description = "Secrets embedded in Dockerfile or Compose"
impact = "Credential leakage, poor secret hygiene"

[postgresql.anti_patterns.no_performance_tuning]
description = "Default settings used in production"
impact = "Suboptimal throughput and memory usage"

[postgresql.anti_patterns.using_latest_tag]
description = "Unpinned Postgres version"
impact = "Upstream changes break reproducibility"

[postgresql.anti_patterns.exposing_port_publicly]
description = "Port 5432 exposed to internet"
impact = "Remote attack surface for database access"

---

[postgresql.design_theorems]

[postgresql.design_theorems.persistence_boundary]
philosophy = "Data lifecycle must be decoupled from container lifecycle"
principle = "Use external volumes for stateful services"

[postgresql.design_theorems.credential_abstraction]
philosophy = "Secrets must be abstracted from image logic"
principle = "Inject credentials ephemerally and securely"

[postgresql.design_theorems.version_stability]
philosophy = "Versioning must be explicit and immutable"
principle = "Pin versions for reproducibility and upgrade control"

[postgresql.design_theorems.bootstrap_contract]
philosophy = "Initialization must be declarative and idempotent"
principle = "Provision schema/users via entrypoint contracts"

[postgresql.design_theorems.operational_visibility]
philosophy = "Service readiness must be externally verifiable"
principle = "Use protocol-native health signaling"
````

## Directory Structure
```
project-name/
├── Dockerfile
├── docker-compose.yml
├── .envrc
├── services/
│   ├── api/
│   │   ├── .envrc
│   │   ├── package.json
│   │   └── src/
│   └── worker/
│       ├── .envrc
│       ├── package.json
│       └── src/
```

## Generic Dockerfile
```
# Base image is expected to be set via .envrc
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

# Set working directory
ARG SERVICE_PATH
WORKDIR /app

# Optional: copy manifest files first for caching
COPY ${SERVICE_PATH}/. ./

# Optional: install dependencies if defined
ARG INSTALL_CMD
RUN if [ -n "$INSTALL_CMD" ]; then eval "$INSTALL_CMD"; fi

# Optional: expose port if defined
ARG EXPOSE_PORT
EXPOSE ${EXPOSE_PORT:-3000}

# Optional: define healthcheck if provided
ARG HEALTHCHECK_CMD
HEALTHCHECK CMD ${HEALTHCHECK_CMD:-true}

# Default entrypoint
ARG START_CMD
CMD ["sh", "-c", "${START_CMD}"]
```

## docker-compose.yaml Structure
```
version: '3.8'
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        SERVICE_PATH: ${SERVICE_PATH}
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/mydb
    depends_on:
      - db

  worker:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        SERVICE_PATH: ${SERVICE_PATH}
    environment:
      QUEUE_URL: amqp://rabbitmq

  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb

volumes:
  pgdata:
```

### Dockerization Time Estimate for Multi-Service GitHub Repos

| Phase                      | Description                                                                 | Estimated Time |
|---------------------------|------------------------------------------------------------------------------|----------------|
| Repo Analysis             | Review structure, dependencies, and runtime contracts for each repo         | 1-2 hours      |
| Dockerfile Creation       | Write shared or service-specific Dockerfiles                                 | 2-3 hours      |
| Compose Orchestration     | Create docker-compose.yml with service wiring, volumes, ports, env vars      | 1-2 hours      |
| .envrc Integration        | Add scoped .envrc files to declare build context and runtime overlays        | 1 hour         |
| Volume and Secrets Setup  | Configure Postgres persistence, credentials, and init scripts                | 1-2 hours      |
| Healthchecks and Probes   | Add readiness/liveness checks for web and microservice                       | 1 hour         |
| Build and Debug           | Run builds, fix dependency/context issues, verify inter-service connectivity | 2-3 hours      |
| CI/CD Hooks (Optional)    | Add GitHub Actions or pipeline triggers for build/test/deploy                | 2-4 hours      |

#### Total Estimated Time:
- Minimum: approximately 9 hours
- Typical: approximately 12 hours
- Maximum: approximately 16 hours

#### Modifiers:
- Add time for missing entrypoints, hardcoded secrets, or refactoring
- Reduce time with shared Dockerfile, .envrc overlays, and clean repo discipline


## Public vs Private Docker

| Feature Area             | Public Docker Account                          | Private Docker Account                          |
|--------------------------|--------------------------------------------------|--------------------------------------------------|
| [SEC] Image Visibility    | All images are publicly accessible              | Images restricted to authorized users            |
| [SEN] Sensitive Builds    | Risk of exposing secrets and debug tools        | Safe storage for proprietary or experimental images |
| [LIM] Pull Rate Limits    | 50–100 pulls/hour (anonymous/logged-in)         | Unlimited pulls for CI/CD agents                 |
| [HYG] CI/CD Hygiene       | No access control; anyone can pull              | Role-based access for build/test/deploy agents   |
| [AUD] Audit Provenance    | No changelog lineage enforcement                | Enforce versioning and symbolic overlays         |
| [BLD] Build Automation    | Limited or no build minutes                     | Paid plans include Docker Build Cloud minutes    |
| [COL] Team Collaboration  | No shared namespace or RBAC                     | Org-level access control and visibility          |
| [ISO] Artifact Isolation  | All builds visible to public                    | Isolate staging, QA, and production images       |
| [CMP] Compliance Support  | Not suitable for regulated environments         | Supports SOC 2, HIPAA, GDPR workflows            |

---

### TLDR  
Public accounts are suitable for open-source projects but pose risks for sensitive or regulated deployments.

## CI Comparison
| Name | Documentation URL | Docker Image URL | Underlying Programming Language | Ease of Docker-over-SSH |
|------|-------------------|------------------|---------------------------------|--------------------------|
| CircleCI | https://circleci.com/docs/ | https://hub.docker.com/u/circleci | Clojure (backend), Go (orbs and CLI), Ruby (legacy components) | Moderate: requires self-hosted runner and SSH key management |
| Jenkins | https://www.jenkins.io/doc/ | https://hub.docker.com/_/jenkins | Java | High: Jenkins integrates naturally with SSH agents |
| Buildbot | https://docs.buildbot.net/ | https://hub.docker.com/r/buildbot/buildbot-master | Python | Moderate–High: worker model pairs well with SSH routing |

## Localhost vs CI

<table border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th>CircleCI<br><small>(.circleci/config.yml)</small></th>
      <th>GitLab CI<br><small>(.gitlab-ci.yml)</small></th>
      <th>GitHub Actions<br><small>(.github/workflows/main.yml)</small></th>
      <th>Docker Compose<br><small>(docker-compose.yml)</small></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><pre>
version: 2.1
jobs:
  build:
    docker:
      - image: cimg/python:3.10
    steps:
      - checkout
      - run:
          name: Diagnostics
          command: |
            echo "User: $(whoami)"
            echo "CPU: $(nproc)"
            echo "Memory:"
            free -h
            env | grep CIRCLE
      </pre></td>
      <td><pre>
stages:
  - build
build-job:
  image: python:3.10
  script:
    - echo "User: $(whoami)"
    - echo "CPU: $(nproc)"
    - echo "Memory:"
    - free -h
    - env | grep CI
      </pre></td>
      <td><pre>
name: CI Diagnostics
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Diagnostics
        run: |
          echo "User: $(whoami)"
          echo "CPU: $(nproc)"
          echo "Memory:"
          free -h
          env | grep GITHUB
      </pre></td>
      <td><pre>
version: '3.8'
services:
  diagnostics:
    image: python:3.10
    entrypoint: /bin/bash
    command: >
      -c "echo 'User: $(whoami)' &&
          echo 'CPU: $(nproc)' &&
          echo 'Memory:' &&
          free -h &&
          env | grep DOCKER"
      </pre></td>
    </tr>
  </tbody>
</table>

## Docker Ontology
* https://learn.microsoft.com/en-us/dotnet/architecture/microservices/container-docker-introduction/docker-terminology
* https://docs.docker.com/reference/glossary/
* https://manpages.ubuntu.com/manpages/xenial/man5/Dockerfile.5.html

## Docker Architecture
### Image Layers


```
codex_title: Dual Python Layer Overlay for Reproducible Build/Runtime Separation

docker_keyword_glossary:
  FROM:
    description: Declares the base image for a build stage.
    compliance_affordance: Surfaces interpreter lineage and upstream provenance.

  WORKDIR:
    description: Sets the working directory for subsequent instructions.
    compliance_affordance: Prevents inherited state and enforces reproducible context.

  COPY:
    description: Transfers files from source to destination within the image.
    compliance_affordance: Ensures explicit file lineage and metadata traceability.

  RUN:
    description: Executes shell commands during image build.
    compliance_affordance: Enables reproducible transformations and audit-friendly scripting.

  ENTRYPOINT:
    description: Defines the default executable for the container.
    compliance_affordance: Locks execution path and prevents ambiguous runtime behavior.

  --from:
    description: References artifacts from a named build stage.
    compliance_affordance: Enables multi-stage builds and isolates dependency lineage.

infrastructure_codex:
  dockerfile_lineage:
    stages:
      - name: build
        base_image: python:3.10-slim
        purpose: compile artifacts and export dependency manifests
        interpreter:
          version: 3.10
          source: official Docker image
        working_directory: /app
        pyproject_path: /app/pyproject.toml
        commands:
          - WORKDIR /app
          - COPY pyproject.toml poetry.lock ./
          - RUN pip install poetry
          - RUN poetry export --without-hashes --with=dev --format=requirements.txt > /tmp/requirements.txt
        compliance_affordances:
          - reproducible dependency export
          - isolated build environment
          - audit-friendly manifest generation
          - surfaced project metadata lineage

      - name: runtime
        base_image: python:3.10-slim
        purpose: execute application with compiled Python 3.13
        interpreter:
          version: 3.13
          source: compiled from https://www.python.org/ftp/python/3.13.0/Python-3.13.0.tgz
          install_path: /opt/python3.13
        working_directory: /app
        pyproject_path: /app/pyproject.toml
        commands:
          - WORKDIR /app
          - COPY --from=build /tmp/requirements.txt /app/
          - COPY pyproject.toml poetry.lock ./
          - RUN /opt/python3.13/bin/python3.13 -m pip install -r requirements.txt
          - ENTRYPOINT ["/opt/python3.13/bin/python3.13", "main.py"]
        compliance_affordances:
          - explicit interpreter provenance
          - runtime isolation
          - reproducible execution path
          - mirrored project metadata for runtime introspection

  symbolic_hygiene:
    - codex title surfaced for lineage and traceability
    - pyproject.toml path surfaced in both layers for reproducibility
    - WORKDIR reset across stages to avoid inherited state
    - ENTRYPOINT explicitly defined to prevent ambiguous execution
    - interpreter lineage and project metadata surfaced for audit and drift detection

  reproducibility_guarantees:
    - dual-version compatibility
    - pinned Poetry version
    - checksum validation of exported requirements
    - mirrored project metadata across build/runtime boundaries

```

## Lifecycle
```
-- Table: baz — Canonical State Enumeration
CREATE TABLE baz (
    state_code TEXT PRIMARY KEY,         -- e.g., 'created', 'running', 'exited'
    description TEXT NOT NULL,
    is_terminal BOOLEAN DEFAULT 0
);

-- Table: bar — State Transition Ledger (Epoch Timestamp as Primary Key)
CREATE TABLE bar (
    transition_time INTEGER PRIMARY KEY, -- Unix epoch timestamp (seconds or ms)
    container_id TEXT NOT NULL,          -- Foreign key to foo.container_id
    from_state TEXT,                     -- Nullable for initial state
    to_state TEXT NOT NULL,              -- Must exist in baz.state_code
    actor TEXT,                          -- Who/what initiated the transition
    FOREIGN KEY (to_state) REFERENCES baz(state_code)
);

-- Table: foo — Current Container State
CREATE TABLE foo (
    container_id TEXT PRIMARY KEY,
    current_state TEXT NOT NULL,
    last_updated INTEGER DEFAULT (strftime('%s','now')), -- Unix epoch
    FOREIGN KEY (current_state) REFERENCES baz(state_code)
);
```

## Config
### Dockerfile as the Model
```
# Dockerfile
ARG APP_PORT=3000
ENV APP_PORT=${APP_PORT}
```
### Docker Compose as the View
```
# docker-compose.yml
services:
  web:
    build:
      context: .
      args:
        APP_PORT: ${APP_PORT}
    environment:
      - APP_PORT=${APP_PORT}
    env_file:
      - .env
```

### CLI as the Controller
```
# Runtime
docker run --env APP_PORT=3000 myimage
docker inspect container_id | jq '.Config.Env'
```

## Bad Defaults
```
  resource_limitations:
    cpu:
      description: "Containers share CPU with the host unless limited via --cpus or --cpu-shares"
      impact:
        - "High CPU usage by containers can starve host processes"
        - "Performance degradation under load without limits"
    ram:
      description: "Containers use host memory unless constrained via --memory"
      impact:
        - "Memory overcommitment can lead to OOM kills"
        - "No swap usage unless explicitly configured"
    disk_space:
      description: "Images, containers, volumes, and logs consume disk space"
      impact:
        - "Docker can fill up /var/lib/docker rapidly"
        - "No automatic cleanup unless using pruning or log rotation"
      mitigation:
        - "Use 'docker system prune' regularly"
        - "Configure log driver with size limits"
        - "Monitor disk usage with 'docker system df'"

  security_tips:
    - "Restrict SSH access to trusted IPs via firewall"
    - "Use SSH keys, not passwords"
    - "Ensure 'foo' has limited sudo access if needed"
```

### Risks and Mitigations
```
  unsafe_defaults_and_limitations:
    username/password:
      description: It's root/root
      issue: Say no more
      mitigation: rootless
      cannot be disabled: false

    docker_socket:
      description: "/var/run/docker.sock grants root-level access to the host"
      issue: "Mounting this socket into containers allows full control of Docker daemon"
      mitigation: "Avoid mounting the socket; use SSH-based access or rootless Docker"
      cannot_be_disabled: true

    default_networking:
      description: "Containers are attached to the default 'bridge' network (docker0)"
      issue: "All containers can communicate freely unless isolated"
      mitigation: "Use custom user-defined bridge networks with subnet and firewall rules"
      cannot_be disabled: true

    privileged_mode:
      description: "--privileged flag disables most container isolation"
      issue: "Grants access to host devices and kernel capabilities"
      mitigation: "Avoid using privileged containers unless absolutely necessary"
      cannot_be_disabled: true

    default_user:
      description: "Containers run as root by default"
      issue: "Increases risk of privilege escalation and host compromise"
      mitigation: "Set USER in Dockerfile or use -u flag during runtime"
      cannot_be_disabled: true

    insecure_registry:
      description: "Docker allows pushing/pulling from insecure registries if configured"
      issue: "Unencrypted traffic and potential MITM attacks"
      mitigation: "Use TLS-secured registries; avoid 'insecure-registries' unless isolated"
      cannot_be_disabled: false

    image trust:
      description: "Docker does not verify image signatures by default"
      issue: "Images may be tampered with or come from untrusted sources"
      mitigation: "Use Docker Content Trust (DCT) and signed images"
      cannot_be_disabled: false

    resource overcommit:
      description: "Containers can consume unlimited CPU/RAM unless constrained"
      issue: "Can starve host or other containers"
      mitigation: "Use --memory, --cpus, and cgroups"
      cannot_be_disabled: true

    logging:
      description: "Default logging driver ('json-file') can grow unbounded"
      issue: "Can fill disk space rapidly"
      mitigation: "Configure log rotation or use alternative drivers like 'syslog'"
      cannot_be_disabled: false

    kernel sharing:
      description: "Containers share the host kernel"
      issue: "Kernel vulnerabilities affect all containers"
      mitigation: "Keep host OS and kernel patched; consider rootless mode"
      cannot_be_disabled: true
```

## SSH
```
docker_ssh_only_setup:
  prerequisites:
    - "Docker installed on remote host"
    - "SSH access with user 'foo' in the 'docker' group"
    - "SSH key-based authentication configured"
    - "No TLS, TCP, or UNIX socket exposure"

  dockerd_configuration:
    method: "Default dockerd setup (no special flags needed)"
    notes:
      - "Do not expose TCP via --host=tcp://..."
      - "Do not modify daemon.json for TLS or socket changes"
      - "Ensure dockerd is running and accessible to 'foo' via SSH"
    confirm_running_over_ssh:
      command: "ssh foo@127.0.0.1 'pgrep dockerd && echo dockerd is running'"
      expected_output: "PID of dockerd process and confirmation message"

  docker_cli_context:
    create_context:
      command: >
        docker context create \
          --docker "host=ssh://foo@127.0.0.1" \
          local-ssh
    use_context:
      command: "docker context use local-ssh"
    verify_connection:
      command: "docker info"
    confirm_tls_disabled:
      command: "echo $DOCKER_TLS_VERIFY"
      expected_output: "Empty string (TLS is disabled)"
    notes:
      - "This sets up Docker CLI to communicate over SSH"
      - "No need to expose or bind to /var/run/docker.sock"

  ssh_config:
    path: "~/.ssh/config"
    entry:
      Host 127.0.0.1
      User foo
      IdentityFile ~/.ssh/id_rsa
      ControlMaster auto
      ControlPath ~/.ssh/control-%C
      ControlPersist yes
```
## HTTP Only
### Server Port

Set the port to 2375 explicitly:

    dockerd -H unix:///var/run/docker.sock -H tcp://127.0.0.1:2375

OR Link-Local:
99
    dockerd -H tcp://169.254.1.1:2375

### Client Port

Set the environment variable:

    export DOCKER_HOST=tcp://127.0.0.1:2375

OR Link-local:

   export DOCKER_HOST=tcp://169.254.1.1:2375

then run:

    docker

## TLS

Set TLS but skip verification:

    DOCKER_TLS_VERIFY=0

OR:

    docker --tlsverify=false -H tcp://127.0.0.1:2376 info

### Unset TLS in a RDBMS

| Database   | How to Unset TLS                                                                 |
|------------|-----------------------------------------------------------------------------------|
| PostgreSQL | Set `ssl = off` in `postgresql.conf` and use `host` (not `hostssl`) in `pg_hba.conf` |
| MariaDB    | Remove or comment out `ssl_cert`, `ssl_key`, and `ssl_ca` in `my.cnf`             |
| Oracle     | Remove `TCPS` entries from `sqlnet.ora` and `listener.ora`; set `SSL_CLIENT_AUTHENTICATION = FALSE` |
| MySQL      | Remove `ssl-ca`, `ssl-cert`, and `ssl-key` from `my.cnf`; set `tls-version=''`    |

### Unset HTTPS

>error during connect: Get "https://127.0.0.1:2375/v1.51/info": http: server gave HTTP response to HTTPS client

Unset the following:

    unset DOCKER_TLS_VERIFY
    unset DOCKER_CERT_PATH

## SSH

Use SSH instead of TCP

    export DOCKER_HOST="ssh://user@127.0.0.1"
    
OR setup an alias:

    alias docker='ssh user@127.0.0.1 sudo docker'

## Startup

Redirect stdout and stderr to dockerd.log and start as a background process:

    dockerd &> ~/dockerd.log &

Verify:
    
    docker info

### Link-Local Limitations
* https://github.com/docker/compose/issues/9659
* https://github.com/moby/moby/pull/23415
* https://github.com/docker/for-win/issues/458

# Interactive Build 

Run the build:
    
    docker run

[Each of the lines](https://stackoverflow.com/questions/63096214/how-to-set-breakpoint-in-dockerfile-itself) that says ---> 0123456789ab with a hex ID has a valid image ID. So from here you can

    docker run --rm -it 12ebbdc1e72d sh

which will give you an interactive shell on the partial image resulting from the first RUN command.

## Runtime IP Verification
* https://stackoverflow.com/questions/22944631/how-to-get-the-ip-address-of-the-docker-host-from-inside-a-docker-container
* https://learn.microsoft.com/en-us/answers/questions/1486708/hyper-v-virtual-switch-vms-unable-to-obtain-ip-add

## Network Congestion
* https://www.usenix.org/legacy/publications/library/proceedings/usenix02/tech/freenix/full_papers/sarolahti/sarolahti_html/index.html
* https://github.com/kubernetes/kubernetes/issues/111820
* https://github.com/containers/podman/issues/22146
* https://github.com/etcd-io/etcd/issues/18052
* https://www.reddit.com/r/Ubiquiti/comments/1hf8mn9/disney_seems_to_be_blocked_by_udm_pro/

# Golang Docker API
```
docker_golang_api_advantages:
  - programmatic_control:
      description: >
        The Go API allows developers to programmatically interact with Docker, enabling
        seamless automation and integration into applications. This provides more flexibility
        than manually executing Docker CLI commands.
      url: https://pkg.go.dev/github.com/docker/docker/client
  - fine_grained_control:
      description: >
        The Go API provides low-level control over Docker objects (e.g., containers, images,
        networks, volumes), allowing detailed customization of workflows.
      url: https://docs.docker.com/engine/api/
  - error_handling:
      description: >
        With the Go API, developers can implement robust and precise error handling directly in
        their applications, unlike parsing CLI error messages.
      url: https://pkg.go.dev/github.com/docker/docker/client#Client
  - integration_with_go_apps:
      description: >
        The Go API seamlessly integrates with Go applications, eliminating the need to
        invoke external processes or parse CLI output.
      url: https://pkg.go.dev/github.com/docker/docker/client
  - asynchronous_operations:
      description: >
        The Go API supports non-blocking, asynchronous operations for tasks such as
        container creation, which can improve efficiency in complex workflows.
      url: https://docs.docker.com/engine/api/v1.41/
  - custom_tooling:
      description: >
        Developers can create custom tools tailored to specific use cases using the API,
        such as deployment pipelines, monitoring tools, and container orchestration systems.
      url: https://pkg.go.dev/github.com/docker/docker
  - access_to_events:
      description: >
        The Go API enables subscribing to Docker events, such as container start/stop or
        image pull completion, which allows for real-time event-driven workflows.
      url: https://docs.docker.com/engine/api/v1.41/#tag/System/operation/SystemEvents
  - cross_platform_compatibility:
      description: >
        Applications built with the Go API can interact with Docker on any platform
        (Linux, macOS, Windows), ensuring consistent behavior across environments.
      url: https://pkg.go.dev/github.com/docker/docker
  - reduced_overhead:
      description: >
        By using the Go API, developers avoid spawning new processes to execute CLI commands,
        reducing latency and improving performance.
      url: https://pkg.go.dev/github.com/docker/docker
  - version_compatibility:
      description: >
        The Go API allows specifying the Docker API version to ensure compatibility
        with specific Docker Engine versions, providing greater control over behavior.
      url: https://docs.docker.com/engine/api/version-history/
```

# Cookbook
<pre>
# Status
systemctl status docker.service

# Stop
ps axf | grep docker | grep -v grep | awk '{print "kill -9 " $1}' | sudo sh
systemctl stop docker

# Start
systemctl start docker

# The Bad Parts
* https://dagster.io/blog/fast-deploys-with-pex-and-docker

# Verify Certificate Chain
openssl verify -CAfile RootCert.pem -untrusted Intermediate.pem UserCert.pem

# Verify Self-Signed Certificate
openssl verify -CAfile test.crt test.crt
</pre>

# QA
Error guessing is a testing technique that leverages the tester’s experience, intuition, and knowledge of the system to predict where defects might occur. Here's a general methodology:

* Leverage Experience: Testers use their past experience with similar applications or common error patterns to guess where errors might occur in the current application.

* Understand the System: Testers need a good understanding of the system, its context, and its users. This knowledge can help them predict what might go wrong.

* Identify Risky Areas: Certain parts of an application might be more prone to errors. These could be complex features, areas where new changes have been made, or parts of the application that have had issues in the past.

* Design Test Cases: Based on their guesses, testers design and execute test cases specifically to expose potential errors.

* Learn and Adapt: As testers find defects, they learn more about the system’s behavior and can refine their error guessing strategy.

# Daemon
* https://docs.docker.com/reference/cli/dockerd/
* https://docs.docker.com/engine/reference/commandline/dockerd/
* https://docs.docker.com/config/daemon/remote-access/
* 
https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
* https://dl.dod.cyber.mil/wp-content/uploads/devsecops/pdf/Final_DevSecOps_Enterprise_Container_Hardening_Guide_1.2.pdf

# Engine
* https://docs.docker.com/engine/network/
* https://www.docker.com/blog/how-docker-desktop-networking-works-under-the-hood/
* https://docs.docker.com/security/faqs/networking-and-vms/

# Mutual TLS
* https://github.com/Hakky54/mutual-tls-ssl
* https://github.com/disyam/postgres-mtls
* https://github.com/containerd/containerd/discussions/5790

# Client
* https://docs.docker.com/reference/dockerfile/#run---mount
* https://docs.docker.com/engine/reference/commandline/cli/
* https://docs.docker.com/desktop/networking/#use-cases-and-workarounds

# Troubleshooting
* https://venilnoronha.io/a-step-by-step-guide-to-mtls-in-go
* https://docs.docker.com/engine/install/troubleshoot/
* https://docs.docker.com/config/daemon/troubleshoot/
* https://docs.docker.com/storage/troubleshooting_volume_errors/
* https://docs.docker.com/compose/environment-variables/env-file/
* https://docs.docker.com/get-started/docker_cheatsheet.pdf

# Five W's
* https://www.freecodecamp.org/news/7-cases-when-not-to-use-docker/
* https://news.ycombinator.com/item?id=26934953
* https://www.reddit.com/r/docker/comments/tv7sqs/whats_the_point_of_containerizing_a_development/
* https://accesto.com/blog/when-to-use-and-when-not-to-use-docker/
* https://www.howtogeek.com/devops/when-not-to-use-docker-cases-where-containers-dont-help/

# Internals
* https://www.codementor.io/blog/docker-technology-5x1kilcbow
* https://www.linkedin.com/pulse/container-internals-deep-dive-nived-velayudhan/
* https://www.linkedin.com/pulse/docker-tales-isolation-shipment-tldr-m%C3%A1rio-j%C3%BAnior/
* https://www.linkedin.com/pulse/docker-tales-isolation-shipment-tldr-m%C3%A1rio-j%C3%BAnior/

# Optimized Images
* Nginx: https://hub.docker.com/r/openbridge/nginx
* Drupal: https://hub.docker.com/_/drupal
* Wordpress: https://hub.docker.com/_/wordpress

## Commands
### Exec

<pre>
docker exec -it postgres-localhost bash
psql -U postgres
CREATE DATABASE mytestdb;
</pre>

### Volume Mappings
<pre>
docker volume create --name my_dag_log_volume --opt type=none --opt device=$PWD/airflow/logs --opt o=bind
</pre>
<pre>
    volumes:
      - my_dag_log_volume:/usr/local/airflow/logs
volumes:
  my_dag_log_volume:
</pre>

## State
### Stateless Components of Docker

| Component                  | Description                                                                 | MVC Stack Example                                                                 |
|---------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Docker CLI (`docker`)     | Stateless command-line interface; does not store persistent data            | Developer uses CLI to launch containers for MVC stack                            |
| Container runtime         | Containers are ephemeral unless volumes are used                            | Stateless frontend container (e.g., React + Nginx) serving static assets         |
| Docker images             | Immutable and read-only; do not change once built                           | Prebuilt image of MVC frontend or API layer                                      |
| Docker networks (default) | Stateless unless custom rules or persistent IPs are configured              | Default bridge network connecting MVC containers temporarily                     |
| Logs (json-file driver)   | Ephemeral unless rotated or exported                                        | Frontend container logs discarded after restart                                  |
| Docker context (SSH)      | Stateless transport layer; no persistent connection state                   | SSH context used to deploy MVC stack remotely                                    |

### Stateful Components of Docker

| Component                  | Description                                                                 | MVC Stack Example                                                                 |
|---------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Volumes                   | Persist data across container restarts; used for databases, uploads, etc.   | PostgreSQL volume storing user accounts and session data                         |
| Bind mounts               | Link container paths to host filesystem; state depends on host files        | Mounting config files or uploaded media for MVC backend                          |
| Docker daemon (`dockerd`) | Maintains metadata about containers, images, volumes, and networks          | Tracks running MVC containers and their volumes                                  |
| Container state           | Includes running/stopped status, resource usage, and logs                   | MVC backend container with persistent state and logs                             |
| Docker Compose files      | Define multi-container stateful applications with persistent volumes        | Compose file defining frontend, backend, and database services                   |
| Docker registry           | Stores and serves images; stateful by nature                                | Private registry hosting custom MVC stack images                                 |
| Overlay networks          | Maintain state across nodes for service discovery and routing               | Swarm overlay network for distributed MVC stack deployment                       |
| Docker Desktop            | Includes persistent VM and configuration state                              | Local development of full MVC stack using Docker Desktop                         |

### Semi-Stateful Components of Docker

| Component                  | Description                                                                 | MVC Stack Example                                                                 |
|---------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Build cache               | Stores intermediate layers to speed up rebuilds                             | Cached layers from building MVC backend with Node.js                             |
| Image layers              | Reused across containers; not persistent per container but shared globally  | Shared base image for frontend and backend (e.g., Node or Python base)           |
| Docker context metadata   | Stores context definitions locally but not on the remote host               | Local context for deploying MVC stack to staging or production                   |
| Container logs (rotated)  | Persist temporarily depending on log driver and rotation settings           | Rotated logs from MVC backend container                                          |
| Network aliases           | Persist only while containers are running                                   | Temporary alias for frontend to reach backend via service name                   |
| BuildKit session          | Retains temporary state during multi-stage builds                           | Multi-stage Dockerfile for building and packaging MVC frontend assets            |

## Concepts
https://docs.docker.com/glossary/

https://dockerbook.com/TheDockerBook_sample.pdf

https://docs.docker.com/compose/release-notes/

https://docs.docker.com/compose/gettingstarted/

https://vsupalov.com/docker-arg-env-variable-guide/

https://www.techrepublic.com/article/what-is-the-difference-between-dockerfile-and-docker-compose-yml-files/

## YAML

https://github.com/compose-spec/compose-spec/blob/main/spec.md

https://docs.docker.com/config/containers/live-restore/

https://docs.docker.com/compose/compose-file/

https://github.com/docker-library/postgres/issues/581

## Debugging

https://www.joyfulbikeshedding.com/blog/2019-08-27-debugging-docker-builds.html

https://medium.com/@betz.mark/ten-tips-for-debugging-docker-containers-cde4da841a1d

https://rasa.com/docs/rasa-x/installation-and-setup/docker-compose-manual/

## Directives
https://design.jboss.org/redhatdeveloper/marketing/docker_cheatsheet/cheatsheet/images/docker_cheatsheet_r3v2.pdf

https://duo.com/decipher/docker-bug-allows-root-access-to-host-file-system

## Environment Variables

https://docs.docker.com/compose/environment-variables/

https://www.quora.com/Is-there-a-way-to-change-environment-variables-from-outside-a-Docker-container-If-we-have-a-server-already-running-is-there-a-clever-technique-we-can-use-to-change-the-environment-variables-without-rebuilding-the

https://code.visualstudio.com/docs/remote/containers-advanced

https://docs.docker.com/compose/reference/envvars/


## User/Group Permissions

https://docs.docker.com/engine/install/linux-postinstall/

https://dev.to/acro5piano/specifying-user-and-group-in-docker-i2e

https://stackoverflow.com/questions/40462189/docker-compose-set-user-and-group-on-mounted-volume

https://code.visualstudio.com/docs/containers/python-user-rights

https://medium.com/@nielssj/docker-volumes-and-file-system-permissions-772c1aee23ca

https://stackoverflow.com/questions/52754149/operation-of-the-mkdir-command-with-dockerfile/52754409

https://github.com/moby/moby/issues/20920

https://stackoverflow.com/questions/52737690/how-to-copy-a-directory-over-the-docker-cp

## Race Conditions

https://labouardy.com/preventing-race-conditions-in-docker/

https://github.com/moby/moby/issues/26768

https://github.com/moby/moby/issues/38064

https://www.digitalocean.com/community/tutorials/how-to-debug-and-fix-common-docker-issues

https://www.digitalocean.com/community/questions/how-to-fix-docker-got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket


## Wordpress

https://devtidbits.com/2019/11/02/customise-wordpress-on-docker/

## Postgres

https://github.com/Radu-Raicea/Dockerized-Flask/wiki/[Docker]-Access-the-PostgreSQL-command-line-terminal-through-Docker

https://stackoverflow.com/questions/26598738/how-to-create-user-database-in-script-for-docker-postgres

https://davejansen.com/how-to-set-up-and-use-postgres-using-docker/

https://markheath.net/post/exploring-postgresql-with-docker

https://medium.com/better-programming/connect-from-local-machine-to-postgresql-docker-container-f785f00461a7

https://medium.com/coderbunker/rapid-api-development-tutorial-with-docker-postgresql-postgraphile-e387c1c73dd8

https://hackernoon.com/dont-install-postgres-docker-pull-postgres-bee20e200198

https://medium.com/@mikaelino/querying-a-database-with-graphql-and-dataloader-an-introduction-in-go-d8d2609bc635

https://medium.com/@harshityadav95/postgresql-in-windows-subsystem-for-linux-wsl-6dc751ac1ff3

https://medium.com/@stephanedmonson/solution-for-connecting-postgresql-via-wsl-windows-subsystem-for-linux-ubuntu18-c79940fa5742

## Docker Engine API

https://docs-stage.docker.com/engine/api/v1.24/

https://docs.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/configure-docker-daemon

https://jackiechen.org/2015/04/20/understanding-docker-directory-structure/

## Compose

https://docs.docker.com/compose/compose-file/compose-file-v2/

https://gist.github.com/eliashussary/379e44a99e2389bd6a8ea6a23c2d5af8

https://bobcares.com/blog/docker-change-container-configuration/

https://linuxhint.com/run_postgresql_docker_compose/

https://stackoverflow.com/questions/44198512/howto-pass-postgres-user-env-variable-when-using-docker-compose-yml-for-docker


## Inspect
https://www.mankier.com/1/docker-inspect

## Debian

https://discuss.circleci.com/search?q=debian%20order%3Alatest

https://wiki.debian.org/nftables

https://lwn.net/Articles/676831/

## Network
https://docs.docker.com/network/

https://stackoverflow.com/questions/36454955/docker-and-netstat-netstat-is-not-showing-ports-exposed-by-docker-containers

https://docs.docker.com/v17.09/engine/userguide/networking/configure-dns/

https://forums.docker.com/t/docker-pull-not-using-correct-dns-server-when-private-registry-on-vpn/11117

## Clustering

https://www.godaddy.com/engineering/2018/05/02/kubernetes-introduction-for-developers/

https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-kubernetes/#beyond-kubernetes

## File/Directory/Volume Bind Mounts
* https://stackoverflow.com/questions/49950326/how-to-create-docker-volume-device-host-path
* https://github.com/docker/compose/issues/4675
* https://github.com/docker/compose/issues/3715
* https://github.com/docker/compose/issues/3270
* https://docs.docker.com/storage/bind-mounts/
* https://stackoverflow.com/questions/55366386/docker-compose-volume-type-bind-vs-volume
* https://github.com/moby/moby/issues/13121
* https://stackoverflow.com/questions/57630545/bind-mount-a-single-file-with-docker-compose
* https://github.com/moby/moby/issues/15793
* https://blog.morizyun.com/infra/docker-volume.html
* https://arothuis.nl/posts/one-off-docker-images/
* https://stackoverflow.com/questions/42248198/how-to-mount-a-single-file-in-a-volume
* https://stackoverflow.com/questions/23439126/how-to-mount-a-host-directory-in-a-docker-container
* https://stackoverflow.com/questions/49950326/how-to-create-docker-volume-device-host-path
* https://medium.com/@loomchild/backup-restore-docker-named-volumes-350397b8e362
* https://docs.oracle.com/cd/E37670_01/E75728/html/section_x54_32w_gp.html
* https://denibertovic.com/posts/handling-permissions-with-docker-volumes/
* https://maximorlov.com/docker-compose-syntax-volume-or-bind-mount/
* https://www.phase2technology.com/blog/bending-your

## X11
* https://nelkinda.com/blog/xeyes-in-docker/

## Containers
https://docs.docker.com/config/containers/live-restore/

## Startup/Shutdown
https://docs.docker.com/config/daemon/systemd/

https://coreos.com/os/docs/latest/customizing-docker.html

http://www.softpanorama.org/Commercial_linuxes/Startup_and_shutdown/systemd.shtml

http://www.softpanorama.org/Commercial_linuxes/RHEL/index.shtml

https://www.slideshare.net/SreenivasMakam/docker-networking-common-issues-and-troubleshooting-techniques

https://docker-py.readthedocs.io/en/stable/volumes.html

https://docs.docker.com/storage/volumes/

## Daemon
https://docs.docker.com/config/daemon/

https://docs.docker.com/engine/security/https/

https://www.bennadel.com/blog/3419-from-noob-to-docker-on-digitalocean-with-nginx-node-js-datadog-logs-dogstatsd-and-letsencrypt-ssl-certificates.htm

https://www.linkedin.com/pulse/use-apache-ssllets-encrypt-docker-leon-sczepansky/

https://docs.docker.com/engine/reference/commandline/dockerd/

http://dockerlabs.collabnix.com/beginners/components/daemon/

https://support.coreos.com/hc/en-us/articles/115002311127-Debugging-docker-daemon-Issues

https://github.com/docker/cli/issues/2104

https://serverfault.com/questions/681571/docker-exposed-ports-accessible-from-outside-iptables-rules-ignored

## Compile from Source(s)

* https://ma.ttias.be/how-to-compile-and-install-php-extensions-from-source/
* https://localwp.com/community/t/how-do-i-compile-additional-php-extensions/2272
* https://www.sitepoint.com/install-php-extensions-source/

### Gotchas
>One issue that occurs semi-regularly for LtU is that bot attacks - often just from overly aggressive crawlers - can cause the database container to run out of resources and crash. In that case, Kubernetes usually restarts the container and everything recovers automatically within a few minutes.

>This process worked well for a few years, but at some point, it stopped working seamlessly. Even after manual attempts to recover, there would still be an intermittent but frequent symptom where it seemed like the app was still trying to reach the old crashed container, or something like that. I spent a bit of time looking at it, but soon decided it would be easier to switch to a new cluster than debug that years-old setup.

## Git Commit in a Docker Container
<pre>

# Once you're in the container, you can install git.
apt-get update
apt-get install -y git

# Configure your Git user (replace with your own name and email).
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"

# Clone your repository (replace with your repository's URL).
git clone https://github.com/username/repository.git

# Navigate into your repository.
cd repository

# Make changes to your files here.

# Stage and commit your changes.
git add .
git commit -m "Your commit message"

# Push your changes (replace 'main' with your branch name if different).
git push origin main
</pre>

## Environment Variables
<pre>
{
  "DOCKER_CERT_PATH": "Path to the directory containing Docker TLS certificates (e.g., ca.pem, cert.pem, key.pem). Used for secure communication with the Docker daemon.",
  "DOCKER_HOST": "Specifies the address of the Docker daemon (e.g., tcp://localhost:2376). Determines where Docker CLI communicates with the Docker engine.",
  "DOCKER_TLS_VERIFY": "Set to '1' to enable TLS verification for secure communication with the Docker daemon. If unset or set to '0', TLS verification is disabled.",
  "DOCKER_API_VERSION": "Specifies the version of the Docker API to use. For compatibility, it's recommended to set this explicitly.",
  "DOCKER_BUILDKIT": "Enables BuildKit, an advanced build subsystem for Docker. Set to '1' to enable BuildKit features during image builds.",
  "DOCKER_REGISTRY": "Specifies the default registry to use for pulling images. Useful when working with private registries.",
  "DOCKER_USERNAME": "Username for authentication when pushing or pulling images from a registry.",
  "DOCKER_PASSWORD": "Password for authentication when pushing or pulling images from a registry.",
  "DOCKER_IMAGE_TAG": "Default tag to use when pulling or pushing images. If not specified, 'latest' is assumed.",
  "DOCKER_NETWORK": "Specifies the default network mode for containers (e.g., 'bridge', 'host', 'none').",
  "DOCKER_LOG_DRIVER": "Sets the default logging driver for containers (e.g., 'json-file', 'syslog', 'journald').",
  "DOCKER_STORAGE_DRIVER": "Specifies the storage driver for managing container filesystems (e.g., 'overlay2', 'aufs', 'zfs')."
}
</pre>

<pre>
{
  "options": {
    "-inform": "DER|PEM|NET",
    "-outform": "DER|PEM|NET",
    "-in": "filename",
    "-out": "filename",
    "-md2|-md5|-sha1|-mdc2": "digest to use",
    "-engine": "id",
    "-text": "prints out the certificate in text form",
    "-certopt": "customizes the output format used with -text"
  },
  "descriptions": {
    "-inform": "Specifies the input format (DER, PEM, or NET)",
    "-outform": "Specifies the output format (DER, PEM, or NET)",
    "-in": "Input filename to read a certificate from",
    "-out": "Output filename to write to",
    "-md2|-md5|-sha1|-mdc2": "Digest options for signing or display",
    "-engine": "Specifies an engine by its unique id",
    "-text": "Displays full certificate details",
    "-certopt": "Customizes the output format used with -text"
  }
}
</pre>

<pre>
+---------------------+
|                     |
|   Kubernetes API    |
|                     |
+---------------------+
          |
          v
+---------------------+
|                     |
|   Kubelet (Windows) |
|                     |
+---------------------+
          |
          v
+---------------------+
|                     |
|   Containerd        |
|                     |
+---------------------+
          |
          v
+---------------------+
|                     |
|   Windows Host OS   |
|                     |
+---------------------+
          |
          v
+---------------------+
|                     |
|   Windows Containers|
|                     |
+---------------------+
</pre>

## MTLS
```
package main

import (
    "crypto/rand"
    "crypto/rsa"
    "crypto/x509"
    "crypto/x509/pkix"
    "encoding/pem"
    "math/big"
    "os"
    "time"
)

func generateCert() {
    // Generate a private key
    priv, _ := rsa.GenerateKey(rand.Reader, 2048)

    // Create a certificate template
    template := x509.Certificate{
        SerialNumber: big.NewInt(1),
        Subject: pkix.Name{
            Organization: []string{"My Organization"},
        },
        NotBefore: time.Now(),
        NotAfter:  time.Now().Add(365 * 24 * time.Hour),
        KeyUsage:  x509.KeyUsageKeyEncipherment | x509.KeyUsageDigitalSignature,
        ExtKeyUsage: []x509.ExtKeyUsage{
            x509.ExtKeyUsageServerAuth,
            x509.ExtKeyUsageClientAuth,
        },
        BasicConstraintsValid: true,
    }

    // Create a self-signed certificate
    certDER, _ := x509.CreateCertificate(rand.Reader, &template, &template, &priv.PublicKey, priv)

    // Save the certificate and key to files
    certOut, _ := os.Create("cert.pem")
    pem.Encode(certOut, &pem.Block{Type: "CERTIFICATE", Bytes: certDER})
    certOut.Close()

    keyOut, _ := os.Create("key.pem")
    pem.Encode(keyOut, &pem.Block{Type: "RSA PRIVATE KEY", Bytes: x509.MarshalPKCS1PrivateKey(priv)})
    keyOut.Close()
}

func main() {
    generateCert()
}
```

### Postgresql.conf
```
ssl = on
ssl_cert_file = 'cert.pem'
ssl_key_file = 'key.pem'
```

## Docker SDKs by Language (One per Language)

### Go
- https://github.com/docker/docker

### Python
- https://github.com/docker/docker-py

### PHP
- https://github.com/docker-php/docker-php

### .NET
- https://github.com/microsoft/Docker.DotNet

### Java
- https://github.com/docker-java/docker-java

### JavaScript / Node.js
- https://github.com/apocas/dockerode

### Ruby
- https://github.com/swipely/docker-api

## Lifecycle

### Client
```
CREATED
  ├── docker start
  │     └── RUNNING
  │           ├── docker pause
  │           │     └── PAUSED
  │           │           └── docker unpause
  │           │                 └── RUNNING
  │           └── docker stop
  │                 └── STOPPED
  │                       └── docker rm
  │                             └── REMOVED
  └── docker rm
        └── REMOVED
```

### Server
```
CREATED
  ├── POST /containers/start
  │     └── RUNNING
  │           ├── POST /containers/pause
  │           │     └── PAUSED
  │           │           └── POST /containers/unpause
  │           │                 └── RUNNING
  │           └── POST /containers/stop
  │                 └── STOPPED
  │                       └── DELETE /containers/{id}
  │                             └── REMOVED
  └── DELETE /containers/{id}
        └── REMOVED
```

## Windows, MacoOS, Linux Specific Differences
```
dockerd_platform_differences:
  Linux:
    virtualization: "None (runs natively)"
    socket_path: "/var/run/docker.sock"
    cgroups: "Fully supported"
    namespaces: "Fully supported"
    storage_path: "/var/lib/docker"
    root_modes:
      rootful:
        description: "Daemon runs as root with full system access"
        pros: ["High performance", "Unrestricted port binding", "Full feature support"]
        cons: ["Higher security risk if daemon is compromised"]
      rootless:
        description: "Daemon and containers run in user space without root privileges"
        pros: ["Improved security", "No root access required"]
        cons: ["Cannot bind to ports <1024", "Slight performance overhead"]
        components: ["slirp4netns", "fuse-overlayfs", "newuidmap/newgidmap"]
    notes:
      - "No Docker Desktop required"
      - "Best platform for rootless mode"

  macOS:
    virtualization: "Docker Desktop VM (HyperKit or Apple Virtualization)"
    socket_path: "Emulated inside VM"
    cgroups: "Not exposed to host"
    namespaces: "Limited via VM"
    storage_path: "Inside VM (not host-accessible)"
    root_modes:
      rootful:
        description: "Daemon runs as root inside VM"
        notes: ["No native rootless mode on host", "Security depends on VM isolation"]
    special_terms:
      - "moby: internal Linux VM"
      - "vpnkit: legacy networking layer"
      - "DOCKER_DEFAULT_PLATFORM: env var to force architecture"
    notes:
      - "Requires Docker Desktop"
      - "Rootless mode not supported natively"

  Windows:
    virtualization: "Docker Desktop VM (WSL2 or Hyper-V)"
    socket_path: "Emulated inside WSL2 VM"
    cgroups: "Not exposed to host"
    namespaces: "Limited via WSL2"
    storage_path: "Inside WSL2 VM"
    root_modes:
      rootful:
        description: "Daemon runs as root inside WSL2 VM"
        notes: ["No native rootless mode on host", "Security depends on WSL2 isolation"]
    special_terms:
      - "docker-desktop: WSL2 distro"
      - "docker-desktop-data: WSL2 volume"
      - "com.docker.service: privileged helper"
    notes:
      - "Requires Docker Desktop"
      - "Rootless mode not supported natively"
```

## Monitoring
```
monitoring_pipeline:
  platform: "Amazon EC2 (Linux)"
  container_runtime: "Docker"
  alert_channels:
    - "Amazon SES (Simple Email Service)"
  schedule: "cron or systemd timer"

disk_monitoring:
  method: "Shell script using docker CLI"
  metrics:
    - "docker system df"
    - "docker volume ls --filter dangling=true"
    - "docker info | grep 'Space Available'"
  thresholds:
    data_space: "e.g., < 1GB"
    metadata_space: "e.g., < 500MB"
  actions:
    - "Log warning"
    - "Send alert via SES"
  script:
    path: "/opt/docker-monitor/disk_check.sh"
    log: "/var/log/docker-monitor/disk_check.log"

network_monitoring:
  method: "netstat or ss + docker inspect"
  checks:
    - "Detect exposed ports using docker inspect"
    - "Check if ports are reachable externally"
    - "Validate EC2 security group rules"
  thresholds:
    unexpected_ports: "e.g., ports not in allowlist"
    unreachable_ports: "e.g., mapped but not responding"
  actions:
    - "Log warning"
    - "Send alert via SES"
  script:
    path: "/opt/docker-monitor/port_check.sh"
    log: "/var/log/docker-monitor/port_check.log"

email_alerts:
  service: "Amazon SES"
  setup:
    - "Verify sender email/domain"
    - "Configure IAM role with SES send permissions"
  method: "Send email via AWS CLI or boto3"
  content:
    subject: "Docker Alert: Volume or Port Issue on EC2"
    body: "Include timestamp, instance ID, and warning details"
  script:
    path: "/opt/docker-monitor/send_alert.py"
    log: "/var/log/docker-monitor/email_alert.log"

scheduling:
  method: "cron or systemd timer"
  frequency: "e.g., every 15 minutes"
  config:
    cron_file: "/etc/cron.d/docker-monitor"
    systemd_timer: "/etc/systemd/system/docker-monitor.timer"
    systemd_service: "/etc/systemd/system/docker-monitor.service"
```

## Wordpress Dockerization
### Downgrade from ELB
```
wordpress_plugin_overlays:
  autoscaling:
    setup: external
    cost: AWS EC2 ASG (variable, ~$0.025/hr per instance + CloudWatch)
    instructions: |
      Use EC2 Auto Scaling Groups or Kubernetes HPA.
      - Define MinSize and MaxSize
      - Attach CloudWatch alarms for CPUUtilization
      - Ensure WordPress is stateless or uses shared storage
    replaces:
      aws:autoscaling:asg:
        MinSize: '.minSize'
        MaxSize: '4'
      aws:autoscaling:trigger:
        MeasureName: 'CPUUtilization'
        UpperThreshold: '60'
        LowerThreshold: '20'

  deployment:
    setup: manual
    cost: Free (using Git + WP-CLI + CI/CD)
    instructions: |
      Use Git hooks or CI/CD pipelines to deploy themes/plugins.
      - Clone repo into wp-content
      - Use `wp plugin activate` or `wp theme activate`
      - Script health checks and batch logic externally
    replaces:
      aws:elasticbeanstalk:command:
        DeploymentPolicy: 'Rolling'
        BatchSizeType: 'Fixed'
        BatchSize: '1'
        IgnoreHealthCheck: 'true'
      aws:autoscaling:updatepolicy:rollingupdate:
        RollingUpdateEnabled: true

  ssh_restriction:
    setup: EC2-level
    cost: Free (included in EC2/VPC provisioning)
    instructions: |
      Configure Security Groups:
      - Allow TCP port 22 only from trusted IPs
      - Use AWS Console or Terraform
    replaces:
      aws:autoscaling:launchconfiguration:
        SSHSourceRestriction: tcp, 22, 22, 0.0.0.0/0

  environment_variables:
    plugin: WP Config File Editor
    cost: Free
    notes: |
      Injects env vars via wp-config.php; manual or scripted.
    replaces:
      aws:elasticbeanstalk:application:environment:
        CIRCLE_BRANCH: '.circleBranch'

  php_configuration:
    plugin: WP Performance Score Booster
    cost: Free
    notes: |
      Adjusts PHP settings via .htaccess or ini overrides.
    replaces:
      aws:elasticbeanstalk:container:php:phpini:
        display_errors: 'Off'
      files:
        "/etc/php.d/04uploadsize.ini":
          content: upload_max_filesize=1000M
      container_commands:
        00change_php_post_max_size:
          command: sed -i '/post_max_size = /c\post_max_size = 1000M' /etc/php.d/aws.ini

  proxy_server:
    plugin: Nginx Helper
    cost: Free
    notes: |
      Manages cache purging and rewrite rules; requires Nginx backend.
    replaces:
      aws:elasticbeanstalk:environment:proxy:
        ProxyServer: 'nginx'

  monitoring:
    plugin: Query Monitor
    cost: Free
    notes: |
      Tracks performance, queries, hooks; no CloudWatch integration.
    replaces:
      aws:elasticbeanstalk:monitoring:
        Automatically Terminate Unhealthy Instances: 'false'
      aws:elasticbeanstalk:healthreporting:system:
        SystemType: 'enhanced'

  ssl_listener:
    setup: manual
    cost: Free (via Let's Encrypt); AWS ACM ~$0 (included with ELB)
    instructions: |
      Use Let's Encrypt or AWS ACM:
      - Provision SSL certs
      - Configure HTTPS in Nginx/Apache
      - Redirect HTTP to HTTPS
    replaces:
      aws:elb:listener:443:
        ListenerProtocol: 'HTTPS'
        SSLCertificateId: '.certificateArn'

  shared_storage:
    setup: manual
    cost: S3 storage (~$0.023/GB/month) + AWS bandwidth
    instructions: |
      Replace EFS with S3:
      - Use WP Offload Media (manual install)
      - Configure AWS credentials and bucket
      - Set upload path in wp-config.php
    replaces:
      Resources:
        FileSystem:
          Type: AWS::EFS::FileSystem
        MountTargetA:
          Type: AWS::EFS::MountTarget
        MountTargetB:
          Type: AWS::EFS::MountTarget

  datadog_php_fpm:
    setup: server-level
    cost: Datadog Agent (~$15–$23/month per host)
    instructions: |
      Install Datadog Agent:
      - Configure PHP-FPM with env vars
      - Restart php-fpm
      - Validate metrics in Datadog dashboard
    replaces:
      container_commands:
        04add_datadog_service_name:
          command: echo "env[DD_SERVICE] = community-site" >> /etc/php-fpm.d/www.conf
        05add_datadog_env:
          command: echo "env[DD_ENV] = $CIRCLE_BRANCH" >> /etc/php-fpm.d/www.conf

  upload_limits:
    plugin: Increase Maximum Upload File Size
    cost: Free
    notes: |
      Adjusts upload limits via ini or wp-config; frontend only.
    replaces:
      files:
        "/etc/php.d/04uploadsize.ini":
          content: upload_max_filesize=1000M

infrastructure_notes:
  - EC2 instance types, VPC, subnets, and security groups must be provisioned externally via Terraform or CloudFormation.
  - Plugin layer cannot manage SSH restrictions, mount targets, or ELB listener protocols.
  - For full parity, consider ECS or Kubernetes with WordPress container orchestration.
```

### Localhost Docker Setup
```
wordpress_deployment_pipeline:
  localhost_setup:
    prerequisites:
      - Docker Desktop or Podman
      - Git
      - WP-CLI (optional for scripted setup)
    steps:
      - Clone WordPress project:
          command: git clone https://github.com/WordPress/WordPress.git my-site
      - Create local config:
          file: docker-compose.yml
          content: |
            version: '3.8'
            services:
              wordpress:
                image: wordpress:latest
                ports:
                  - "8080:80"
                environment:
                  WORDPRESS_DB_HOST: db
                  WORDPRESS_DB_USER: wp
                  WORDPRESS_DB_PASSWORD: wp
                  WORDPRESS_DB_NAME: wp
                volumes:
                  - ./wp-content:/var/www/html/wp-content
              db:
                image: mysql:5.7
                environment:
                  MYSQL_DATABASE: wp
                  MYSQL_USER: wp
                  MYSQL_PASSWORD: wp
                  MYSQL_ROOT_PASSWORD: root
      - Start containers:
          command: docker-compose up -d
      - Access site:
          url: http://localhost:8080

  dockerization:
    dockerfile:
      path: ./Dockerfile
      content: |
        FROM wordpress:latest
        COPY ./wp-content /var/www/html/wp-content
        RUN apt-get update && apt-get install -y amazon-efs-utils
        COPY ./mount-efs.sh /usr/local/bin/mount-efs.sh
        RUN chmod +x /usr/local/bin/mount-efs.sh
    build_command: docker build -t my-wordpress .
    notes: |
      - Ensure wp-content is modular and mountable
      - Use environment variables for secrets and branch context
      - Validate PHP-FPM config and upload limits

  circleci_deployment:
    prerequisites:
      - EC2 instance with SSH access
      - Docker installed on EC2
      - EFS or S3 configured for shared media
    circleci_config:
      path: .circleci/config.yml
      content: |
        version: 2.1
        jobs:
          build:
            docker:
              - image: cimg/base:stable
            steps:
              - checkout
              - setup_remote_docker
              - run:
                  name: Build Docker image
                  command: docker build -t my-wordpress .
              - run:
                  name: Save image
                  command: docker save my-wordpress | gzip > image.tar.gz
              - persist_to_workspace:
                  root: .
                  paths:
                    - image.tar.gz

          deploy:
            machine:
              enabled: true
            steps:
              - attach_workspace:
                  at: .
              - run:
                  name: Copy image to EC2
                  command: |
                    scp -i ~/.ssh/id_rsa image.tar.gz ec2-user@<EC2-IP>:/tmp/
              - run:
                  name: Load and run container on EC2
                  command: |
                    ssh -i ~/.ssh/id_rsa ec2-user@<EC2-IP> << EOF
                      docker load < /tmp/image.tar.gz
                      docker run -d -p 80:80 my-wordpress
                    EOF
    notes: |
      - Replace <EC2-IP> with your instance address
      - Ensure SSH key is added to CircleCI project settings
      - Validate EFS mount and PHP config post-deployment

```


## Watchtower

### Localhost

- Purpose:
  - Automatically update running Docker containers when new images are available.

- Steps:
  - Pull the Watchtower image:
    docker pull containrrr/watchtower

  - Run Watchtower with Docker socket access:
    docker run -d \
      --name watchtower \
      -v /var/run/docker.sock:/var/run/docker.sock \
      --restart unless-stopped \
      containrrr/watchtower

  - Optional: Specify containers to watch:
    containrrr/watchtower container1 container2

- Notes:
  - Default check interval is 5 minutes.
  - Configure intervals and notifications using environment variables.

---

### CI/CD

- Purpose:
  - Trigger container updates after pushing new images to a registry.

- Steps:
  - In CI pipeline:
    - Build and tag Docker image.
    - Push image to Docker Hub or private registry.

  - On target host:
    - Ensure Watchtower is running with Docker socket access.
    - Mount Docker credentials if needed:
      -v $HOME/.docker/config.json:/config.json

  - Watchtower will:
    - Detect new image version.
    - Stop old container.
    - Restart with updated image using original run options.

- Notes:
  - Use REPO_USER and REPO_PASS for private registries.
  - Avoid volume mounts that override image content.

---

### AWS EC2

- Purpose:
  - Enable automatic container updates on EC2-hosted Docker services.

- Steps:
  - SSH into EC2 instance.
  - Install Docker and start containers.
  - Run Watchtower:
    docker run -d \
      --name watchtower \
      -v /var/run/docker.sock:/var/run/docker.sock \
      --restart unless-stopped \
      containrrr/watchtower

  - Optional: Use IAM roles or secrets manager for registry credentials.

- Notes:
  - Ensure EC2 security groups allow outbound access to registry.
  - Use --cleanup flag to remove old images and save disk space.

## Traefik Compose without hardcoded ports
```
version: "3.9"

services:

  traefik:
    image: traefik:v3.0
    container_name: traefik
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:${TRAEFIK_WEB_PORT}"
      - "--entrypoints.websecure.address=:${TRAEFIK_WEBSECURE_PORT}"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
      - "--certificatesresolvers.letsencrypt.acme.email=admin@example.org"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
    ports:
      - "${TRAEFIK_WEB_PORT}"
      - "${TRAEFIK_WEBSECURE_PORT}"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
      - "traefik_letsencrypt:/letsencrypt"
    networks:
      - internal

  cms:
    image: drupal:latest
    expose:
      - "${CMS_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.cms.rule=Host(`cms.example.org`)"
      - "traefik.http.routers.cms.entrypoints=websecure"
      - "traefik.http.routers.cms.tls.certresolver=letsencrypt"
      - "traefik.http.services.cms.loadbalancer.server.port=${CMS_PORT}"
    networks:
      - internal

  nextcloud:
    image: nextcloud:latest
    expose:
      - "${NEXTCLOUD_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.nextcloud.rule=Host(`files.example.org`)"
      - "traefik.http.routers.nextcloud.entrypoints=websecure"
      - "traefik.http.routers.nextcloud.tls.certresolver=letsencrypt"
      - "traefik.http.services.nextcloud.loadbalancer.server.port=${NEXTCLOUD_PORT}"
    networks:
      - internal

  bookstack:
    image: solidnerd/bookstack:latest
    expose:
      - "${BOOKSTACK_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.bookstack.rule=Host(`docs.example.org`)"
      - "traefik.http.routers.bookstack.entrypoints=websecure"
      - "traefik.http.routers.bookstack.tls.certresolver=letsencrypt"
      - "traefik.http.services.bookstack.loadbalancer.server.port=${BOOKSTACK_PORT}"
    networks:
      - internal

  django_cms:
    image: python:3.11
    command: >
      sh -c "pip install djangocms-installer &&
             djangocms /app &&
             python /app/manage.py runserver 0.0.0.0:${DJANGO_PORT}"
    expose:
      - "${DJANGO_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.django.rule=Host(`django.example.org`)"
      - "traefik.http.routers.django.entrypoints=websecure"
      - "traefik.http.routers.django.tls.certresolver=letsencrypt"
      - "traefik.http.services.django.loadbalancer.server.port=${DJANGO_PORT}"
    networks:
      - internal

  postal:
    image: ghcr.io/postalserver/postal:latest
    expose:
      - "${POSTAL_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.postal.rule=Host(`mail.example.org`)"
      - "traefik.http.routers.postal.entrypoints=websecure"
      - "traefik.http.routers.postal.tls.certresolver=letsencrypt"
      - "traefik.http.services.postal.loadbalancer.server.port=${POSTAL_PORT}"
    networks:
      - internal

  auth:
    image: php:apache
    expose:
      - "${AUTH_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.auth.rule=Host(`auth.example.org`)"
      - "traefik.http.routers.auth.entrypoints=websecure"
      - "traefik.http.routers.auth.tls.certresolver=letsencrypt"
      - "traefik.http.services.auth.loadbalancer.server.port=${AUTH_PORT}"
    networks:
      - internal

  airflow:
    image: apache/airflow:2.9.0
    environment:
      - AIRFLOW__CORE__EXECUTOR=LocalExecutor
    expose:
      - "${AIRFLOW_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.airflow.rule=Host(`airflow.example.org`)"
      - "traefik.http.routers.airflow.entrypoints=websecure"
      - "traefik.http.routers.airflow.tls.certresolver=letsencrypt"
      - "traefik.http.services.airflow.loadbalancer.server.port=${AIRFLOW_PORT}"
    networks:
      - internal

  ssh_manager:
    image: linuxserver/openssh-server
    environment:
      - PUID=1000
      - PGID=1000
      - PASSWORD_ACCESS=true
      - USER_NAME=admin
      - USER_PASSWORD=admin123
    expose:
      - "${SSH_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.ssh.rule=Host(`ssh.example.org`)"
      - "traefik.http.routers.ssh.entrypoints=websecure"
      - "traefik.http.routers.ssh.tls.certresolver=letsencrypt"
      - "traefik.http.services.ssh.loadbalancer.server.port=${SSH_PORT}"
    networks:
      - internal

networks:
  internal:

volumes:
  cms_data:
  nextcloud_data:
  db_data:
  traefik_letsencrypt:
```

## Clone a Private Repo rather than use SSH
```
"""
docker_private_repo_manager.py

───────────────────────────────────────────────────────────────────────────────
SECTION 0 — Why This Exists: Docker Volume Mount vs. Git Inside the Container
───────────────────────────────────────────────────────────────────────────────

When a Docker container needs access to a private repository, there are two
possible strategies:

1. **Clone the private repo *inside* the container**
   - Requires SSH keys or tokens inside the image
   - Requires `git+ssh` or `git+https`
   - Requires credential management inside Docker
   - Breaks reproducibility if credentials differ per environment
   - Often forbidden in production environments

2. **Clone the private repo *on the host*, then mount it into the container**
   - No credentials inside Docker
   - No need for git inside the image
   - No need for SSH agents or tokens in the container
   - Works in CI, dev, and production
   - Fully reproducible: the container sees only the files, not the secrets

This module implements the second strategy.

It automates:
• pulling the private repo on the host  
• preparing it for Docker  
• running containers with the repo mounted in  
• ensuring the container never needs Git credentials  

This is the Docker equivalent of “use a submodule instead of a global symlink.”

───────────────────────────────────────────────────────────────────────────────
SECTION 1 — Imports and Helpers
───────────────────────────────────────────────────────────────────────────────
"""

from __future__ import annotations

import subprocess
from pathlib import Path
from typing import Optional


def _run(cmd: list[str], cwd: Optional[Path] = None) -> None:
    """
    Execute a shell command using subprocess.

    All higher-level functions describe *intent*; this function performs it.
    """
    print(f"→ Running: {' '.join(cmd)} (cwd={cwd or Path.cwd()})")
    subprocess.run(cmd, cwd=str(cwd) if cwd else None, check=True)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 2 — Pulling the Private Repo on the Host
───────────────────────────────────────────────────────────────────────────────
"""

def clone_private_repo(repo_url: str, dest: str) -> None:
    """
    Clone a private repository *on the host machine*.

    This avoids the need for Docker to authenticate with GitHub.

    Conceptual command:

        git clone <repo_url> <dest>
    """
    _run(["git", "clone", repo_url, dest])


def update_private_repo(dest: str) -> None:
    """
    Update the already-cloned private repo on the host.

    Conceptual commands:

        cd <dest>
        git fetch --all
        git pull
    """
    repo_dir = Path(dest)
    _run(["git", "fetch", "--all"], cwd=repo_dir)
    _run(["git", "pull"], cwd=repo_dir)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 3 — Preparing the Repo for Docker
───────────────────────────────────────────────────────────────────────────────
"""

def ensure_repo_exists(dest: str) -> None:
    """
    Ensure the repo folder exists before mounting it into Docker.
    """
    if not Path(dest).exists():
        raise FileNotFoundError(
            f"The repository directory '{dest}' does not exist. "
            "Clone it before running Docker."
        )


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 4 — Running Docker with the Repo Mounted In
───────────────────────────────────────────────────────────────────────────────
"""

def run_docker_with_repo(
    image: str,
    repo_path: str,
    container_mount_path: str = "/app/repo",
    command: Optional[list[str]] = None,
) -> None:
    """
    Run a Docker container with the private repo mounted inside it.

    This is the key step: Docker never pulls the repo itself.
    It simply receives the files via a bind mount.

    Conceptual command:

        docker run \
            --rm \
            -v /host/path/to/repo:/app/repo \
            <image> \
            <command>

    Parameters
    ----------
    image:
        The Docker image to run.
    repo_path:
        The path on the host where the private repo lives.
    container_mount_path:
        Where the repo will appear inside the container.
    command:
        Optional command to run inside the container.
    """
    ensure_repo_exists(repo_path)

    cmd = [
        "docker",
        "run",
        "--rm",
        "-v",
        f"{Path(repo_path).resolve()}:{container_mount_path}",
        image,
    ]

    if command:
        cmd.extend(command)

    _run(cmd)


"""
───────────────────────────────────────────────────────────────────────────────
SECTION 5 — High-Level Flows
───────────────────────────────────────────────────────────────────────────────
"""

def flow_clone_and_run(
    repo_url: str,
    dest: str,
    image: str,
    command: Optional[list[str]] = None,
) -> None:
    """
    High-level flow:

    1. Clone the private repo on the host.
    2. Run a Docker container with the repo mounted inside.

    This is the “first-time setup” workflow.
    """
    clone_private_repo(repo_url, dest)
    run_docker_with_repo(image=image, repo_path=dest, command=command)


def flow_update_and_run(
    dest: str,
    image: str,
    command: Optional[list[str]] = None,
) -> None:
    """
    High-level flow:

    1. Update the private repo on the host.
    2. Run a Docker container with the updated repo mounted inside.

    This is the “keep everything current” workflow.
    """
    update_private_repo(dest)
    run_docker_with_repo(image=image, repo_path=dest, command=command)


def flow_run_without_git(
    dest: str,
    image: str,
    command: Optional[list[str]] = None,
) -> None:
    """
    High-level flow:

    1. Assume the repo is already cloned on the host.
    2. Run Docker with the repo mounted in.
    3. No Git commands executed at all.

    This is the “production-safe, credential-free” workflow.
    """
    run_docker_with_repo(image=image, repo_path=dest, command=command)
```

## References

https://hub.docker.com/r/serversideup/docker-ssh

https://docs.docker.com/engine/containers/resource_constraints/

https://github.com/golang/go/blob/master/src/crypto/tls/example_test.go

https://testdriven.io/blog/docker-best-practices/

https://blog.josefjebavy.cz/en/programming/docker-api-python

https://whaledeck.io/shorts/language/python/how-to-copy-files-to-a-docker-container