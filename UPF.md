# UPF

The UPF pod is the core component of the local breakout. It is responsible to analyze the S1AP and GTP-U traffic that is passing through it and eject / inject internal / external traffic from / to the core network from / to the MEC platform. It is composed of five containers:

- Strongswan (IPSec)
- UPF
- UPF-Agent
- Mongo
- InfluxDB

All the configurations are provided to the containers through environmental variables.

## Strongswan

In this pod, Strongswan establishes an IPSec tunnel with the EPC, and routes to it all the UPF-LB traffic 

### Configuration

The service name of the EPC, this is the targed IPSec endpoint for the UPF
```
    - name: client_server_address
      value: epc-service
```
The common name of the certificate provided by the EPC
```
    - name: client_server_id
      value: epc
```
The epc headless service name that has to be reached through the IPSec tunnel
```
    - name: client_server_hostname
      value: "epc-service-pod"
```
The IPSec clients subnet, this value has to be consistent with the one provided in the UPF-LB
```
    - name: client_client_subnet
      value: "10.0.1.0\\/24"
```
Credentials for authenticating to the EPC as a client
```
    - name: client_client_user
      value: upf-user
    - name: client_client_pass
      value: upf-pass
```

## UPF

The container in charge to receive / send traffic from / to the IPSec endpoint within the same pod and encapsulate / decapsulate it for reaching the UPF 

### Configuration

The UPF and UPF-LB share the same docker image since some core components are in common, the "mode" parameter allows the lightedge-upf container to work as a UPF
```
    - name: mode
      value: upf
```

The subnet on which the eNBs have bounded their services. With IPSec the bound is always on the IPSec virtual IP, thus the same "server_client_subnet" of the UPF-LB has to be provided
```
    - name: enbs_subnet
      value: "10.0.1.0/24"
```

## UPF Agent

This component manages the whole UPF; it can configure and enforce traffic rules and monitor and report core network related events.   

## MongoDB

The UPF Agent database for the traffic rules. It is possible to provide persistency by mounting a volume in the container.

## InfluxDB

The UPF Agent database for time series. It is possible to provide persistency by mounting a volume in the container.

## Services

There is one service that is associated to the UPF endpoint:

- upf-service

### upf-service

This service exposes the following ports:

- 5555/UDP
- 80/TCP

The first is related to the udp tunnel between the UPF-LB and the UPF, the last is needed for reaching the UPF Agent rest interface and web ui.
