# Useful commands
### Pod creation
```
kubectl run podname --image=imagename --dry-run=client -o yaml >
```
### create [deployment](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/) using `kubectl`
```
k create deploy deploymentname --image=imagename --replicas=3
```
### show labels
```
k get nodes --show-labels
```
## Labels and Selectors

## Taints and Tolerations

#### list taints

#### get pods on a specific node
```
k get pods -A -o wide --field-selector spec.nodeName=node01
```
```
kubectl get nodes -o json | jq '.items[].spec.taints'
```
#### remove taints
```
kubectl taint nodes node1 key1=value1:NoSchedule-
```
if key=value format is unavailable then copy the value as is and add `-` at the end

Example
```
Taints:             node-role.kubernetes.io/control-plane:NoSchedule
Unschedulable:      false
Lease:
  HolderIdentity:  controlplane
  AcquireTime:     <unset>
  RenewTime:       Wed, 06 Sep 2023 14:58:49 -0400
Conditions:
  Type                 Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----                 ------  -----------------                 ------------------                ------                       -------
  NetworkUnavailable   False   Wed, 06 Sep 2023 14:14:07 -0400   Wed, 06 Sep 2023 14:14:07 -0400   FlannelIsUp                  Flannel is running on this node
  MemoryPressure       False   Wed, 06 Sep 2023 14:55:07 -0400   Wed, 06 Sep 2023 14:13:38 -0400   KubeletHasSufficientMemory   kubelet has sufficient memory available
```
remove taint syntax 

```
k taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
```
## Node Affinity
