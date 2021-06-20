# Table of Contents
1. [Introduction](#introduction)
2. [Install Docker](#install_docker)
3. [Install Kubernetes](#install_kubernetes)
4. [Disable Swap](#disable_swap)
5. [Set hostname](#set_hostnames)
6. [Initialize the master node](#initialize_master)
7. [Deploy a Pod network](#deploy_pod_network)
8. [Join the Cluster](#joint_cluster)
9. [Conclusions](#conclusions)

# <a name="introduction"/> Introduction

This section describes how to create a Kubernetes cluster composed of one master node and two worker nodes. We assume that all of these nodes are running Ubuntu 20.04 Focal Fossa. The master node can be identified with its hostname `master` while the two worker nodes will have as hostnames `worker1` and `worker2`.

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

# <a name="set_hostnames"/> Set Hostnames (master and worker nodes)

Next, ensure that all of your nodes have a unique hostname. In our scenario, we're using the hostnames `master` and `worker1` and `worker2` to differentiate our hosts and identify their roles. Use the following command if you need to change your hostnames:
  
    sudo hostnamectl set-hostname master

And on the worker nodes:

    sudo hostnamectl set-hostname worker1

and

    sudo hostnamectl set-hostname worker2

You won't notice the hostname changes in the terminal until you open a new one. 

# <a name="initialize_master"/> Initialize the master node (master-only)

Now we're ready to initialize the Kubernetes master node. To do so, enter the following command on your master node:

    sudo kubeadm init

The Kubernetes master node has now been initialized. The output gives us a kubeadm join command that we will need to use later to join our worker node(s) to the master node. So, take note of this command for later.

The output from above also advises us to run several commands as a regular user to start using the Kubernetes cluster. Run those three commands on the master node:

    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config

# <a name="deploy_pod_network"/> Deploy a Pod network (master-only)

The next step is to deploy a pod network. The pod network is used for communication between hosts and is necessary for the Kubernetes cluster to function properly. For this, we will use the Calico pod network. Issue the following two commands on the master node:

    kubectl apply -f https://docs.projectcalico.org/v3.19/manifests/calico.yaml

Depending on your environment, it may take just a few seconds or a minute to bring the entire network up. You can use the kubectl command to confirm that everything is up and ready:

    kubectl get pods --all-namespaces

When all of the STATUS columns show 'Running' then the Pod network has been deployed.

# <a name="joint_cluster"/> Joint the cluster (workers-only)

Now our cluster is ready to have the worker nodes join. Use the kubeadm join command retrieved earlier from the Kubernetes master node initialization output to join your Kubernetes cluster:

    sudo kubeadm join 192.168.1.7:6443 --token 8bfp39.fye7qcfpqap6zlb4 \
    --discovery-token-ca-cert-hash sha256:bed9ff81d4d0fb6e3300c27ce3ea7db39b2c42faa06610dea119c240ddcace82

Back on your Kubernetes master node, confirm that the workers are now part of our Kubernetes cluster with this command:

    kubectl get nodes

This should produce an output similar to the following

    NAME      STATUS   ROLES                  AGE   VERSION
    master    Ready    control-plane,master   81m   v1.21.2 
    worker1   Ready    <none>                 31s   v1.21.2
    worker2   Ready    <none>                 15m   v1.21.2

# <a name="conclusions"/> Conclusions

At this point, you should have a Kubernetes cluster ready to be used for deploying LightEdge. In the next section, we will perform some basic configurations to the cluster prior to starting deploying the mobile network.


