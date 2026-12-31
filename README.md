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

## Normas

- Los cambios se hacen aquí, no con `kubectl` ni `helm`: Argo CD deshace los cambios manuales.
- No subas contraseñas ni tokens. Este repositorio es público.
