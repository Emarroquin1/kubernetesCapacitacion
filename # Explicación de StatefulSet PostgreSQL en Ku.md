# Práctica: Despliegue de PostgreSQL con StatefulSet en Kubernetes

## Objetivo

Implementar una base de datos PostgreSQL dentro de Kubernetes utilizando un **StatefulSet**, almacenamiento persistente mediante **PersistentVolumeClaim (PVC)** y volúmenes gestionados por Oracle Cloud usando la StorageClass `oci-bv`.

---

## Archivo utilizado: `sts-postgresql.yaml`

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-sts
  namespace: egarcia
spec:
  serviceName: "postgres"
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: docker.io/library/postgres:13
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              value: admin
            - name: POSTGRES_PASSWORD
              value: adminpass
            - name: POSTGRES_DB
              value: demo
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: "oci-bv"
        resources:
          requests:
            storage: 10Gi
```

---

## Explicación de la configuración

### StatefulSet

Se utilizó un `StatefulSet` porque PostgreSQL necesita:

- identidad persistente
- almacenamiento estable
- nombres fijos de los pods
- persistencia de datos aunque el pod se reinicie

Ejemplo del pod generado:

```text
postgres-sts-0
```

---

### Imagen de PostgreSQL

Se utilizó la imagen oficial completa:

```yaml
image: docker.io/library/postgres:13
```

Esto fue necesario porque el clúster no aceptaba nombres cortos como:

```yaml
image: postgres:13
```

---

### Variables de entorno

Se configuró el acceso inicial:

```yaml
POSTGRES_USER=admin
POSTGRES_PASSWORD=adminpass
POSTGRES_DB=demo
```

Esto crea:

- usuario: `admin`
- contraseña: `adminpass`
- base de datos inicial: `demo`

---

### Problema encontrado con el volumen

Inicialmente PostgreSQL falló con el error:

```text
initdb: error: directory "/var/lib/postgresql/data" exists but is not empty
```

Esto ocurre porque el volumen montado contiene la carpeta `lost+found`, y PostgreSQL necesita una carpeta vacía para inicializar.

### Solución aplicada

Se agregó la variable:

```yaml
- name: PGDATA
  value: /var/lib/postgresql/data/pgdata
```

Esto obliga a PostgreSQL a usar una subcarpeta interna llamada `pgdata`, evitando el conflicto.

---

## Comandos ejecutados

### Crear archivo YAML

```bash
vi sts-postgresql.yaml
```

---

### Aplicar configuración

```bash
kubectl apply -f sts-postgresql.yaml
```

---

### Verificar StatefulSet

```bash
kubectl get sts
```

---

### Verificar Pods

```bash
kubectl get pods
```

---

### Verificar PVC

```bash
kubectl get pvc
```

---

### Verificar PV

```bash
kubectl get pv
```

---

### Eliminar pod para recrearlo con nueva configuración

```bash
kubectl delete pod postgres-sts-0
```

---

### Monitorear estado en tiempo real

```bash
kubectl get pods -w
```

---

## Resultado final

El pod quedó en estado:

```text
postgres-sts-0   1/1   Running
```

Esto confirma que:

- PostgreSQL está funcionando correctamente
- el volumen persistente fue aprovisionado
- el PVC quedó enlazado
- el almacenamiento se mantiene aunque el pod se reinicie

---

## Acceso a la base de datos

```text
Usuario: admin
Password: adminpass
Base de datos: demo
Puerto: 5432
```

---

## Comandos útiles posteriores

### Ver logs

```bash
kubectl logs postgres-sts-0
```

### Entrar al contenedor

```bash
kubectl exec -it postgres-sts-0 -- bash
```

### Entrar a PostgreSQL

```bash
psql -U admin -d demo
```

---

## Conclusión

Se logró desplegar exitosamente una base de datos PostgreSQL persistente dentro de Kubernetes utilizando StatefulSet y almacenamiento en Oracle Cloud.

Esta práctica representa un escenario real de producción donde una base de datos debe mantener sus datos aunque el contenedor o el pod se reinicie, garantizando estabilidad, persistencia y escalabilidad dentro del clúster Kubernetes.
