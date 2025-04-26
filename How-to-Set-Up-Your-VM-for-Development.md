This guide explains how to create your VM, install essential tools (Node.js, Docker, Nginx), generate SSH keys, and configure everything for your projects.

***

## 1. Create Your VM

First, you need to access the following website: [VM Manager Epitest](https://vm-manager.epitest.eu/).
You will need to:
- Provide your **public SSH key**.
- Create a VM with the configuration of your choice (Ubuntu is generally recommended).

Once your VM is created, you'll get an IP address.
This IP is needed to connect to your VM using `ssh`:

```bash
ssh ubuntu@YOUR_VM_IP
```
> Replace `YOUR_VM_IP` with the actual IP address of the vm.

Every user (developer) must add **their own public key** to the VM to ensure secure and individual access.

## 2. Install Node.js

Node.js is a **JavaScript runtime** built on Chrome's V8 JavaScript engine.
It allows you to run JavaScript server-side and build fast, scalable applications.

We recommend using **NVM (Node Version Manager)** to easily install and manage Node.js versions.

Official documentation: [Node.js Downloads](https://nodejs.org/en/download)

Install `nvm` and Node.js:

```bash
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# Load nvm without restarting the shell:
\. "$HOME/.nvm/nvm.sh"

# Install Node.js version 20:
nvm install 20
```
> Here is an example for installing Node.js 20 with nvm on Ubuntu.

You can check your installed versions:

```bash
node -v
nvm current
npm -v
```

## 3. Install Docker

**Docker** is a platform designed to help developers **build, share, and run** applications in containers.
A container packages an application and all its dependencies, ensuring it runs reliably in different environments.

Official installation guide: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

Follow these commands to install Docker:

```bash
# Update package information and install prerequisites:
sudo apt-get update
sudo apt-get install ca-certificates curl

# Set up Docker's official GPG key:
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker's repository:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package information again:
sudo apt-get update

# Install Docker Engine:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Verify Docker installation:

```bash
docker ps
```

If the command shows an empty list of containers (but no error), Docker is installed correctly.

## 4. Install Nginx

**Nginx** (pronounced "engine-x") is a **high-performance web server and reverse proxy server**.
It is often used to:
- Serve web pages.
- Redirect traffic to internal services (reverse proxy).
- Improve performance and load balancing.
