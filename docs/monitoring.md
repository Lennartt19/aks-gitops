# Guía de monitoreo

![Cómo se recogen las métricas y los logs](monitoring.svg)

| Pieza | Qué hace |
|---|---|
| <img src="logos/prometheus.svg" alt="" width="24"> Prometheus | Lee y guarda **métricas**: números a lo largo del tiempo |
| <img src="logos/alloy.svg" alt="" width="24"> Alloy | Recoge los logs de los pods y los eventos de Kubernetes |
| <img src="logos/loki.svg" alt="" width="24"> Loki | Guarda esos **logs** y eventos |
| <img src="logos/grafana.svg" alt="" width="24"> Grafana | Muestra todo en paneles |

## Abrir Grafana

No está expuesto a Internet. Abre un túnel y entra en <http://localhost:3000> con el usuario `admin`:

```bash
kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl port-forward service/monitoring-grafana -n monitoring 3000:80
```

## Paneles propios

Están en **Dashboards**. El chart de Prometheus añade otros, con más detalle de Kubernetes. En las capturas, las IP de los visitantes se han sustituido por ejemplos.

### Plataforma AKS - Resumen

Responde a **¿está todo bien?** Muestra nodos, errores, consumo, despliegues, logs y eventos.

![Panel de resumen de la plataforma](grafana-overview.png)

### Tráfico y pods - Detalle

Responde a **¿quién entra, qué pide y quién le contesta?**

![Panel de detalle del tráfico y los pods](grafana-traffic.png)

| Pregunta | Dónde mirar |
|---|---|
| ¿Quién entra? | Origen: IP de los visitantes |
| ¿Qué pide? | Qué piden: rutas |
| ¿Qué recibe? | Qué reciben: códigos de respuesta |
| ¿Qué pod respondió? | A qué pod llegó |
| ¿Qué pasó en una petición concreta? | Últimas 100 peticiones |
| ¿Algún pod va justo de recursos? | Estado y consumo de cada pod |

| Código | Significado |
|---|---|
| 2xx | Correcto |
| 3xx | Redirección o sin cambios |
| 4xx | La petición no era válida o la página no existe |
| 5xx | Falló la aplicación |

Arriba se puede filtrar por aplicación, por pod (solo recursos y logs) y por IP de origen (solo tráfico).

## Investigar un problema

1. **Estado general:** ¿hay algún número en rojo?
2. **Tráfico:** ¿cuándo empezaron los errores?
3. **Despliegues:** ¿hubo una sincronización justo antes?
4. **Eventos:** ¿se reinició o se movió algún pod?
5. **Logs:** ¿qué dice el pod en ese momento?

## Consultas de ejemplo

Se escriben en Grafana, en el menú **Explore**.

Prometheus:

```promql
# Peticiones por segundo a cada servicio
sum by (service) (rate(traefik_service_requests_total[2m]))

# Memoria de cada pod de Orders
sum by (pod) (container_memory_working_set_bytes{namespace="orders", container!=""})
```

Loki:

```logql
# Logs de la aplicación
{namespace="orders"}

# Avisos de Kubernetes
{job="kubernetes-events"} |= "Warning"

# Peticiones que terminaron en error del servidor
{namespace="traefik"} |= "RequestPath" | json | DownstreamStatus >= 500
```

## Cambiar un panel

Los paneles propios están en `platform/monitoring/resources/`. Edítalo en Grafana, exporta su JSON y pégalo en el archivo. Los cambios hechos solo en Grafana se pierden.

## Límites

- **Datos temporales:** se guardan 2 días como máximo y se pierden si se recrea el pod de Prometheus o de Loki, porque no usan discos.
- **Alertas sin aviso:** se ven en Grafana, pero no se envían por correo ni Slack.
- **Sin trazas:** no se ve el recorrido de una petición dentro del código ni sus consultas a PostgreSQL. Haría falta añadir Tempo y OpenTelemetry.
