# GitOps para AKS con Argo CD

Configuración de lo que se ejecuta dentro del clúster de Kubernetes. Argo CD lee este repositorio y mantiene el clúster igual que lo que hay en `main`.

El clúster y la instalación de Argo CD están en [azure-aks-multizone](https://github.com/Lennartt19/azure-aks-multizone).

**Aplicación publicada:** <https://aks-multizone-orders.chilecentral.cloudapp.azure.com> (solo mientras el clúster está encendido)

## Cómo funciona

![Cómo despliega Argo CD el contenido de este repositorio](docs/gitops-flow.svg)

1. Se sube un cambio a `main`.
2. Argo CD lo detecta en unos minutos y lo aplica en el clúster.
3. Si alguien cambia algo a mano en el clúster, Argo CD lo devuelve a lo que dice Git.

![Aplicaciones desplegadas en Argo CD](docs/argocd.png)

## Qué se despliega

| Componente | Para qué sirve | Namespace |
|---|---|---|
| <img src="docs/logos/traefik.svg" alt="" width="24"> Traefik | Recibe el tráfico de Internet y lo reparte entre las aplicaciones | `traefik` |
| <img src="docs/logos/cert-manager.svg" alt="" width="24"> cert-manager | Pide y renueva los certificados HTTPS gratuitos de Let's Encrypt | `cert-manager` |
| <img src="docs/logos/prometheus.svg" alt="" width="24"> <img src="docs/logos/grafana.svg" alt="" width="24"> Prometheus y Grafana | Métricas, alertas y paneles | `monitoring` |
| <img src="docs/logos/loki.svg" alt="" width="24"> Loki | Guarda los logs y los eventos de Kubernetes | `monitoring` |
| <img src="docs/logos/alloy.svg" alt="" width="24"> Alloy | Recoge esos logs y eventos, y los envía a Loki | `monitoring` |
| <img src="docs/logos/node.svg" alt="" width="24"> <img src="docs/logos/postgres.svg" alt="" width="24"> Orders | Aplicación de ejemplo: frontend, backend y PostgreSQL | `orders` |

La versión de cada chart está en su archivo de `applications/`.

## Estructura

| Ruta | Contenido |
|---|---|
| `applications/` | Un archivo por componente: qué instala Argo CD y con qué versión |
| `platform/` | Configuración (`values.yaml`) de cada chart y recursos adicionales |
| `apps/` | YAML de cada aplicación propia |
| `docs/` | Guías, diagramas y capturas |
| `.github/` | Validación automática y avisos de versiones nuevas |

## Desplegar

1. Crea el clúster.
2. Crea las contraseñas. No están en Git, porque este repositorio es público:

   | Secret | Namespace | Lo usan |
   |---|---|---|
   | `database-credentials` | `orders` | Backend y PostgreSQL |
   | `grafana-admin` | `monitoring` | Grafana |

3. Instala Argo CD, que despliega todo lo demás.

Los comandos de cada paso están en la [guía de despliegue](https://github.com/Lennartt19/azure-aks-multizone#despliegue).

## La aplicación Orders

Muestra pedidos de ejemplo e indica qué pod y qué nodo respondieron a cada petición. El código fuente está en [orders-app](https://github.com/Lennartt19/orders-app).

![Recorrido de una petición hasta la aplicación](docs/request-flow.svg)

![Panel de pedidos](docs/orders.png)

| Parte | Pods | Imagen | Recibe |
|---|---|---|---|
| <img src="docs/logos/nginx.svg" alt="" width="24"> Frontend | 2 | `lennartt19/orders-frontend` | Todo, salvo `/api` |
| <img src="docs/logos/node.svg" alt="" width="24"> Backend | 3 | `lennartt19/orders-backend` | Lo que empieza por `/api` |
| <img src="docs/logos/postgres.svg" alt="" width="24"> PostgreSQL | 1 | `postgres` | Solo las consultas del backend |

- **Un solo punto de entrada:** los Service son `ClusterIP`, así que desde Internet solo se llega a través de Traefik.
- **Variables:** las que no son secretas están en `apps/orders/configmap.yaml`.
- **Datos:** se guardan dentro del pod de PostgreSQL. Si se recrea el pod, se pierden.

## Monitoreo

Grafana reúne las métricas, los logs y los eventos de toda la plataforma. Cómo abrirlo, qué muestra cada panel y cómo investigar un problema: [guía de monitoreo](docs/monitoring.md).

![Panel de Grafana con el tráfico y los pods](docs/grafana-traffic.png)

*Las IP de los visitantes son ejemplos: se han sustituido en la captura.*

## Cómo hacer un cambio

1. Edita el archivo y abre un pull request. GitHub Actions comprueba que la configuración de los charts sea válida.
2. Fusiónalo en `main`. Argo CD lo aplica en unos minutos.

| Quiero | Qué hago |
|---|---|
| Publicar otra versión de la aplicación | Cambiar la etiqueta de `image` en `apps/orders/backend.yaml` o `frontend.yaml` |
| Cambiar la cantidad de pods | Cambiar `replicas` en el mismo archivo. PostgreSQL debe quedarse en 1 |
| Actualizar un chart | Cambiar su versión (`targetRevision`) en `applications/` |
| Añadir un componente | Crear `applications/<nombre>.yaml` y `platform/<nombre>/values.yaml` |
| Volver atrás | Revertir el commit con `git revert` |

## Usar otra cuenta u otro nombre

- **Repositorio:** cambia `https://github.com/Lennartt19/aks-gitops.git` en `applications/` y en `kubernetes/argocd/root-application.yaml` del repositorio de infraestructura.
- **Dirección web:** cambia `aks-multizone-orders` en `platform/traefik/values.yaml` y en `apps/orders/ingress.yaml`. Debe ser único en la región de Azure.

## Normas

- Los cambios se hacen aquí, no con `kubectl` ni `helm`: Argo CD deshace los cambios manuales.
- No subas contraseñas ni tokens. Este repositorio es público.

¿Algo no funciona? Consulta la [guía de problemas](docs/troubleshooting.md).

*Los logotipos pertenecen a sus respectivos propietarios.*
