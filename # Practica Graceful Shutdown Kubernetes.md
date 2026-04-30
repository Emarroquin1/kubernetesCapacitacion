# Práctica: Graceful Shutdown en Kubernetes

## Objetivo

Comprobar el funcionamiento de un **Graceful Shutdown (apagado ordenado)** en Kubernetes utilizando un `Deployment`, el hook `preStop` y la propiedad `terminationGracePeriodSeconds`.

El objetivo fue validar que Kubernetes no elimina un Pod de forma inmediata, sino que permite que finalice correctamente sus procesos antes de apagarlo.

---

## ¿Qué es Graceful Shutdown?

Un **Graceful Shutdown** es un cierre controlado de una aplicación o contenedor.

En lugar de terminar el proceso bruscamente, Kubernetes permite que:

- finalice tareas pendientes
- cierre conexiones activas
- guarde información necesaria
- libere recursos correctamente
- termine de forma segura

Esto evita errores, corrupción de datos y pérdida de información.

---

## Archivo utilizado: `deployment-nginx.yml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: demo-app
  namespace: egarcia

spec:
  replicas: 2

  selector:
    matchLabels:
      app: demo

  template:
    metadata:
      labels:
        app: demo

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
```

---

## Explicación de la configuración

### `replicas: 2`

Se configuraron dos Pods para observar cómo Kubernetes reemplaza automáticamente uno cuando es eliminado.

Ejemplo:

```text
demo-app-59b78b8567-flm68
demo-app-59b78b8567-qk4ft
```

---

### `terminationGracePeriodSeconds: 60`

```yaml
terminationGracePeriodSeconds: 60
```

Indica que Kubernetes esperará hasta 60 segundos antes de forzar el apagado del Pod.

Esto permite que el contenedor termine sus procesos correctamente.

---

### `preStop`

```yaml
preStop:
  exec:
    command:
      - /bin/sh
      - -c
      - sleep 30
```

Este hook se ejecuta justo antes de apagar el contenedor.

En esta práctica se usó:

```text
sleep 30
```

para simular que la aplicación necesita 30 segundos para cerrarse correctamente.

---

## Comandos ejecutados

### Crear archivo YAML

```bash
vi deployment-nginx.yml
```

---

### Aplicar Deployment

```bash
kubectl apply -f deployment-nginx.yml
```

Resultado:

```text
deployment.apps/demo-app created
```

---

### Verificar Pods creados

```bash
kubectl get pods
```

Resultado:

```text
demo-app-59b78b8567-flm68
demo-app-59b78b8567-qk4ft
```

Ambos en estado:

```text
Running
```

---

## Prueba de Graceful Shutdown

### Eliminar manualmente un Pod

```bash
kubectl delete pod demo-app-59b78b8567-flm68
```

Resultado:

```text
pod "demo-app-59b78b8567-flm68" deleted
```

---

### Monitorear el comportamiento

```bash
kubectl get pods -w
```

Resultado observado:

```text
demo-app-59b78b8567-flm68   Terminating
demo-app-59b78b8567-7pvg9   Running
```

---

## Qué ocurrió

Kubernetes realizó el siguiente proceso:

```text
1. envió señal de apagado al Pod
2. ejecutó el hook preStop
3. esperó 30 segundos (sleep 30)
4. respetó terminationGracePeriodSeconds
5. terminó el Pod viejo
6. creó automáticamente un nuevo Pod
```

Esto demuestra que el apagado fue ordenado y no inmediato.

---

## Resultado Final

Se comprobó correctamente el funcionamiento del **Graceful Shutdown**.

El Pod pasó primero a estado:

```text
Terminating
```

antes de ser eliminado completamente.

Esto confirma que Kubernetes permitió un cierre controlado antes de destruir el contenedor.

---

## Importancia en producción

Esta práctica es fundamental en aplicaciones como:

- bases de datos
- APIs críticas
- sistemas financieros
- microservicios empresariales
- servidores con sesiones activas

porque evita:

- pérdida de datos
- corrupción de procesos
- desconexiones abruptas
- errores de transacción

---

## Conclusión

La práctica confirmó que Kubernetes puede realizar apagados ordenados mediante:

- `preStop`
- `terminationGracePeriodSeconds`
- autorecuperación del Deployment

La prueba consistió en:

```text
crear deployment
→ eliminar un pod
→ observar estado Terminating
→ verificar creación automática del nuevo pod
```

El resultado fue exitoso, demostrando el funcionamiento correcto del **Graceful Shutdown** dentro del clúster Kubernetes.
