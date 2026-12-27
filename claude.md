# Claude Development Notes - AWX EE Goepp

## Project Context

This project is for building a custom Ansible Execution Environment (EE) for AWX/Ansible Automation Platform. The execution environment is a containerized runtime that includes all dependencies needed to run Ansible automation.

## Key Components

### execution-environment.yml
Main configuration file that defines everything inline:
- Base container image (CentOS Stream 9)
- Python dependencies (inline in `python:` section)
- Ansible collections (inline in `galaxy:` section)
- System packages (inline in `system:` section)
- Additional build steps (Helm installation, Receptor integration, Git LFS setup)

All dependencies are defined directly in this single file rather than separate requirements files.

## Build Process

The `ansible-builder` tool:
1. Reads the execution-environment.yml configuration
2. Generates a multi-stage Containerfile/Dockerfile
3. Builds the container image with all dependencies
4. Creates a final execution environment image

## Common Commands

```bash
# Build the EE
ansible-builder build --tag awx-ee-goepp:latest

# Build with verbose output
ansible-builder build --tag awx-ee-goepp:latest -v 3

# Create only the build context (no build)
ansible-builder create

# Use podman instead of docker
ansible-builder build --container-runtime podman --tag awx-ee-goepp:latest
```

## Publishing

CI (`.github/workflows/docker-image.yml`) builds with ansible-builder 3.1.0 on every push and PR to `main`. Pushes to `main` publish `ghcr.io/danielgoepp/awx-ee-goepp`, tagged `:latest` and with the short git SHA.
