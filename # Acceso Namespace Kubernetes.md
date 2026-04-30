# Guía: Cómo trabajar dentro del namespace `egarcia` en Kubernetes

## Objetivo

Aprender a ingresar y trabajar correctamente dentro del namespace `egarcia` en Kubernetes para ejecutar prácticas con Deployments, StatefulSets, Pods, Services y Persistent Volumes.

---

## ¿Qué es un namespace?

Un **namespace** en Kubernetes es una forma de separar recursos dentro del clúster.

Permite que varios usuarios trabajen en el mismo clúster sin afectar los recursos de otros.

Por ejemplo:

- instructor
- egarcia
- jramirez
- taller

Cada uno puede tener sus propios:

- Pods
- Deployments
- StatefulSets
- Services
- PVC
- ConfigMaps

sin interferir entre sí.

---

## Verificar el namespace actual

Para saber en qué namespace estás trabajando:

```bash
kubectl config view --minify | grep namespace
```

Si no aparece nada, normalmente estás en:

```text
default
```

---

## Ver todos los namespaces disponibles

```bash
kubectl get namespaces
```

Ejemplo:

```text
NAME
instructor
egarcia
default
kube-system
```

---

## Trabajar directamente en el namespace `egarcia`

## Opción 1: usar `-n egarcia` en cada comando

Ejemplo:

```bash
kubectl get pods -n egarcia
```

También:

```bash
kubectl get deployments -n egarcia
kubectl get services -n egarcia
kubectl get pvc -n egarcia
kubectl get pv -n egarcia
```

Esta opción funciona siempre aunque no cambies el contexto.

---

## Opción 2: cambiar el contexto por defecto

Para no escribir `-n egarcia` en cada comando:

```bash
kubectl config set-context --current --namespace=egarcia
```

Resultado esperado:

```text
Context modified.
```

Después de esto, Kubernetes trabajará automáticamente en `egarcia`.

---

## Verificar que el cambio funcionó

```bash
kubectl config view --minify | grep namespace
```

Debe mostrar:

```text
namespace: egarcia
```

---

## Ejemplo práctico

Después de cambiar el contexto:

```bash
kubectl get pods
```

será equivalente a:

```bash
kubectl get pods -n egarcia
```

---

## Crear recursos dentro de `egarcia`

Ejemplo con un Deployment:

```yaml
metadata:
  name: demo-app
  namespace: egarcia
```

Esto asegura que el recurso se cree dentro del namespace correcto.

---

## Entrar a un Pod dentro de `egarcia`

Ejemplo:

```bash
kubectl exec -it postgres-sts-0 -n egarcia -- /bin/bash
```

O si ya configuraste el contexto:

```bash
kubectl exec -it postgres-sts-0 -- /bin/bash
```

---

## Eliminar un Pod dentro de `egarcia`

```bash
kubectl delete pod postgres-sts-0 -n egarcia
```

---

## Ver logs de un Pod

```bash
kubectl logs postgres-sts-0 -n egarcia
```

---

## Error común

Muchas veces aparece:

```text
Error from server (NotFound)
```

porque el recurso existe en otro namespace.

Ejemplo:

```bash
kubectl get pods
```

no encuentra el Pod porque realmente está en:

```text
egarcia
```

La solución es usar:

```bash
kubectl get pods -n egarcia
```

---

## Recomendación

La mejor práctica para laboratorio es configurar:

```bash
kubectl config set-context --current --namespace=egarcia
```

así se evita escribir `-n egarcia` en cada comando.

---

## Resumen rápido

```bash
# ver namespaces
kubectl get namespaces

# cambiar contexto actual
kubectl config set-context --current --namespace=egarcia

# verificar namespace activo
kubectl config view --minify | grep namespace

# ver pods
kubectl get pods

# entrar a un pod
kubectl exec -it nombre-pod -- /bin/bash
```

---

## Conclusión

Trabajar correctamente en el namespace `egarcia` evita errores comunes y permite administrar tus propios recursos sin afectar los de otros usuarios del clúster.

El uso correcto de namespaces es una práctica esencial en Kubernetes tanto en laboratorio como en producción.
