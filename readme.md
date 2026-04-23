#  Hello World App

# Purpose

This project demonstrates how to set up a Node.js application using:

* WSL (Linux environment)
* Docker (container runtime)
* VS Code Dev Containers (consistent dev setup)

---

## Prerequisites

* WSL (Ubuntu) installed
* Docker Desktop (WSL integration enabled)
* VS Code with:

  * Dev Containers extension
  * WSL extension

---

## Project Setup

### 1. Open WSL terminal

```bash
wsl
```

### 2. Navigate to project

```bash
cd ~/hello-dev-container
```

### 3. Open in VS Code

```bash
code .
```

---

## Run Dev Container

1. Press `Ctrl + Shift + P`
2. Select: **Dev Containers: Rebuild and Reopen in Container**

---

## Run Application

```bash
node app.js
```

---

## Access

http://localhost:3000

---

## Key Concepts

* WSL provides Linux environment
* Docker runs containerized apps
* Dev Containers ensure consistent setup

---

External Resources
Windows Subsystem for Linux
https://learn.microsoft.com/windows/wsl/

Visual Studio Code Dev Containers
https://code.visualstudio.com/docs/devcontainers/containers

Docker
https://docs.docker.com/get-started/

Node.js
https://nodejs.org/en/docs

Dev Container templates
https://github.com/devcontainers/templates
