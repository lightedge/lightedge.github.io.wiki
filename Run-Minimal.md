# Table of Contents
1. [Introduction](#introduction)
2. [Downloading the descriptor](#download)
3. [Executing the descriptor](#execute)
4. [Conclusions](#conclusions)

# <a name="introduction"/> Introduction

This section describes how to run a minimal configuration consisting of just a simple 4G network using the pre-built docker containers made available by the LightEdge project. The network configuration will consist of an Open5GS core network and a single srsRAN-based eNodeB. Please note that this section assumes that all the pod will be executed by a single worker node, so if you Kubernetes deployment has more than a worker you should make sure that only one is active before continuing in this guide. The single Kubernetes node must also be connected to the Ettus B210 device.

# <a name="download"/> Downloading the descriptor

Download the minimal YAML configuration file from the repository in any directory on the cluster master node:

    wget https://raw.githubusercontent.com/lightedge/k8s/main/minimal.yaml

# <a name="execute"/> Executing the descriptor

Apply the configuration using the `apply' command:

    kubectl apply -f minimal.yaml

This will deploy 2 PODs:

* epc, containing 4 containers: open5gs, open5gs-webui, mongodb, and mongo-express. 
* srsenb, containing a single container: srsenb

The configuration also exposes two services:

* epc-mongo-express-service, this exposes the mongo express web dashboard you can use to query the content of the MongoDB database
* epc-open5gs-webui-service, this is the Open5GS web UI you can use to add new subscribers (i.e. SIMs) to the Open5GS configuration

After waiting a few minutes your 4G network should be up and running and you should be able to see the network `Open5GS' on the UE. Please notice that for this to be possible the UE must have a SIM that has been configured to connect to the just deployed network. The PLMNID used in the default configuration is 222/93. The SIM IMSI, Key, and OPC values must also be configured accordingly. The APN has been set to 5glab.

# <a name="conclusions"/> Conclusions

At this point, you should have a working 4G network with basic internet connectivity. In the next section you will see how to deploy and use LightEdge in this basic environment.