# UPF-LB

The UPF Load Balancer pod allows to balance the eNB traffic over multiple UPF instances. eNBs can reach it by using its service name. It is composed of two containers:

- Strongswan (IPSec)
- UPF-load-balancer

All the configurations are provided to the containers through environmental variables.

## Strongswan

In this pod, Strongswan is configured as an IPSec server working in tunnel mode, and its clients are the eNBs. 

### Configuration

The UPF-LB common name to be provided to the clients (eNBs)
```
    - name: server_server_id
      value: upf-lb
```
Assign IP addresses to the clients from the "server_client_subnet" subnet  
```
    - name: has_own_subnet
      value: "yes"
```
The IPSec clients subnet, this value has to be consistent with the one provided in the EPC
```
    - name: server_client_subnet
      value: "10.0.1.0\\/24"
```
Credentials for authenticating the clients
```
    - name: server_client_user
      value: enb-user
    - name: server_client_pass
      value: enb-pass
```

## UPF-load-balancer

The container in charge to receive / send traffic from / to the IPSec endpoint within the same pod and encapsulate / decapsulate it for reaching the UPF 

### Configuration

#### Mode
The UPF and UPF-LB share the same docker image since some core components are in common, the "mode" parameter allows the lightedge-upf container to work as a UPF load balancer
```
    - name: mode
      value: upf_lb
```

## Services

There is one service that is associated to the UPF-LB endpoint:

- upf-lb-service

### upf-lb-service

This service exposes the following ports:

- 4500/UDP
- 500/UDP
- 5555/UDP

The first two are needed for IPSec dataplane and controlplane, the latter is related to the udp tunnel between the UPF-LB and the UPF.
