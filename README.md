# ci-cd-final-project

**Project name:** CI/CD Tools and Practices Final Project – Counter Service (Python)

This repository contains my Final Project for the Coursera course **CI/CD Tools and Practices**.
It is a small Flask REST API that lets users create and track counters, with:

- **Continuous Integration** using GitHub Actions (`.github/workflows/workflow.yml`): lint with flake8 and run unit tests with nose on every push and pull request to `main`.
- **Continuous Deployment** using Tekton / OpenShift Pipelines (`.tekton/tasks.yml`): cleanup, git clone, flake8, nose tests, buildah image build, and deploy to OpenShift.

## Setup

After entering the lab environment, run the setup script to install the prerequisite software:

```bash
bash bin/setup.sh
```

Then exit the shell and start a new one so the Python virtual environment is activated.

```bash
exit
```

## License

Licensed under the Apache License. See [LICENSE](LICENSE)
