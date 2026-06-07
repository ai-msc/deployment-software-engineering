# Streamlit App Deployment

This project sets up a development environment for deploying a Streamlit application behind a Traefik reverse proxy using Vagrant and Ansible.

## Overview

The setup includes:

* **Traefik** as a reverse proxy and router for HTTP/HTTPS requests.
* **Streamlit Application** from [software-engineering](https://github.com/bob-master-degree/software-engineering) repository.

---

## Configuration

* **Operating System**: Ubuntu 22.04 (ARM64)
* **Virtual Machines**: One primary manager node (Leader Node)

---

## Prerequisites

Before starting, make sure you have installed:

* [Vagrant](https://www.vagrantup.com/)
* Vagrant `vmware_desktop` provider
* [Ansible](https://www.ansible.com/)

---

## Installation Steps

### 1. Clone the repository

```bash
git clone git@github.com:bob-master-degree/deployment-software-engineering.git
cd deployment-software-engineering
```

### 2. Start the Vagrant environment

```bash
vagrant up
```
