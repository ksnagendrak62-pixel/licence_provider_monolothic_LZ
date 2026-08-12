# 🚀 Enterprise Monolithic Azure Landing Zone (LZ) 🌐

[![Terraform](https://img.shields.io/badge/Terraform-1.5%2B-623CE4?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-Automated-green?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/services/devops/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](./LICENSE)

Welcome to the **License Provider Monolithic Azure Landing Zone (LZ)** repository! 🌟 This project provides a robust, scalable, and secure Infrastructure as Code (IaC) foundation using **Terraform** for deploying Azure cloud environments across **Development**, **Testing**, and **Production**.

---

## 📋 Table of Contents
- [✨ Key Features](#-key-features)
- [🏗️ Infrastructure Architecture](#️-infrastructure-architecture)
- [📂 Directory Structure](#-directory-structure)
- [🧩 Reusable Modules](#-reusable-modules)
- [🌍 Environments](#-environments)
- [🚀 Quick Start Guide](#-quick-start-guide)
- [🛡️ DevSecOps & Governance](#️-devsecops--governance)
- [🤝 Contributing & Support](#-contributing--support)

---

## ✨ Key Features

- 🏗️ **Modular IaC Design**: Built using DRY (Don't Repeat Yourself) Terraform modules for consistent resource deployment.
- 🌐 **Multi-Environment Ready**: Fully isolated configurations for `dev`, `test`, and `prod` environments.
- 🔒 **Enterprise-Grade Governance**: Built-in alignment with Azure Landing Zone best practices and DevSecOps controls.
- ⚡ **Scalable Compute & Networking**: Provision Virtual Networks, Subnets, Public IPs, Network Interfaces, and Virtual Machines seamlessly.
- 📊 **Declarative Variable Configuration**: Easy management of cloud resources via `terraform.tfvars`.

---

## 🏗️ Infrastructure Architecture

The monolithic landing zone architecture connects networking, security, and compute layers:

```text
               ┌─────────────────────────────────────────┐
               │         Azure Subscription              │
               └────────────────────┬────────────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
        ┌───────────────────┐               ┌───────────────────┐
        │  Resource Groups  │               │   Virtual Network │
        └─────────┬─────────┘               └─────────┬─────────┘
                  │                                   │
       ┌──────────┴──────────┐             ┌──────────┴──────────┐
       ▼                     ▼             ▼                     ▼
┌─────────────┐       ┌─────────────┐  ┌─────────────┐       ┌─────────────┐
│ Public IPs  │       │     NICs    │  │   Subnet A  │       │   Subnet B  │
└──────┬──────┘       └──────┬──────┘  └─────────────┘       └─────────────┘
       │                     │
       └──────────┬──────────┘
                  ▼
         ┌─────────────────┐
         │ Virtual Machine │
         └─────────────────┘
```

---

## 📂 Directory Structure

```bash
licence_provider_monolothic_LZ/
├── 📁 environment/                 # Environment-specific configurations
│   ├── 📁 dev/                     # 🧪 Development Environment
│   │   ├── main.tf
│   │   ├── provider.tf
│   │   ├── variable.tf
│   │   └── terraform.tfvars
│   ├── 📁 test/                    # 🔬 Testing / Staging Environment
│   └── 📁 prod/                    # 🚀 Production Environment
│
├── 📁 modules/                     # 🧩 Reusable Terraform Component Modules
│   ├── 📦 azurerm_resource_group/  # Resource Group creation
│   ├── 📦 azurerm_vnet/            # Virtual Network provisioning
│   ├── 📦 azurerm_subnet/          # Subnet subnetworks
│   ├── 📦 azurerm_pip/             # Public IP allocations
│   ├── 📦 azurerm_nic/             # Network Interface Cards
│   └── 📦 azurerm_vm/              # Compute Virtual Machines
│
├── 📄 .gitignore                   # Git exclusion rules
├── 📄 LICENSE                      # License details
└── 📄 README.md                    # Project documentation
```

---

## 🧩 Reusable Modules

| Module Name | Icon | Description | Key Output/Resources |
| :--- | :---: | :--- | :--- |
| `azurerm_resource_group` | 📁 | Provisions enterprise Azure Resource Groups | Resource Group Name & ID |
| `azurerm_vnet` | 🌐 | Sets up Virtual Networks & CIDR blocks | VNet ID & Name |
| `azurerm_subnet` | 🔀 | Manages subnets inside Virtual Networks | Subnet IDs |
| `azurerm_pip` | 📡 | Allocates Dynamic/Static Public IP addresses | Public IP address details |
| `azurerm_nic` | 🔌 | Creates Network Interfaces linked to Subnets/IPs | NIC ID |
| `azurerm_vm` | 💻 | Deploys Linux/Windows Virtual Machines | Compute workload details |

---

## 🌍 Environments

- **🧪 Dev (`environment/dev`)**: Rapid prototyping and developer testing sandbox.
- **🔬 Test (`environment/test`)**: Staging and Integration testing environment.
- **🚀 Prod (`environment/prod`)**: High availability, secure production workloads.

---

## 🚀 Quick Start Guide

### 🛠️ Prerequisites
- [Terraform CLI](https://developer.hashicorp.com/terraform/downloads) (`>= 1.5.0`)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- Active Azure Subscription with appropriate RBAC permissions.

### 🔑 Step 1: Authenticate to Azure
```bash
az login
az account set --subscription "YOUR_SUBSCRIPTION_ID"
```

### 📁 Step 2: Navigate to Target Environment
```bash
cd environment/dev
```

### ⚙️ Step 3: Initialize Terraform
```bash
terraform init
```

### 🔍 Step 4: Plan & Verify Infrastructure
```bash
terraform plan
```

### 🚀 Step 5: Apply & Provision Infrastructure
```bash
terraform apply -auto-approve
```

---

## 🛡️ DevSecOps & Governance

- 🔒 **Security Best Practices**: Principle of Least Privilege (PoLP) and strict Network Security Groups (NSGs).
- 🏷️ **Resource Tagging**: Mandatory environment and owner tags on all infrastructure resources.
- 🧹 **State Hygiene**: Remote state storage with encryption enabled at rest and state locking.

---

## 🤝 Contributing & Support

Contributions, feedback, and feature requests are welcome! 💡
Feel free to open an **Issue** or submit a **Pull Request**.

---
*Built with ❤️ for Azure Cloud Automation & DevSecOps excellence!* ✨
