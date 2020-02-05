
# Welcome to the LightEdge wiki

LightEdge is a standard-compliant implementation of the ETSI MEC Architecture.

# System Architecture

The figure below sketches the LightEdge system architecture. Notice how as of now, the MEC Platform Manager and the MEC Orchestrator are not yet available. The use of the [5G-EmPOWER SD-RAN Controller](http://5g-empower.io/) is optional.

![LightEdge Architecture](https://raw.githubusercontent.com/wiki/lightedge/lightedge.github.io/figures/arch.png)

LightEdge allows UEs to consume applications and services located at the network's edges. LightEdge follows the Bump In The Wire (BITW) architecture proposed by ETSI, thereby placing the MEC host between the RAN and the EPC of the 4G system. This enables the interception and interpretation of UE’s requests and the utilization of applications and services at the edges, rather than routing them to remote locations.

Once a UE issues a request for the virtual IP address of a local MEC application, LightEdge takes over the communication and the UE traffic is steered towards the MEC host. Standard stateful L4 or L7 load balancers (not depicted in the figure to improve readability) can be used to distribute the load among multiple MEC application instances. The UEs thus get served from the local MEC host at the edge.

This approach allows minimizing the changes to the MNO’s existing infrastructure where our proposal can be seamlessly deployed between RAN and EPC as long as access to the S1AP and the S1 interfaces is provided. Re-provisioning of MME pools is also avoided by intercepting relevant UE attachment, detachment, and mobility events using an S1AP Monitor module. This essentially translates into the ability to dynamically track the mapping between UEs and their downstream/upstream TEIDs for multiple bearers. This information is then used by the vGTP module to reconstruct the GTP tunnel between MEC hosts and eNodeB/gNodeB. 

# Deploying LightEdge

This guide assumes you want to deploy the entire platform (including eNodeBs, EPC, the 5G-EmPOWER SD-RAN Controller, and the LightEdge MEC Platform on a healthy Kubernetes cluster.

## Hardware Pre-requisites

In principle, the whole deployment could be performed on a single-node Kubernetes cluster with an USRP board attached, however it is not the recommended approach, consequently it is out of the scope of this guide.

The Kubernetes cluster considered for this deployment is composed by three nodes:
- Master: the node which contains the Kubernetes control plane
- Cloud: the node where the entire platform will be deployed (except for the eNB)
- BaseStation: the node with an USRP board which hosts the eNB

This configuration has been tested in a lab where each of these nodes is powered by an x86-64 CPU based Intel NUC7I7BNH. At the moment, the LightEdge docker images are only available for this architecture.
From the networking perspective there are not particular requirements: a regular switch has been used for providing connectivity among the nodes

## Software Pre-requisites

In this demo, Ubuntu 18.04 has been used as operating system for all the nodes, the Kubernetes cluster is at the 1.14 version and Flannel has been used as CNI.

In principle, there should not be any problems in running LightEdge on different OSs / cluster versions / CNIs

The only pre-requisites are:
- The IPSec stack installed on the "Cloud" and "BaseStation" nodes:

     For tunnelling the S1AP and GTP-U traffic, IPSec in tunnel mode is used, [these](https://wiki.strongswan.org/projects/strongswan/wiki/KernelModules) are the modules that must be loaded in the kernel. In general, installing Strongswan is enough

- Disable Apparmor (if present):
   
   Due to a limitation in the current Strongswan image, Apparmor can interfere with IPSec; the easiest solution for the moment is to completely disable it on the host
   ```
   sudo systemctl stop apparmor
   sudo systemctl disable apparmor
   ```

## Pre-configuring the Kubernetes Cluster

Note: these steps are not mandatory, please check the Tips page for more information

In order to generalize the node names in the cluster, the Kubernetes node labeling feature is exploited; in particular:

- "Cloud" is labeled as "alias": "cloud"

   ```kubectl label nodes <your-node-name> alias=cloud```
   
- "BaseStation" is labeled as "alias": "vbs1"

   ```kubectl label nodes <your-node-name> alias=vbs1```
   
 There are no requirements on where the pods are scheduled, these can span across multiples nodes, however in this example we aim at having the solely eNB pod on the BaseStation node and all the other pods in the Cloud node.
 
 Some LightEdge components rely on database for storing data: e.g. the EPC sim users, the UPF Manager configuration... each one of these pods comprises a MongoDB container. By default, once the LightEdge deployment is deleted, the data stored on the MongoDB databases is lost. In order to add [persistency](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), please refer to the official documentation and choose a solution; alternatively, the Tips page provides instructions for a very simple configuration for storing data on the hosting node  

## One-click deployment

At the moment, two sample descriptors are provided in the [k8s repository](https://github.com/lightedge/k8s): a minimal and an extended one; the first is meant to be used in the beginning for checking whether the cluster is healthy, the hardware equipment is functional / supported (especially for the eNBs)... while the second should be tested once some know-how has already been acquired.
The minimal descriptor, as the name suggests, lacks of several features, including:
- IPSec, thus the UPF, UPF Load Balancer and UPF Agent
- Persistent storage, in any form
- Some parameters provided to pods in order to customize and add feature / improvements to the deployment

Once the minimal descriptor has been successfully instantiated, and an UE has managed to connect and reaches the lab network / the Internet, it is possible to move to the extended descriptor.

# Deploying an Nginx MEC Application

* Describe how to deploy the app
* Describe how to use the UPF service GUI
* Show how to see the latency improvement

# MQTT Broker

* Describe why this is needed
* Show how to access the messages published by the UPF Service
* Show the Sample MQTTSubscriberService application and its GUI

