# Práctica: RBAC + ServiceAccount en Kubernetes

## Objetivo

Implementar una práctica de seguridad en Kubernetes utilizando:

- ServiceAccount
- Role
- RoleBinding
- Pod de prueba

El objetivo fue comprobar cómo Kubernetes controla permisos mediante RBAC (**Role Based Access Control**) y cómo un Pod puede acceder únicamente a los recursos autorizados.

---

# ¿Qué es RBAC?

RBAC significa:

```text
Role Based Access Control
```

Permite controlar qué acciones puede realizar un usuario o Pod dentro del clúster.

Ejemplo:

```text
listar pods
leer configmaps
ver services
crear deployments
```

No todos los Pods deben tener acceso total.

Se aplica el principio de:

```text
mínimo privilegio
```

---

# Flujo de la práctica

```text
ServiceAccount
→ Role
→ RoleBinding
→ Pod usando esa ServiceAccount
→ prueba de permisos
```

---

# Parte 1: Crear ServiceAccount

## Archivo: `SA-reader.yml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: reader-sa
  namespace: egarcia
```

---

## Comando

```bash
vi SA-reader.yml
kubectl apply -f SA-reader.yml
```

Resultado esperado:

```text
serviceaccount/reader-sa created
```

---

# Parte 2: Crear Role

## Archivo: `role-pod-reader.yml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  namespace: egarcia
  name: pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  namespace: egarcia
  name: pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

---

## Explicación

Este Role permite únicamente:

```text
get
list
```

sobre el recurso:

```text
pods
```

Es decir:

```text
puede leer pods
pero no crear ni eliminar
```

---

## Comando

```bash
vi role-pod-reader.yml
kubectl apply -f role-pod-reader.yml
```

Resultado esperado:

```text
role.rbac.authorization.k8s.io/pod-reader created
```

---

# Parte 3: Crear Pod usando ServiceAccount

## Archivo: `pod-satest.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: reader-pod
  namespace: egarcia

spec:
  serviceAccountName: reader-sa

  containers:
    - name: kubectl
      image: docker.io/bitnami/kubectl:latest
      command:
        - sleep
        - "3600"
```

---

## Explicación

Este Pod utiliza:

```text
reader-sa
```

como identidad dentro del clúster.

Además usa la imagen:

```text
docker.io/bitnami/kubectl
```

para poder ejecutar comandos `kubectl` dentro del contenedor.

---

## Comando

```bash
vi pod-satest.yml
kubectl apply -f pod-satest.yml
```

Resultado esperado:

```text
pod/reader-pod created
```

---

# Primer error encontrado

Al ejecutar:

```bash
kubectl exec -it reader-pod -- kubectl get pods
```

apareció:

```text
Forbidden
cannot list resource "pods"
```

Esto significaba que:

```text
la ServiceAccount existía
pero no tenía permisos asignados
```

Faltaba el:

```text
RoleBinding
```

---

# Parte 4: Crear RoleBinding

## Archivo: `rolebinding-reader.yml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: egarcia

subjects:
  - kind: ServiceAccount
    name: reader-sa
    namespace: egarcia

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## Explicación

Este RoleBinding conecta:

```text
reader-sa
→ pod-reader
```

Es decir:

```text
la ServiceAccount recibe los permisos del Role
```

---

## Comando

```bash
vi rolebinding-reader.yml
kubectl apply -f rolebinding-reader.yml
```

Resultado esperado:

```text
rolebinding.rbac.authorization.k8s.io/read-pods-binding created
```

---

# Parte 5: Prueba Final

Se ejecutó:

```bash
kubectl exec -it reader-pod -- kubectl get pods
```

Resultado:

```text
NAME
reader-pod
postgres-sts-0
nginx-sts-0
nginx-sts-1
nginx-sts-2
...
```

Ahora sí funcionó correctamente.

---

# Resultado Final

Se comprobó exitosamente que:

```text
ServiceAccount + Role + RoleBinding
```

permiten controlar permisos reales dentro del clúster.

El Pod pudo:

```text
listar pods
```

porque tenía permisos asignados correctamente.

---

# Importancia en Producción

Esta práctica se usa en:

- microservicios
- APIs empresariales
- bases de datos
- aplicaciones cloud
- sistemas bancarios
- entornos críticos

porque permite:

- mayor seguridad
- control de accesos
- permisos por namespace
- evitar privilegios excesivos
- auditoría de permisos

---

# Conclusión

La práctica validó exitosamente el uso de:

- ServiceAccount
- Role
- RoleBinding
- RBAC

El flujo completo fue:

```text
crear ServiceAccount
→ crear Role
→ crear Pod
→ detectar error de permisos
→ crear RoleBinding
→ validar acceso correcto
```

El resultado fue exitoso y representa una práctica real de seguridad utilizada en Kubernetes de producción.
