
# Welcome to the LightEdge wiki

LightEdge is a standard-compliant implementation of the ETSI MEC Architecture.

# System Architecture

The figure below sketches the LightEdge system architecture. Notice how as of now, the MEC Platform Manager and the MEC Orchestrator are not yet available. The use of the [5G-EmPOWER SD-RAN Controller](http://5g-empower.io/) is optional.

![LightEdge Architecture](https://raw.githubusercontent.com/wiki/lightedge/lightedge.github.io/figures/arch.png)

LightEdge allows UEs to consume applications and services located at the network's edges. LightEdge follows the Bump In The Wire (BITW) architecture proposed by ETSI, thereby placing the MEC host between the RAN and the EPC of the 4G system. This enables the interception and interpretation of UE’s requests and the utilization of applications and services at the edges, rather than routing them to remote locations.

Once a UE issues a request for the virtual IP address of a local MEC application, LightEdge takes over the communication and the UE traffic is steered towards the MEC host. Standard stateful L4 or L7 load balancers (not depicted in the figure to improve readability) can be used to distribute the load among multiple MEC application instances. The UEs thus get served from the local MEC host at the edge.

This approach allows minimizing the changes to the MNO’s existing infrastructure where our proposal can be seamlessly deployed between RAN and EPC as long as access to the S1AP and the S1 interfaces is provided. Re-provisioning of MME pools is also avoided by intercepting relevant UE attachment, detachment, and mobility events using an S1AP Monitor module. This essentially translates into the ability to dynamically track the mapping between UEs and their downstream/upstream TEIDs for multiple bearers. This information is then used by the vGTP module to reconstruct the GTP tunnel between MEC hosts and eNodeB/gNodeB. 

# Deploying LightEdge

This guide assumes you want to deploy the entire platform (including eNodeBs, EPC, the 5G-EmPOWER SD-RAN Controller, and the LightEdge MEC Platform on a Kubernetes cluster.

## Hardware Pre-requisites

## Software Pre-requisites

## Pre-configuring the Kubernetes Cluster

## One-click deployment

# Deploying an Nginx MEC Application

* Describe how to deploy the app
* Describe how to use the UPF service GUI
* Show how to see the latency improvement

# MQTT Broker

* Describe why this is needed
* Show how to access the messages published by the UPF Service
* Show the Sample MQTTSubscriberService application and its GUI

