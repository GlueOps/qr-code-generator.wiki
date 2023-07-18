To create a Kubernetes deployment using Helm charts, run the following commands:
```bash
$ helm install qr-code-generator . --create-namespace -n glueops-core-qr-code-generator 
```

- Upgrade configurations
- 
```bash
$ helm upgrade qr-code-generator . -n glueops-core-qr-code-generator
```

## Debugging

- To view all namespaces

```bash
$ helm list -A
```

- View manifests in specific namespace

```bash
$ kubectl get all -n <name-space>
```

- Fetch specific manifest in all namespaces

```bash
$ kubectl get ingress -A
```

- Get specific manifest (ingress) from specific namespace

```bash
$ kubectl get ingress/<name> -n <name-space>
```

- View changes in configuration

```bash
$ helm diff upgrade qr-code-generator . -n glueops-core-qr-code-generator
```

- Render a well formatted manifest

```bash
$ helm template qr-code-generator . -n glueops-core-qr-code-generator
```

- See if the newly setup cluster is available over the internet

```bash
$ dig +trace <value-of-host-in-ingress.yaml-file>
```

- Describe an application
```bash
kubectl describe applications/<name> -n <name-space>
```