# 🚀 Práctica: Rolling Update en Kubernetes (OKE)

## 🎯 Objetivo

Implementar un **Deployment en Kubernetes** utilizando la estrategia **Rolling Update**, permitiendo actualizar una aplicación sin interrupciones del servicio.

---

## 📌 Configuración del Deployment

Se creó un archivo YAML llamado:

```
Deploy-rollingupdate.yaml
```

con la siguiente configuración:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-rolling
  namespace: egarcia
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: demo
          image: docker.io/library/nginx:latest
```

---

## 🚀 Despliegue

Se aplicó el Deployment con el comando:

```bash
kubectl apply -f Deploy-rollingupdate.yaml
```

---

## 🔍 Verificación

Se validó el estado del deployment:

```bash
kubectl get deployment -n egarcia
```

Resultado esperado:

- Se crean **5 réplicas**
- El deployment comienza a levantar los pods progresivamente

Luego se verificaron los pods:

```bash
kubectl get pods -n egarcia
```

Resultado:

- Pods en estado **Running**
- Identificados con nombre `demo-rolling-*`

---

## ⚠️ Problema encontrado

Inicialmente se utilizó:

```yaml
image: nginx:latest
```

lo cual generó el error:

```
ErrImagePull
```

### 🧠 Causa

El clúster no podía resolver correctamente la imagen sin especificar el registry.

---

## ✅ Solución aplicada

Se corrigió la imagen utilizando la ruta completa:

```yaml
image: docker.io/library/nginx:latest
```

Esto permitió que Kubernetes descargara correctamente la imagen desde Docker Hub.

---

## 🔥 Validación final

Después de la corrección:

- ✔ Pods creados correctamente
- ✔ Estado `Running`
- ✔ Deployment activo

---

## 🚀 Prueba de Rolling Update

Se actualizó la imagen del deployment:

```bash
kubectl set image deployment/demo-rolling demo=docker.io/library/nginx:1.25 -n egarcia
```

Se monitoreó el proceso en tiempo real:

```bash
kubectl get pods -n egarcia -w
```

### 🎯 Resultado observado

- Se crean nuevos pods
- Se eliminan pods antiguos gradualmente
- No hay interrupción del servicio

---

## 🔁 Verificación del rollout

```bash
kubectl rollout status deployment/demo-rolling -n egarcia
```

---

## 🧠 Conceptos clave aprendidos

- **Deployment:** permite gestionar aplicaciones en Kubernetes
- **Rolling Update:** actualiza pods sin downtime
- **maxUnavailable:** cantidad máxima de pods que pueden estar inactivos
- **maxSurge:** pods adicionales que pueden crearse durante la actualización
- **ErrImagePull:** error relacionado con descarga de imágenes

---

## 🏁 Conclusión

Se logró implementar correctamente un Deployment con estrategia **Rolling Update**, comprendiendo:

- Despliegue de múltiples réplicas
- Manejo de errores de imágenes
- Actualización progresiva de pods sin interrupción

Esta práctica demuestra cómo Kubernetes permite mantener la disponibilidad de una aplicación durante actualizaciones en producción.
