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
2. Select: **Dev Containers: Add Dev Container Configuration Files**
3. Choose: **Node.js & JavaScript**
4. When prompted to select a Node.js version, choose: **24-trixie (default)**

  (This option uses Node.js v24 with a Debian-based Linux environment, providing a stable and up-to-date development setup.)

5. Skip selecting additional features and continue with the default setup.
6. **Rebuild Container**

   Click Rebuild when prompted.

  This will:

  Pull the Dev Container image
  Create the development environment
  Open the project inside the container

7. Install dependencies
   npm i express

8. Create package.json

Run the following command:

npm init -y

Then install dependencies:

npm install express

9. Create the app.js file with a simple Node.js Express server

---

10. Run Application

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

## External Resources

Windows Subsystem for Linux
https://learn.microsoft.com/windows/wsl/

Visual Studio Code Dev Containers tutorial: 
https://code.visualstudio.com/docs/devcontainers/tutorial

Dev Containers templates: 
https://github.com/devcontainers/templates

Dev Container spec: 
https://containers.dev/templates

Docker
https://docs.docker.com/get-started/

Node.js
https://nodejs.org/en/docs

