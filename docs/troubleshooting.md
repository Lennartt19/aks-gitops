# Guía de problemas

Empieza siempre por estos comandos:

```bash
kubectl get applications -n argocd    # ¿Coincide el clúster con Git?
kubectl get pods -A                   # ¿Hay algún pod que no esté en Running?
kubectl describe pod <pod> -n <namespace>    # El motivo aparece al final, en Events
kubectl logs <pod> -n <namespace>
```

## Un pod muestra `CreateContainerConfigError`

Falta un Secret. Créalo con los comandos del [paso 3 del despliegue](https://github.com/Lennartt19/azure-aks-multizone#paso-3-crear-las-contraseñas). El pod arranca solo poco después.

## La aplicación responde 503

El backend no está listo. Suele ocurrir cuando se recrea el pod de PostgreSQL: la base de datos vuelve vacía y el backend solo crea las tablas al arrancar. Reinícialo:

```bash
kubectl rollout restart deployment/backend -n orders
```

## El navegador dice que el certificado no es válido

Tras crear el clúster, el certificado tarda unos minutos. Comprueba su estado:

```bash
kubectl get certificate,challenge -n orders
kubectl describe certificate orders-tls -n orders
```

- **`READY` es `True`:** el certificado está emitido. Recarga la página.
- **Menciona `rateLimited`:** se superó el límite de Let's Encrypt, de 5 certificados iguales cada 7 días. Mientras tanto, usa `letsencrypt-staging` en `apps/orders/ingress.yaml`. El navegador avisará, porque es un certificado de prueba.

## La dirección web no responde

```bash
kubectl get service traefik -n traefik
```

- **`EXTERNAL-IP` es `<pending>`:** Azure aún está creando la IP, o hay un error. Míralo con `kubectl describe service traefik -n traefik`.
- **Menciona que el nombre DNS está en uso:** elige otro, como se explica en [Usar otra cuenta u otro nombre](../README.md#usar-otra-cuenta-u-otro-nombre).

## Un pod se queda en `Pending`

No queda CPU o memoria libre en los nodos. La cuota de Azure no permite añadir más nodos, así que hay que reducir `replicas` o los `requests` de algún componente.

## Mis cambios con `kubectl` desaparecen

Es lo esperado: Argo CD devuelve el clúster a lo que dice Git. Haz el cambio en este repositorio.
