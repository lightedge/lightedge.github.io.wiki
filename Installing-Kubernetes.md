# Table of Contents
1. [Introduction](#introduction)
2. [Install Docker](#install_docker)

# <a name="introduction"/> Introduction

This section describes how to create-net a Kubernetes cluster composed of one master node and two worker nodes. We assume that all of these done are running Ubuntu 20.04 Focal Fossa. The master node can be identified with its hostname `master` while the two worker nodes will have has hostname `node1` and `node2`.

# <a name="install_docker"/> Install Docker

Both master and worker nodes will need to have Docker installed on them, as Kubernetes relies on it.

    sudo apt update
    sudo apt install docker.io

Once Docker has finished installing, use the following commands to start the service and to make sure it starts automatically after each reboot:

    sudo systemctl start docker
    sudo systemctl enable docker

# <a name="install_kubernetes"/> Install Kubernetes


