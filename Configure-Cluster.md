# Table of Contents
1. [Introduction](#introduction)
2. [Assigning node aliases](#node_aliases)
3. [Conclusions](#conclusions)

# <a name="introduction"/> Introduction

This section describes how to configure the Kubernetes cluster you just deployed to deploy LightEdge.

# <a name="node_aliases"/> Assigning node aliases

The srsRAN eNodeB we will later deploy in this guide requires a USRP B210 board as RF frontend in order to start. This means that we cannot let Kubernetes schedule the srsRAN eNodeB container on any node.

We will then label the two worker nodes in the network in order to be able to distinguish among them when deploying our pods. In particular, we distinguish between:

1. One `core` node where all the components used in this guide will be deployed. We will label this node as `core`.

2. One or more `ran` nodes where the srsRAN eNodeB(s) will be deployed. We will label these nodes as `enbX`.

You can implement this by running on the master node the following commands 

    kubectl label nodes worker1 alias=core
    kubectl label nodes worker2 alias=enb1

This assumes that the USRP B210 has been connected to the node `worker2`. 

# <a name="conclusions"/> Conclusions

At this point, you should have a healthy Kubernetes cluster ready to be used for deploying LightEdge. In the next section, we will see how to deploy a fully working mobile network using srsRAN and Open5GS.