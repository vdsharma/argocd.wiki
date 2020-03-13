# Installation

Start with instructions on ArgoCD installation at [ArgoCD Getting Started](https://argoproj.github.io/argo-cd/getting_started)

## Notes 

These are some of the additional comments.

### Access The Argo CD API Server
#### Ingress > Using Haproxy ingress controller > SSL-Passthrough

##### Haproxy annotations for ssl passthrough

```yaml
    ingress.kubernetes.io/ingress.class: haproxy
    ingress.kubernetes.io/ssl-passthrough: enabled
    ingress.kubernetes.io/ssl-redirect: "ON"
```

##### My Ingress config using HaProxy ingress controller 
```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    ingress.kubernetes.io/ingress.class: haproxy
    ingress.kubernetes.io/ssl-passthrough: enabled
    ingress.kubernetes.io/ssl-redirect: "ON"
  name: argocd-service-ingress
  namespace: argocd
spec:
  rules:
  - host: argocd.example.com
    http:
      paths:
      - backend:
          serviceName: argocd-server
          servicePort: http
  tls:
  - hosts:
    - argocd.example.com
    secretName: argocd-secret
status:
  loadBalancer:
    ingress:
    - {}

```









