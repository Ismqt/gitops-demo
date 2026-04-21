# gitops-demo 🚀

Demo completo de un flujo **GitOps** usando herramientas de código abierto sobre un clúster Kubernetes local.

## Stack Tecnológico

| Herramienta | Rol |
|---|---|
| **Kind** | Clúster Kubernetes local (Kubernetes in Docker) |
| **Helm** | Empaquetado y gestión del chart de la aplicación |
| **Argo CD** | Operador GitOps — sincroniza el clúster con este repo |
| **Git Daemon** | Servidor Git local para la demo |

## Estructura del Repositorio

```
gitops_repo/
└── my-app/                   # Helm Chart de la aplicación
    ├── Chart.yaml            # Metadata del chart
    ├── values.yaml           # Valores configurables (replicaCount, image, etc.)
    └── templates/
        ├── deployment.yaml   # Deployment de Kubernetes
        └── service.yaml      # Service de Kubernetes
```

## Flujo GitOps Demostrado

1. **Estado inicial**: La aplicación corre con `replicaCount: 1`
2. **Cambio via Git**: Se modifica `values.yaml` → `replicaCount: 3` y se hace commit
3. **Sincronización automática**: Argo CD detecta el cambio en el repo y actualiza el clúster
4. **Resultado**: Kubernetes escala los pods de 1 a 3 réplicas automáticamente

## Evidencia de Sincronización

El commit `fd06468` (`scale replicas to 3`) activó la sincronización automática de Argo CD, escalando la aplicación de 1 a 3 réplicas en el clúster Kind.

## ¿Cómo reproducirlo?

### Prerrequisitos
- Docker Desktop instalado y corriendo
- Kind
- Helm
- kubectl

### Pasos
```bash
# 1. Crear el clúster
kind create cluster --name gitops-cluster

# 2. Instalar Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. Clonar este repo y levantar git daemon
git clone https://github.com/Ismqt/gitops-demo.git
git daemon --reuseaddr --base-path=. --export-all --verbose &

# 4. Aplicar el Application CRD de Argo CD
kubectl apply -f argocd-app.yaml

# 5. Ver la sincronización en la UI de Argo CD
kubectl port-forward svc/argocd-server -n argocd 8081:443
```
