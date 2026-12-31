# GitOps para AKS con Argo CD

Configuración de lo que se ejecuta dentro del clúster de Kubernetes. Argo CD lee este repositorio y mantiene el clúster igual que lo que hay en `main`.

La infraestructura (clúster, red, identidad) y la instalación de Argo CD están en [azure-aks-multizone](https://github.com/Lennartt19/azure-aks-multizone).

## Estructura

| Ruta | Contenido |
|---|---|
| `applications/` | Un archivo por componente: qué instala Argo CD y con qué versión |
| `platform/` | Configuración (`values.yaml`) de cada componente |

## Componentes

| Componente | Para qué sirve |
|---|---|
| Traefik | Ingress Controller: recibe el tráfico de Internet y lo reparte entre las aplicaciones |

## Cómo hacer un cambio

1. Edita el archivo y abre un pull request. GitHub Actions comprueba que sea válido.
2. Fusiónalo en `main`. Argo CD lo aplica en unos minutos.

Para volver atrás, revierte el commit con `git revert`.

Para añadir un componente, crea `applications/<nombre>.yaml` y `platform/<nombre>/values.yaml`.

## Normas

- Los cambios se hacen aquí, no con `kubectl` ni `helm`: Argo CD deshace los cambios manuales.
- No subas contraseñas ni tokens. Este repositorio es público.
