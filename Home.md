LightEdge is a micro-service-based implementation of the ETSI MEC Architecture. LightEdge is meant to be deployed over a Kubernetes cluster inside a dedicated namespace (can also be the default namespace). LightEdge is released under an APACHE 2.0 License.

LightEdge consists of the following components:

* lightedge-runtime, the nexus LightEdge component. This microservice keeps track of the other active microservices. Each microservice on bootstrap registers with this component making itself available to the rest of the platform. 
* lightedge-upfservice-manager, the UPF microservice in charge of implementing the bump-in-the-wire feature. This has also the following dependencies: `lightedge-upfservice-agent`, `upflib`, and `lightedge-upfservice`

LightEdge has been created by [Roberto Riggio](https://www.robertoriggio.net/).