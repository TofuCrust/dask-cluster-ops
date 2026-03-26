# 🚀 Automated Dask Cluster Provisioning (Ansible + CI/CD)

An Infrastructure-as-Code (IaC) project to automate the deployment, configuration, and management of a distributed Dask computational cluster using Ansible and GitHub Actions over a Zero-Trust network (Tailscale).

## 📌 Architecture Overview

This repository transitions a manual bash-scripted infrastructure into a fully automated, scalable, and version-controlled system.

* **Master Node / Control Plane:** Manages the Ansible playbooks and triggers the deployments.
* **Worker Nodes:** Ubuntu servers running Dask workers inside isolated Python Virtual Environments (`venv`), managed by `systemd` for high availability.
* **Network Security:** All automated deployments are routed through a Zero-Trust VPN (Tailscale) using ephemeral keys, ensuring no public SSH ports are exposed.
* **CI/CD Pipeline:** GitHub Actions automatically executes the Ansible playbook across all active nodes whenever changes are pushed to the `main` branch.

## 🛠️ Tech Stack
* **Configuration Management:** Ansible
* **CI/CD:** GitHub Actions
* **Networking & Security:** Tailscale, Ed25519 SSH Keys (Passwordless Auth)
* **Computing:** Dask (Distributed), Python, systemd
* **OS:** Ubuntu Linux

## 📂 Repository Structure
* `hosts.ini`: The inventory file defining the cluster's active worker nodes and their respective IPs/users.
* `setup-worker.yml`: The main Ansible playbook that handles dependencies, Python environments, Dask installation, and systemd service creation.
* `.github/workflows/deploy.yml`: The CI/CD pipeline configuration.

## 💡 How It Works (The Pipeline)
1. **Push:** Administrator updates `hosts.ini` (e.g., adding new nodes) or modifies the Dask configuration in `setup-worker.yml`.
2. **Trigger:** Code is pushed to the GitHub `main` branch.
3. **Tunneling:** GitHub Actions spins up an ephemeral runner and connects to the private Tailscale network.
4. **Execution:** The runner connects to the Campus Master Node via SSH and triggers the Ansible playbook.
5. **Provisioning:** Ansible connects to all worker nodes simultaneously via passwordless SSH, achieving the desired state (idempotency) and restarting services if necessary.

## 📈 Scalability
Designed for hardware resilience. If new hardware is added to the campus lab, scaling the cluster simply requires adding the new internal IP to `hosts.ini` and pushing the code. Ansible handles the rest simultaneously.
