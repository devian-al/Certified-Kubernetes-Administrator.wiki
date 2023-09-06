# Useful commands

## Labels and Selectors

## Taints and Tolerations

### List taints
```
kubectl get nodes -o json | jq '.items[].spec'
```