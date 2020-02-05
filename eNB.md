# eNB

The eNB pod allows to create a base station on top of a generic node with a proper RF device attached. It is composed of two containers:

- Strongswan (IPSec)
- SrsLTE eNB

All the configurations are provided to the containers through environmental variables.

## Strongswan

In this pod, Strongswan establishes an IPSec tunnel with the UPF Load Balancer, which is the next hop of the S1AP / GTP-U traffic; once it is ready, the eNB binds on the virtual IPSec interface.

### Configuration

The service name of the UPF Load Balancer, this is the targed IPSec endpoint for the eNB
```
    - name: client_server_address
      value: upf-lb-service
```
The common name of the certificate provided by the UPF Load Balancer
```
    - name: client_server_id
      value: upf-lb
```
The epc headless service name that has to be reached through the IPSec tunnel
```
    - name: client_server_hostname
      value: "epc-service-pod"
```
Let the IPSec server instance provide a virtual IP address
```
    - name: client_client_ip
      value: "%config"
```
Credentials for authenticating to the UPF Load Balancer as a client
```
    - name: client_client_user
      value: enb-user
    - name: client_client_pass
      value: enb-pass
```

## SrseNB

This container has installed in it srslte and the UHD drivers for interfacing with an USRP.

###Configuration

Specify that an Ipsec tunnel has to be used for reaching the EPC (the same docker image can also be used without this feature)
```
    - name: ipsec
      value: "yes"
```

This container is shipped with the [Empower eNB Agent](https://github.com/5g-empower/empower-enb-agent) for managing the LTE RAN. If this value is set to "yes", the container waits for a service called "runtime-service" and it will configure its ip address in the eNB configuration file.
```
    - name: empower_controller
      value: "no"
```   

####Others
Other parameters that are strictly related to the RAN are:

| Parameter Name  | Default value
| :-------------: |:-------------:|
| enb_id          | 0x19B         | 
| cell_id         | 0x03          | 
| phy_cell_id     | 3             | 
| tac             | 0x0001        | 
| phy_cell_id     | 3             | 
| mcc             | 222           | 
| mnc             | 93            | 
| n_prb           | 25            | 
| dl_earfcn       | 3400          |
