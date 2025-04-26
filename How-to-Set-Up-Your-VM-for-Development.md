> This guide explains how to create your VM, install essential tools (Node.js, Docker, Nginx), generate SSH keys, and configure everything for your projects.

📚 Table of Contents
- [1. Create Your VM](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#1-create-your-vm)
- [2. Install Node.js](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#2-install-nodejs)
- [3. Install Docker](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#3-install-docker)
- [4. Install Nginx](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#4-install-nginx)
- [5. Generate New SSH Keys](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#5-generate-new-ssh-keys)
- [6. Configure Project Workflows](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#6-configure-project-workflows)
- [Conclusion](https://github.com/EnzoGrn/OMGG-Website/wiki/How-to-Set-Up-Your-VM-for-Development/#conclusion)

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

🔗 Official documentation: [Node.js Downloads](https://nodejs.org/en/download)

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

🔗 Official installation guide: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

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

Install Nginx:

```bash
sudo apt update
sudo apt install nginx
```

Once installed, Nginx can be configured to redirect URLs to your project or host multiple sites on the same VM.

> To set up configurations (sites-available, sites-enabled, etc.), please refer to the [official Nginx documentation](https://nginx.org/en/docs/).

## 5. Generate New SSH Keys

SSH keys are used for **secure authentication** without the need to enter a password each time.
Generate a new SSH key pair (private + public) for your VM:

```bash
ssh-keygen -t ed25519 -C "your-company-email@example.com"
```

- **Private key:** It must stay **private** and be used by your GitHub/SSH client.
- **Public key:** Can be **shared** and added to GitHub and your VM.

You will be asked where to save the key — usually just press Enter to accept the default path (`~/.ssh/id_ed25519`).

Then, add the public key to your GitHub account to enable Git commands like git clone, git push, etc., without using your password.

🔗 Official GitHub guide: [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## 6. Configure Project Workflows

Depending on your project’s CI/CD workflows, you may need to provide the following SSH information:

| Key | Description |
|-----|-------------|
| `SSH_HOST` | The **IP address** of your VM. |
| `SSH_USER` | The **username** for your VM (usually `ubuntu`). |
| `SSH_PRIVATE_KEY` | The **private SSH key** generated on your VM for GitHub usage. |

# 🎯 Conclusion

After completing these steps, your VM will be ready for development, hosting, deployment, and integration with your company’s repositories and CI/CD workflows.
Take care of your private keys and always follow best security practices!

This documentation explains the **main ideas** behind setting up your VM and preparing it for development and deployment.
However, if you encounter any questions, issues, or just need assistance:

👉 **Do not hesitate to contact** [@ethan](https://github.com/PharaEthan/) for help!

<div align="center">
  <a href="./Normes">⬅️ Normes</a> |
  <a href="./Internationalization">Internationalization ➡️</a>
</div>