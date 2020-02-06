# Tips

## Manual pod scheduling

In order to generalize and abstract from the cluster specific node naming, node selectors in pods are used for referring to worker nodes using role-specific names like "cloud" or "vbs". However, this approach requires an additional cluster configuration where nodes are labeled. To simplify the deployment, it is possible to manually assign pods to node, the scheduling part of the pods changes from:

```
  nodeSelector:
    alias: cloud
```

to:

```
  nodeName: <put your node name here>
```

To get a list of all the cluster node names run:

```
kubectl get nodes
```

## Simple persistency

The extended sample descriptor shows how persistency has been added by relying on a Persistent Volume Claim (PVC) called "cloud-pvc" that is already bounded on a Persistent Volume (PV) in the cluster. There is a simpler approach that does not require the creation and configuration of these objects. In [this section of the official Kubernetes documentation](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath), the "hostpath" volumes are reported and explained also with an example.
