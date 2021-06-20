# Table of Contents
1. [Introduction](#introduction)
2. [Hardware pre-requisites](#hw_pre_requisites)
3. [Software pre-requisites](#sw_pre_requisites)
4. [Conclusions](#conclusions)

# <a name="introduction"/> Introduction

This section just describes the hardware and software pre-requisites to run LightEdge.

# <a name="hw_pre_requisites"/> Hardware pre-requisites

In principle, the whole deployment could be performed on a single-node Kubernetes cluster with a USRP board attached, however, it is not the recommended approach, consequently it is out of the scope of this guide.

The Kubernetes cluster considered for this deployment is composed of three nodes:
- Master: the node which contains the Kubernetes master
- Cloud: the node where the entire platform will be deployed (except for the eNB)
- BaseStation: the node with a USRP board that where the eNB will be deployed 

This configuration has been tested in a lab where each of these nodes is powered by an x86-64 CPU-based Intel NUC. At the moment, the necessary docker images are only available for this architecture. From the networking perspective, there are no particular requirements: a regular switch has been used for providing connectivity among the nodes

# <a name="sw_pre_requisites"/> Software pre-requisites

Ubuntu 20.04 has been used as the operating system for all the nodes, Kubernetes is at 1.17 version, and Flannel has been used as CNI. In principle, there should not be any problems in running LightEdge on different OSs / Kubernetes versions / CNIs

If you want to use the bump-in-the-wire feature (not recommended) there are two additional pre-requisites:

- The IPSec stack installed on the "Cloud" and "BaseStation" nodes. For tunneling the S1AP and GTP-U traffic, IPSec in tunnel mode is used, [these](https://wiki.strongswan.org/projects/strongswan/wiki/KernelModules) are the modules that must be loaded in the kernel. In general, installing Strongswan is enough

- Disable Apparmor (if present). Due to a limitation in the current Strongswan image, Apparmor can interfere with IPSec; the easiest solution for the moment is to completely disable it on the host

   ```
   sudo systemctl stop apparmor
   sudo systemctl disable apparmor
   ```

# <a name="conclusions"/> Conclusions

At this point, you know which are the pre-requisites to run LightEdge. In the next section, we will see how to deploy a two-node Kubernetes cluster from scratch.