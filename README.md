# GitOps para AKS con Argo CD

Configuración de lo que se ejecuta dentro del clúster de Kubernetes. Argo CD lee este repositorio y mantiene el clúster igual que lo que hay en `main`.

La infraestructura (clúster, red, identidad) y la instalación de Argo CD están en [azure-aks-multizone](https://github.com/Lennartt19/azure-aks-multizone).

## Estructura

| Ruta | Contenido |
|---|---|
| `apps/` | YAML de cada aplicación propia |
| `applications/` | Un archivo por componente: qué instala Argo CD y con qué versión |
| `platform/` | Configuración (`values.yaml`) de cada componente |

## Componentes

| Componente | Para qué sirve |
|---|---|
| Traefik | Ingress Controller: recibe el tráfico de Internet y lo reparte entre las aplicaciones |
| cert-manager | Pide y renueva los certificados HTTPS gratuitos de Let's Encrypt |
| Prometheus y Grafana | Métricas, alertas y paneles |
| Loki y Alloy | Logs de los pods y eventos de Kubernetes: Alloy los recoge y Loki los guarda |
| Orders | Panel de pedidos: frontend, backend y PostgreSQL |

## Cómo hacer un cambio

1. Edita el archivo y abre un pull request. GitHub Actions comprueba que sea válido.
2. Fusiónalo en `main`. Argo CD lo aplica en unos minutos.

Para volver atrás, revierte el commit con `git revert`.

Para añadir un componente, crea `applications/<nombre>.yaml` y `platform/<nombre>/values.yaml`.

## Contraseña de Orders

No está en Git. Se crea a mano, una vez por clúster, antes de desplegar:

```bash
kubectl apply -f apps/orders/namespace.yaml
kubectl create secret generic database-credentials -n orders \
  --from-literal=DB_PASSWORD="$(openssl rand -hex 16)"
```

## Monitoreo

Antes de desplegarlo, crea la contraseña de Grafana, una vez por clúster:

```bash
kubectl create namespace monitoring
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin \
  --from-literal=admin-password="$(openssl rand -hex 16)"
```

Grafana no está expuesto a Internet. Para abrirlo en <http://localhost:3000>, con el usuario `admin`:

```bash
kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
kubectl port-forward service/monitoring-grafana -n monitoring 3000:80
```

Hay dos paneles propios: **Plataforma AKS - Resumen**, con el estado general, y **Tráfico y pods - Detalle**, con el origen, la ruta, la respuesta y el pod de cada petición, además de los recursos de cada pod. Las métricas y los logs se guardan 2 días como máximo y se pierden si se recrean sus pods, porque no usan discos.

## Normas

- Los cambios se hacen aquí, no con `kubectl` ni `helm`: Argo CD deshace los cambios manuales.
- No subas contraseñas ni tokens. Este repositorio es público.
