LightEdge is a microservice-based implementation of the ETSI MEC Architecture. LightEdge is meant to be deployed over a Kubernetes cluster inside a dedicated namespace (can also be the default namespace). LightEdge is released under an APACHE 2.0 License.

LightEdge consists of the following components:

* lightedge-runtime, the nexus LightEdge component. This microservice keeps track of the other active microservices. Each microservice on bootstrap registers with this component making itself available to the rest of the platform. 
* lightedge-rniservice-mananger, the microservice implementing the Radio Network Information Service (RNIS). Together with [5G-EmPOWER](http://5g-empower.github.io) it allows MEC apps to obtain information about the RAN.
* lightedge-upfservice-manager, the UPF microservice in charge of implementing the bump-in-the-wire feature. This has also the following dependencies: `lightedge-upfservice-agent`, `upflib`, and `lightedge-upfservice`

This wiki contains all the necessary documentation to deploy and use LightEdge. The documentation assumes that you want to deploy a fully working mobile network using srsRAN and Open5GS and use LightEdge to provide MEC services as well as to deploy MEC applications.

This wiki has the following sections:

1. Deploying LightEdge, this section describes the entire process of deploying LightEdge starting from the deployment and configuration of a three-node Kubernetes cluster. The section has the following subsections:

    1. [Pre-requisites](Pre-requisites), the hardware and software pre-requisites to run LightEdge

    2. [Installing Kubernetes](Installing-Kubernetes), how to install a complete Kubernetes cluster

    3. [Configuring the cluster](Configure-Cluster), how to configure the cluster to run LightEdge

    4. [Running the minimal version](Run-Minimal), how to run just a minimal configuration with just 4G connectivity

LightEdge has been created by [Roberto Riggio](https://www.robertoriggio.net/).