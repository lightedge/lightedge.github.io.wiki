# Table of Contents
1. [Introduction](#introduction)
2. [Downloading the descriptor](#download)
3. [Executing the descriptor](#execute)
4. [Conclusions](#conclusions)

# <a name="introduction"/> Introduction

This section describes how to run a minimal configuration consisting of just a simple 4G network using the pre-built docker containers made available by the LightEdge project. The network configuration will consist of an Open5GS core network and a single srsRAN-based eNodeB. Please note that this section assumes that all the pod will be executed by a single worker node, so if you Kubernetes deployment has more than a worker you should make sure that only one is active before continuing in this guide. The single Kubernetes node must also be connected to the Ettus B210 device.

# <a name="download"/> Downloading the descriptor

Download the minimal YAML configuration file from the repository:

    https://raw.githubusercontent.com/lightedge/k8s/main/minimal.yaml

# <a name="execute"/> Executing the descriptor

# <a name="conclusions"/> Conclusions

At this point, you should have a working 4G network with basic internet connectivity. In the next section you will see how to deploy and use LightEdge in this basic environment.