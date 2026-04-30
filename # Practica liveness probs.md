# Práctica: Liveness Probe en Kubernetes

## Objetivo

Comprobar el funcionamiento de una **Liveness Probe** en Kubernetes y verificar cómo el clúster detecta automáticamente cuando un contenedor deja de funcionar correctamente para reiniciarlo sin intervención manual.

---

## ¿Qué es una Liveness Probe?

Una **Liveness Probe** es un mecanismo de verificación que Kubernetes utiliza para saber si un contenedor sigue realmente sano y funcionando correctamente.

No basta con que el proceso esté encendido; Kubernetes valida si la aplicación realmente responde.

Si la verificación falla:

```text
Kubernetes reinicia automáticamente el contenedor
```

Esto ayuda a evitar:

- aplicaciones congeladas
- servicios que no responden
- APIs bloqueadas
- contenedores “vivos” pero inutilizables

---

## Archivo utilizado: `deployment-liveness.yml`

```yaml
failureThreshold: 3
```

---

## Explicación de la configuración

### `httpGet`

```yaml
httpGet:
  path: /
  port: 80
```

Kubernetes hace una petición HTTP al contenedor en:

```text
http://pod-ip:80/
```

Si Nginx responde correctamente, el contenedor se considera sano.

Si no responde, la verificación falla.

---

### `initialDelaySeconds: 10`

```yaml
initialDelaySeconds: 10
```

Kubernetes espera 10 segundos después de iniciar el contenedor antes de comenzar las validaciones.

---

### `periodSeconds: 5`

```yaml
periodSeconds: 5
```

La verificación se ejecuta cada 5 segundos.

---

### `failureThreshold: 3`

```yaml
failureThreshold: 3
```

Si falla 3 veces consecutivas, Kubernetes reinicia el contenedor.

---

## Comandos ejecutados

### Crear archivo YAML

```bash
vi deployment-liveness.yml
```

---

### Aplicar Deployment

```bash
kubectl apply -f deployment-liveness.yml
```

Resultado:

```text
deployment.apps/demo-liveness created
```

---

### Verificar Deployment

```bash
kubectl get deployments
```

Resultado:

```text
demo-liveness   0/1
```

Luego pasó a:

```text
1/1
```

---

### Verificar Pod

```bash
kubectl get pods
```

Resultado:

```text
demo-liveness-56c88ffb9c-rrllh
```

Estado:

```text
Running
```

---

## Prueba de Liveness Probe

### Entrar al contenedor

```bash
kubectl exec -it demo-liveness-56c88ffb9c-rrllh -- /bin/bash
```

---

### Matar el proceso principal

Dentro del contenedor se ejecutó:

```bash
kill 1
```

Esto terminó el proceso principal del contenedor (PID 1), provocando que Nginx dejara de funcionar.

Resultado:

```text
command terminated with exit code 137
```

Esto confirmó que el proceso principal fue finalizado correctamente.

---

## Verificación del reinicio automático

Se ejecutó:

```bash
kubectl get pods
```

Resultado observado:

```text
demo-liveness-56c88ffb9c-rrllh   1/1   Running   1
```

La columna importante fue:

```text
RESTARTS = 1
```

Esto demuestra que Kubernetes detectó el fallo y reinició automáticamente el contenedor.

---

## Qué ocurrió internamente

Kubernetes realizó este proceso:

```text
1. la Liveness Probe dejó de recibir respuesta
2. detectó que el contenedor ya no estaba sano
3. alcanzó el failureThreshold
4. reinició automáticamente el contenedor
```

Todo esto ocurrió sin intervención manual.

---

## Resultado Final

La práctica confirmó correctamente el funcionamiento de la **Liveness Probe**.

Esto demuestra que:

```text
si una aplicación falla,
Kubernetes puede detectarlo
y reiniciarla automáticamente
```

---

## Importancia en producción

Esta funcionalidad es crítica en:

- microservicios
- APIs empresariales
- servidores web
- aplicaciones financieras
- sistemas de alta disponibilidad

porque permite mantener los servicios activos incluso cuando un proceso interno falla.

---

## Conclusión

La práctica validó exitosamente el comportamiento de la Liveness Probe mediante:

```text
crear deployment
→ aplicar livenessProbe
→ matar proceso principal
→ verificar reinicio automático
```

El resultado fue exitoso, demostrando que Kubernetes supervisa continuamente la salud de los contenedores y puede recuperarlos automáticamente cuando dejan de responder correctamente.
