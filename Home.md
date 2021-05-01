# Welcome to the LightEdge wiki

**Please use the sidebar on the right to navigate through this WIKI.**

LightEdge is a standard-compliant micro-service-based implementation of the ETSI MEC Architecture. LightEdge is released under an APACHE 2.0 License.

The LightEdge Operating System consists of the following components (notice how in this wiki we use the term Operating System to refer to the suite of LightEdge components):

* lightedge-runtime, the nexus LightEdge component. This microservice keeps track of the other active microservices. Each microservice on bootstrap registers with this component making itself available to the rest of the platform. It basically implements the ETSI MEC service API.
* lightedge-upfservice-agent, the agent running in each UPF pods running the ``lightedge-upfservice'' component.
* lightedge-upfservice-manager, the UPF microservice in charge of implementing the UPF control path.
* upflib, the C++ UPF library.
* lightedge-upfservice, the Click-based implementation of the UPF data path.
* k8s, some sample Kubernetes YAML descriptors.
* docker, some docker files of the main LightEdge components.

5G-EmPOWER has been created by [Roberto Riggio](https://www.robertoriggio.net/).