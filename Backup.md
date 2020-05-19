# Notes

**Details at [ArgoCD Disaster Recovery](https://argoproj.github.io/argo-cd/operator-manual/disaster_recovery/)**

### Version
```argocd version | grep server``` returns something like  ```argocd-server: v1.3.6+89be1c9``` so the version would be ```v1.3.6```

### Import

```sh
docker run -v ~/.kube:/home/argocd/.kube --rm argoproj/argocd:$VERSION argocd-util export -n argocd > backup.yaml
```
Make sure to pass in the ```-n argocd``` since ArgoCD is installed in the ```argocd``` namespace.   


