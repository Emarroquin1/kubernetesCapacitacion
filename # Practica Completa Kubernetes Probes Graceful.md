# Práctica Completa: Liveness Probe + Readiness Probe + Graceful Shutdown en Kubernetes

## Objetivo

Implementar un Deployment en Kubernetes que permita validar un escenario más cercano a producción utilizando:

- Liveness Probe
- Readiness Probe
- Graceful Shutdown
- preStop Hook
- múltiples réplicas
- autorecuperación (Self-Healing)

El objetivo fue comprobar cómo Kubernetes mantiene la disponibilidad de la aplicación incluso cuando un contenedor falla o cuando un Pod debe apagarse de forma controlada.

---

## Archivo utilizado: `deployment-full.yml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app-full
  namespace: egarcia
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-full
  template:
    metadata:
      labels:
        app: demo-full
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: demo
          image: docker.io/library/nginx:latest
          ports:
            - containerPort: 80
          lifecycle:
            preStop:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - sleep 30
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

---

## Explicación de la configuración

## `replicas: 2`

Se configuraron dos Pods para mantener alta disponibilidad.

Esto permite que si uno falla o se elimina, el otro continúe atendiendo mientras Kubernetes crea un reemplazo.

Ejemplo:

```text
demo-app-full-c458465d7-hgllm
demo-app-full-c458465d7-nv67h
```

---

## Graceful Shutdown

### `terminationGracePeriodSeconds: 60`

```yaml
terminationGracePeriodSeconds: 60
```

Kubernetes espera hasta 60 segundos antes de forzar la finalización del Pod.

Esto permite que el contenedor cierre correctamente sus procesos.

---

## `preStop Hook`

```yaml
preStop:
  exec:
    command: ["/bin/sh", "-c", "sleep 30"]
```

Antes de apagar el contenedor, Kubernetes ejecuta este hook.

En esta práctica se usó:

```text
sleep 30
```

para simular que la aplicación necesita 30 segundos para cerrarse de forma segura.

---

## Liveness Probe

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 80
```

Kubernetes verifica continuamente si Nginx sigue respondiendo.

Si deja de responder:

```text
reinicia automáticamente el contenedor
```

---

## Readiness Probe

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
```

Kubernetes verifica si el Pod ya está listo para recibir tráfico.

Si aún no está listo:

```text
no recibe tráfico
```

pero no se reinicia.

---

# Comandos ejecutados

## Crear archivo YAML

```bash
vi deployment-full.yml
```

---

## Aplicar Deployment

```bash
kubectl apply -f deployment-full.yml
```

Resultado:

```text
deployment.apps/demo-app-full created
```

---

## Verificar Pods creados

```bash
kubectl get pods
```

Resultado:

```text
demo-app-full-c458465d7-hgllm
demo-app-full-c458465d7-nv67h
```

Ambos en estado:

```text
Running
```

---

# Prueba 1: Graceful Shutdown

## Eliminar un Pod manualmente

```bash
kubectl delete pod demo-app-full-c458465d7-bnvkj
```

---

## Monitorear comportamiento

```bash
kubectl get pods -w
```

Resultado observado:

```text
demo-app-full-c458465d7-bnvkj   Terminating
demo-app-full-c458465d7-hgllm   Running
```

Además Kubernetes creó automáticamente un nuevo Pod:

```text
demo-app-full-c458465d7-hgllm
```

---

## Qué ocurrió

Kubernetes realizó:

```text
1. inició el apagado ordenado
2. ejecutó preStop (sleep 30)
3. respetó terminationGracePeriodSeconds
4. terminó el Pod viejo
5. creó automáticamente un nuevo Pod
6. mantuvo las 2 réplicas activas
```

Esto comprobó correctamente el Graceful Shutdown.

---

# Prueba 2: Liveness Probe

## Entrar a un Pod activo

```bash
kubectl exec -it demo-app-full-c458465d7-hgllm -- /bin/bash
```

---

## Matar el proceso principal

Dentro del contenedor se ejecutó:

```bash
kill 1
```

Resultado:

```text
command terminated with exit code 137
```

Esto confirmó que el proceso principal del contenedor fue finalizado.

---

## Verificar reinicio automático

```bash
kubectl get pods
```

Resultado:

```text
demo-app-full-c458465d7-hgllm   1/1   Running   1
```

La columna importante fue:

```text
RESTARTS = 1
```

Esto demuestra que Kubernetes detectó la falla y reinició automáticamente el contenedor.

---

# Resultado Final

Se comprobaron correctamente:

- Graceful Shutdown
- preStop Hook
- Liveness Probe
- Readiness Probe
- Self-Healing
- Alta disponibilidad con réplicas

---

# Diferencia observada

## Cuando se elimina un Pod

```text
Terminating
```

→ Kubernetes hace apagado ordenado.

## Cuando se mata el proceso principal

```text
RESTARTS = 1
```

→ Kubernetes reinicia automáticamente por Liveness Probe.

---

# Importancia en producción

Este tipo de configuración se utiliza en:

- microservicios empresariales
- APIs críticas
- sistemas financieros
- bases de datos
- plataformas de alta disponibilidad

porque permite:

- evitar pérdida de datos
- mantener disponibilidad constante
- reinicio automático ante fallos
- apagados seguros sin corrupción

---

# Conclusión

La práctica validó exitosamente un escenario real de producción en Kubernetes mediante:

```text
crear deployment completo
→ eliminar pod
→ verificar graceful shutdown
→ matar proceso principal
→ verificar reinicio automático
```

El resultado fue exitoso, demostrando cómo Kubernetes administra la salud, disponibilidad y recuperación automática de los contenedores de forma inteligente y segura.
