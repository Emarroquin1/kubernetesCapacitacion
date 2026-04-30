# Práctica: ConfigMap + Secret en Kubernetes

## Objetivo

Implementar una práctica utilizando **ConfigMap** y **Secret** en Kubernetes para separar la configuración de la aplicación y las credenciales sensibles del contenedor principal.

El objetivo fue comprobar cómo Kubernetes permite inyectar variables de entorno desde recursos externos sin hardcodear valores directamente dentro del Pod.

---

## ¿Qué es un ConfigMap?

Un **ConfigMap** permite almacenar información de configuración que no es sensible.

Ejemplos:

- variables de entorno
- colores de aplicación
- modos de ejecución
- URLs públicas
- parámetros generales

Ejemplo:

```text
LOG_LEVEL=DEBUG
APP_COLOR=blue
```

---

## ¿Qué es un Secret?

Un **Secret** permite almacenar información sensible.

Ejemplos:

- usuarios de base de datos
- contraseñas
- tokens
- API keys
- certificados

Ejemplo:

```text
DB_USER=admin
DB_PASSWORD=password
```

Kubernetes almacena estos valores codificados en Base64.

---

# Parte 1: Crear ConfigMap

## Archivo: `app-config.yml`

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config
  namespace: egarcia

data:
  LOG_LEVEL: DEBUG
  APP_COLOR: blue
```

---

## Comandos ejecutados

### Crear archivo

```bash
vi app-config.yml
```

---

### Aplicar ConfigMap

```bash
kubectl apply -f app-config.yml
```

Resultado esperado:

```text
configmap/app-config created
```

---

### Verificar ConfigMap

```bash
kubectl get configmap
```

---

### Ver contenido

```bash
kubectl describe configmap app-config
```

Resultado:

```text
LOG_LEVEL: DEBUG
APP_COLOR: blue
```

---

# Parte 2: Crear Secret

## Archivo: `db-secret.yml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: egarcia

type: Opaque

data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

---

## Explicación

```text
YWRtaW4= → admin
cGFzc3dvcmQ= → password
```

Estos valores están codificados en Base64.

---

## Comandos ejecutados

### Crear archivo

```bash
vi db-secret.yml
```

---

### Aplicar Secret

```bash
kubectl apply -f db-secret.yml
```

Resultado esperado:

```text
secret/db-secret created
```

---

### Verificar Secret

```bash
kubectl get secret
```

---

### Ver detalle

```bash
kubectl describe secret db-secret
```

---

# Parte 3: Crear Pod usando ConfigMap + Secret

## Archivo: `demo-pod.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: demo-pod
  namespace: egarcia

spec:
  containers:
    - name: demo
      image: busybox
      command: ["sh", "-c", "env; sleep 3600"]

      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL

        - name: APP_COLOR
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_COLOR

        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

---

## Explicación

El Pod utiliza:

### Desde ConfigMap

```text
LOG_LEVEL
APP_COLOR
```

### Desde Secret

```text
DB_USER
DB_PASSWORD
```

Todo se carga automáticamente como variables de entorno.

---

## Comandos ejecutados

### Crear archivo

```bash
vi demo-pod.yml
```

---

### Aplicar Pod

```bash
kubectl apply -f demo-pod.yml
```

Resultado esperado:

```text
pod/demo-pod created
```

---

### Verificar Pod

```bash
kubectl get pods
```

Estado esperado:

```text
Running
```

---

# Parte 4: Verificar variables cargadas

Como el contenedor usa:

```yaml
command: ["sh", "-c", "env; sleep 3600"]
```

al iniciar imprime todas las variables de entorno.

Entonces se ejecutó:

```bash
kubectl logs demo-pod
```

Resultado esperado:

```text
LOG_LEVEL=DEBUG
APP_COLOR=blue
DB_USER=admin
DB_PASSWORD=password
```

---

# Resultado Final

La práctica confirmó correctamente que:

```text
ConfigMap + Secret
→ inyectan variables externas
→ sin hardcodear valores dentro del Pod
```

Esto permite una mejor administración de configuración en ambientes reales.

---

# Importancia en producción

Este patrón se utiliza en:

- aplicaciones empresariales
- microservicios
- APIs
- bases de datos
- sistemas financieros
- entornos cloud empresariales

porque permite:

- separar configuración del código
- proteger credenciales sensibles
- cambiar parámetros sin modificar imágenes
- mejorar seguridad y mantenimiento

---

# Conclusión

La práctica validó exitosamente el uso de:

- ConfigMap
- Secret
- Variables de entorno dinámicas
- Pods con configuración externa

El flujo fue:

```text
crear ConfigMap
→ crear Secret
→ crear Pod
→ verificar variables cargadas
```

El resultado fue exitoso, demostrando una práctica fundamental de Kubernetes utilizada en entornos reales de producción.
