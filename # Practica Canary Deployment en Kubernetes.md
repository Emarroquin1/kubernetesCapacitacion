# 🚀 Práctica: Canary Deployment en Kubernetes (Fase 1)

## 🎯 Objetivo

Implementar la estrategia **Canary Deployment**, desplegando dos versiones de una aplicación y distribuyendo el tráfico de forma proporcional entre ellas.

---

## 📌 Archivo utilizado

```bash
canary-deployment.yaml
```

---

## 📦 Configuración del YAML

Se definieron dos deployments:

---

### 🔵 Deployment principal (versión estable)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-canary
  namespace: egarcia
spec:
  replicas: 4
  selector:
    matchLabels:
      app: demo
      version: v1
  template:
    metadata:
      labels:
        app: demo
        version: v1
    spec:
      containers:
        - name: demo
          image: docker.io/library/nginx:1.21
```

---

### 🟢 Deployment Canary (nueva versión)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-canary-v2
  namespace: egarcia
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo
      version: v2
  template:
    metadata:
      labels:
        app: demo
        version: v2
    spec:
      containers:
        - name: demo
          image: docker.io/library/nginx:1.22
```

---

## 🚀 Despliegue

Se aplicó la configuración con:

```bash
kubectl apply -f canary-deployment.yaml
```

Resultado:

```text
deployment.apps/demo-canary created
deployment.apps/demo-canary-v2 created
```

---

## 🔍 Verificación

Se validó el estado de los pods:

```bash
kubectl get pods -n egarcia
```

---

## 🎯 Resultado obtenido

Se observaron pods en estado **Running**:

```text
demo-canary-xxxxx      Running
demo-canary-xxxxx      Running
demo-canary-xxxxx      Running
demo-canary-xxxxx      Running
demo-canary-v2-xxxxx   Running
```

---

## ⚖️ Distribución de tráfico (conceptual)

| Versión      | Pods | Porcentaje aproximado |
| ------------ | ---- | --------------------- |
| v1 (estable) | 4    | 80%                   |
| v2 (canary)  | 1    | 20%                   |

---

## 🧠 Conceptos aprendidos

- Se pueden ejecutar múltiples versiones de una aplicación simultáneamente
- El tráfico se distribuye según la cantidad de pods
- Canary permite probar nuevas versiones con menor riesgo
- Kubernetes gestiona automáticamente las réplicas

---

## 🏁 Estado actual

| Componente         | Estado                 |
| ------------------ | ---------------------- |
| Deployment v1      | ✔ Running              |
| Deployment v2      | ✔ Running              |
| Pods               | ✔ Activos              |
| Control de tráfico | ❌ Aún no implementado |

---

## 🔥 Conclusión

Se completó la implementación inicial de **Canary Deployment**, logrando desplegar dos versiones de una aplicación en paralelo.

Esto permite validar nuevas versiones con una pequeña porción del tráfico antes de realizar un despliegue completo en producción, reduciendo riesgos y mejorando la estabilidad del sistema.
