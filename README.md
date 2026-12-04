# se-infra-core

**Infrastructure Automation & Kubernetes Homelab**

A hands-on infrastructure engineering project focused on Linux system administration, Infrastructure as Code, configuration management, containerization, and Kubernetes operations.

The project uses a Raspberry Pi as a self-hosted infrastructure node, managed remotely from a macOS workstation.

## Project Overview

The goal of this project is to build, automate, and operate a lightweight infrastructure platform while applying practical DevOps and Platform Engineering principles.

The infrastructure is managed through Ansible, with K3s providing Kubernetes orchestration on the Raspberry Pi.

The project follows an incremental approach: each infrastructure component is implemented, tested, documented, and integrated into the platform.

## Architecture

### Current Infrastructure

| Component | Description |
|---|---|
| Workstation | macOS |
| Infrastructure Node | Raspberry Pi |
| Operating System | Raspberry Pi OS (Debian 13) |
| Container Engine | Docker Engine |
| Kubernetes Distribution | K3s |
| Configuration Management | Ansible |
| Kubernetes CLI | kubectl |
| Version Control | Git and GitHub |

### Infrastructure Diagram

```text
                  Developer Workstation
                         macOS
                           |
                    Git / Ansible
                           |
                     SSH Connection
                           |
                           v
                 Raspberry Pi (dev-box)
                 192.168.178.41
                           |
                    Debian 13
                           |
              +------------+------------+
              |                         |
          Docker Engine                K3s
                                        |
                                  Kubernetes API
                                        |
                               Kubernetes Workloads
```

## Repository Structure

```text
se-infra-core/
├── .github/
│   └── workflows/
│       └── terraform-apply.yml
│
├── bootstrap/
│   └── ansible/
│       ├── ansible.cfg
│       ├── inventory/
│       │   └── hosts.yml
│       ├── playbooks/
│       │   ├── inspect.yml
│       │   ├── bootstrap.yml
│       │   ├── k3s-preflight.yml
│       │   ├── k3s-networking.yml
│       │   ├── k3s.yml
│       │   └── workstation.yml
│       └── roles/
│           ├── base/
│           ├── k3s_networking/
│           ├── k3s/
│           └── workstation/
│
├── terraform/
│   └── ...
│
└── README.md
```

## Ansible Infrastructure Automation

Ansible is used to configure the Raspberry Pi and prepare the Kubernetes administration workstation.

The Mac acts as the Ansible Controller, while the Raspberry Pi is the Managed Node.

### Inventory

The inventory defines the managed infrastructure:

```yaml
all:
  hosts:
    ml-server:
      ansible_host: 192.168.178.41
      ansible_user: michel

      k3s_api_port: 6443
      k3s_internal_host: 127.0.0.1
```

### Roles

The Ansible roles separate infrastructure responsibilities.

| Role | Responsibility |
|---|---|
| `base` | Baseline packages and system preparation |
| `k3s_networking` | Kernel modules and networking parameters |
| `k3s` | K3s installation and configuration |
| `workstation` | Local Kubernetes administration configuration |

### K3s Configuration

K3s is installed and configured using Ansible.

The configuration includes:

- Kubernetes cluster and service CIDRs.
- Kubelet swap configuration.
- Kernel networking preparation.
- Persistent K3s configuration.
- K3s service installation.

The Raspberry Pi uses ZRAM swap at the operating-system level, while Kubernetes kubelet is configured with `NoSwap` for workloads.

## Workstation Configuration

The workstation role automates Kubernetes access from macOS.

The workflow:

1. Creates the local `.kube` configuration directory.
2. Retrieves the K3s kubeconfig from the Raspberry Pi.
3. Updates the Kubernetes API endpoint to the Raspberry Pi's network address.
4. Applies restrictive local file permissions.

### Kubeconfig Security

The kubeconfig contains sensitive cluster credentials and must not be committed to version control.

The local permissions are configured as follows:

| Path | Permission | Purpose |
|---|---|---|
| `~/.kube` | `0700` | Restrict directory access to its owner |
| `~/.kube/config` | `0600` | Restrict credential file access to its owner |

### Running the Workstation Playbook

From the Ansible directory:

```bash
cd bootstrap/ansible
```

Execute:

```bash
ansible-playbook playbooks/workstation.yml
```

Verify Kubernetes connectivity:

```bash
kubectl get nodes
```

Expected result:

```text
NAME      STATUS   ROLES
dev-box   Ready    control-plane
```

## Infrastructure Automation Principles

The project follows these principles:

- **Infrastructure as Code:** infrastructure configuration is maintained in version-controlled files.
- **Idempotency:** repeated Ansible executions should converge on the desired state without unnecessary changes.
- **Separation of Responsibilities:** inventory, roles, tasks, templates, and playbooks have distinct purposes.
- **Security by Default:** sensitive credentials and configuration files receive restrictive permissions.
- **Reproducibility:** infrastructure setup should be repeatable and documented.
- **Incremental Delivery:** new capabilities are implemented and validated before expanding the platform.

## Security Considerations

- SSH key-based authentication is used for remote administration.
- Kubernetes administrative credentials remain local to the workstation.
- Kubeconfig files are excluded from version control.
- Ansible manages file ownership and permissions.
- Infrastructure secrets must be stored outside the repository.

## Roadmap

The platform will evolve incrementally as new components are implemented.

| Status | Area | Planned Work |
|---|---|---|
| Completed | Linux | Raspberry Pi OS preparation |
| Completed | Ansible | Base system configuration |
| Completed | Networking | K3s networking prerequisites |
| Completed | Kubernetes | K3s installation |
| Completed | Workstation | Remote kubectl administration |
| Planned | Kubernetes UI | Headlamp |
| Planned | Observability | Prometheus and Grafana |
| Planned | Monitoring | Alertmanager and logging |
| Planned | Infrastructure as Code | Terraform platform management |
| Planned | Applications | Python and FastAPI workloads |
| Planned | IoT | MQTT ingestion and processing |
| Planned | MLOps | Kubernetes-based ML workloads |
| Planned | CI/CD | Infrastructure automation pipelines |

## Learning Objectives

This project is also a practical learning environment for:

- Linux administration and system security.
- Ansible automation and configuration management.
- Docker and container fundamentals.
- Kubernetes architecture and workload orchestration.
- Infrastructure as Code.
- Platform Engineering principles.
- Cloud architecture concepts and AWS service mappings.
- Monitoring, observability, and operational practices.

---

**Project:** `se-infra-core`  
**Focus:** Infrastructure Automation · Kubernetes · DevOps · Platform Engineering