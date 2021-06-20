# Table of Contents
1. [Introduction](#introduction)
2. [Install Docker](#install_docker)

# <a name="introduction"/> Introduction

This section describes how to create-net a Kubernetes cluster composed of one master node and two worker nodes. We assume that all of these done are running Ubuntu 20.04 Focal Fossa. The master node can be identified with its hostname `master` while the two worker nodes will have has hostname `node1` and `node2`.

# <a name="install_docker"/> Install Docker (master and worker nodes)

Both master and worker nodes will need to have Docker installed on them, as Kubernetes relies on it.

    sudo apt update
    sudo apt install docker.io

Then start the service and to make sure it starts automatically after each reboot:

    sudo systemctl start docker
    sudo systemctl enable docker

# <a name="install_kubernetes"/> Install Kubernetes (master and worker nodes)

Install the `apt-transport-https` package, which will allow us to use http and https in Ubuntu's repositories, and `curl`:

    sudo apt install apt-transport-https curl

Next, add the Kubernetes signing key to both systems:

    curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add

Next, we'll add the Kubernetes package repository:

    sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"

Now we can install Kubernetes:
    
    sudo apt install kubeadm kubelet kubectl kubernetes-cni

# <a name="disable_swap"/> Disable swap (master and worker nodes)

Kubernetes will refuse to function if your system is using swap memory. Before proceeding further, make sure that the master and worker node have swap memory disabled with this command:

    sudo swapoff -a

That command will disable swap memory until your systems reboot, to make this change persistent you need to edit this file:

    sudo vi /etc/fstab

Inside this file, comment out the /swapfile line by preceding it with a # symbol. Then, close this file and save the changes.
