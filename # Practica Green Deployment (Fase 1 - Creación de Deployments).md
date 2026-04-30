# 🚀 Práctica: Blue/Green Deployment (Fase 1 - Creación de Deployments)

## 🎯 Objetivo

Implementar la primera fase de la estrategia **Blue/Green Deployment**, creando dos versiones de una aplicación (Blue y Green) dentro del clúster de Kubernetes.

---

## 📌 Archivo utilizado

```bash
bluegreen-deployment.yaml
```

---

## 📦 Configuración del YAML

Se definieron dos deployments dentro del mismo archivo:

### 🔵 Deployment Blue (versión actual)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-blue
  namespace: egarcia
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
      version: blue
  template:
    metadata:
      labels:
        app: demo
        version: blue
    spec:
      containers:
        - name: demo
          image: docker.io/library/nginx:1.21
```

---

### 🟢 Deployment Green (nueva versión)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-green
  namespace: egarcia
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
      version: green
  template:
    metadata:
      labels:
        app: demo
        version: green
    spec:
      containers:
        - name: demo
          image: docker.io/library/nginx:1.22
```

---

## 🚀 Despliegue

Se aplicó el archivo YAML con el siguiente comando:

```bash
kubectl apply -f bluegreen-deployment.yaml
```

---

## 🔍 Verificación

Se validó la creación de los deployments:

```bash
kubectl get deployment -n egarcia
```

También se verificaron los pods:

```bash
kubectl get pods -n egarcia
```

---

## 🎯 Resultado obtenido

Se observaron los siguientes pods en estado **Running**:

```text
demo-blue-xxxxx    Running
demo-blue-xxxxx    Running
demo-green-xxxxx   Running
demo-green-xxxxx   Running
```

Esto indica que:

- ✔ El deployment **Blue** fue creado correctamente
- ✔ El deployment **Green** fue creado correctamente
- ✔ Ambas versiones están activas simultáneamente

---

## 🧠 Conceptos aprendidos

- Un **Deployment** permite gestionar múltiples réplicas de una aplicación
- Se pueden tener **dos versiones activas al mismo tiempo**
- El uso de **labels (`version: blue / green`)** permite diferenciar entornos
- Kubernetes crea automáticamente los pods según la cantidad de réplicas

---

## 🏁 Estado actual

| Componente         | Estado                 |
| ------------------ | ---------------------- |
| Deployment Blue    | ✔ Running              |
| Deployment Green   | ✔ Running              |
| Pods               | ✔ Activos              |
| Control de tráfico | ❌ Aún no implementado |

---

## 🔥 Conclusión

Se completó exitosamente la primera fase del **Blue/Green Deployment**, logrando desplegar dos versiones de una aplicación dentro del clúster.

Ambas versiones están disponibles, quedando pendiente la implementación de un **Service** para controlar el tráfico entre ellas.


🏁 Conclusión en ambiente de producción

En un entorno de producción, la estrategia Blue/Green Deployment permite desplegar nuevas versiones de una aplicación sin afectar a los usuarios finales.

El funcionamiento es el siguiente:

Se mantiene una versión estable (Blue) atendiendo todo el tráfico.
Se despliega una nueva versión (Green) en paralelo, sin exponerla inicialmente.
Se realizan pruebas internas sobre la versión Green para validar su correcto funcionamiento.
Una vez validada, el tráfico se redirige completamente hacia Green mediante un cambio en el Service.
En caso de falla, se puede regresar inmediatamente a Blue sin necesidad de redeploy.
🎯 Beneficios en producción
✔ Cero downtime (alta disponibilidad)
✔ Cambios controlados y seguros
✔ Rollback inmediato
✔ Separación clara entre versiones
⚠️ Consideraciones
Se requiere mayor consumo de recursos (dos entornos activos)
Es necesario gestionar correctamente labels y servicios
Se debe validar la versión nueva antes del switch
💡 Conclusión final

El enfoque Blue/Green es ideal para sistemas críticos en producción, ya que permite actualizar aplicaciones de forma segura, rápida y sin interrupciones, garantizando la continuidad del servicio y una mejor experiencia para el usuario final.