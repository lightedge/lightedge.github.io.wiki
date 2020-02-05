# EPC

The EPC pod provides an Open5gs installation; UPFs can reach it by using its service name. It is composed of four containers:

- Strongswan (IPSec)
- Open5gs
- Open5gs Web UI
- MongoDB

All the configurations are provided to the containers through environmental variables.

## Strongswan

In this pod, Strongswan is configured as an IPSec server working in tunnel mode, where its only clients are the UPFs. 

### Configuration

The EPC common name to be provided to the clients (UPFs)
```
    - name: server_server_id
      value: epc
```
The IPSec clients subnet, this value has to be consistent with the one provided in the UPF Load Balancer, since it is the latter that assigns IP addresses in this range to the eNBs
```
    - name: server_client_subnet
      value: "10.0.1.0\\/24"
```
Let the IPSec server instance to provide an IP address for the IPSec interface
```
    - name: client_client_ip
      value: "%config"
```
Credentials for authenticating the clients
```
    - name: client_client_user
      value: upf-user
    - name: client_client_pass
      value: upf-pass
```

## Open5gs

THe core component of open5gs. This docker image comes with two APN preconfigured:

- 5glab
- 5glab2

The first is associated with an UE poll in the 10.10.0.0/16 range, while the second in the 10.20.0.0/16 range. Also, the preconfigured PLMN ids are 222/93, 222/94, 222/95, all of them with TAC=1. At the moment, it is required to edit the docker image in order change these parameters.

Packets leaving / entering the core network are subjected to a PAT using the network namespaced container ip address, that enables UE traffic to be properly handled by the Kubernetes cluster network as well as other external networks, including the Internet. 

### Configuration

If set to "yes", it specifies to Open5gs that UE primary dns servers are supposed to be configured with the Kubernetes cluster dns server, instead of the default one (8.8.8.8). This configuration enables UEs to consume cluster services as if they were pods. The secondary dns server is fixed to 8.8.4.4
```
    - name: k8s_dns
      value: "yes"
```

## Open5gs Web UI

The GUI of open5gs for managing accounts and UE subscriptions. The default credentials are:
- user: admin
- pass: 1423

## MongoDB

The open5gs database for accounts and UE subscriptions. It is possible to provide persistency by mounting a volume in the container.

## Services

There are two services that are associated to the EPC endpoint:

- epc-service
- epc-service-pod

### epc-service

This service exposes the following ports:

- 4500/UDP
- 500/UDP
- 80/TCP

The first two are needed for IPSec dataplane and controlplane, the latter for reaching the open5gs web ui.

### epc-service-pod

This is a [Kubernetes headless service](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) that is different from all the others used for the LightEdge deployment, and it is required for the IPSec-based local breakout and for allowing the S1AP traffic when IPSec is not deployed. 
