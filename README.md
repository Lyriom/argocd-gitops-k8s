# Despliegue de una aplicación con Argo CD y Kubernetes (GitOps)

Despliegue automatizado de una aplicación web en Kubernetes usando **Argo CD**.
Este repositorio es la **fuente de verdad**: Argo CD vigila la carpeta `k8s/` y
sincroniza automáticamente cualquier cambio con el clúster.

## Estructura

```
.
├── k8s/                      # Manifiestos que sincroniza Argo CD
│   ├── deployment.yml        # Deployment: 2 réplicas, labels/selectors, requests/limits, puerto 80
│   ├── service.yml           # Service NodePort (80 -> 80, nodePort 30080)
│   └── hpa.yml               # HPA: min 2, max 5, CPU objetivo 50 %
├── argocd/
│   └── application.yml       # Aplicación de Argo CD (Automated Sync + prune + selfHeal)
├── cluster/
│   └── kind-config.yml       # Clúster local kind con el puerto 30080 mapeado al host
└── load-test/
    └── load-generator.yml    # Generador de carga para probar el HPA
```

## Recursos

| Recurso | Configuración |
|---|---|
| Deployment `web-app` | Imagen `nginxdemos/hello`, 2 réplicas iniciales, selector `app: web-app`, requests 50m CPU / 32Mi, limits 200m CPU / 128Mi, `containerPort: 80`, probes de readiness y liveness |
| Service `web-app-svc` | `type: NodePort`, `port: 80`, `targetPort: 80`, `nodePort: 30080`, selector `app: web-app` |
| HPA `web-app-hpa` | `minReplicas: 2`, `maxReplicas: 5`, CPU `averageUtilization: 50`, apunta al Deployment `web-app` |
| Application `web-app` (Argo CD) | `repoURL` de este repo, `path: k8s`, `targetRevision: main`, `automated: {prune, selfHeal}`, `CreateNamespace=true` |

> **HPA + Argo CD:** el HPA cambia `spec.replicas` del Deployment. Para que el
> self-heal de Argo CD no lo revierta a 2, la Application usa
> `ignoreDifferences` sobre `/spec/replicas` junto con `RespectIgnoreDifferences=true`.

## Cómo reproducirlo

```bash
# 1. Clúster local (kind sobre Docker)
kind create cluster --config cluster/kind-config.yml

# 2. Metrics Server (necesario para el HPA). En kind hace falta --kubelet-insecure-tls
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# 3. Argo CD
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443   # UI en https://localhost:8080

# 4. Crear la aplicación en Argo CD
kubectl apply -f argocd/application.yml

# 5. Verificar
kubectl -n web-app get deploy,svc,hpa,pods
curl http://localhost:30080

# 6. Prueba de carga del HPA
kubectl apply -f load-test/load-generator.yml
kubectl -n web-app get hpa web-app-hpa -w
kubectl delete -f load-test/load-generator.yml
```

## Flujo GitOps

1. Se modifica un manifiesto en `k8s/` y se hace `git push` a `main`.
2. Argo CD detecta el nuevo commit (sondeo cada ~3 min, o *Refresh* manual).
3. Con **Automated Sync** aplica el cambio en el clúster sin intervención manual.
4. Si alguien modifica o borra un recurso a mano, **selfHeal** lo restaura al estado del repositorio.
