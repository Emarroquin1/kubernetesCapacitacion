# Prueba de Persistencia de Datos en PostgreSQL sobre Kubernetes

## Objetivo

Comprobar que los datos almacenados en PostgreSQL permanecen guardados incluso después de eliminar el Pod, gracias al uso de almacenamiento persistente mediante PersistentVolumeClaim (PVC) y PersistentVolume (PV).

---

## Contexto

La base de datos PostgreSQL fue desplegada utilizando un `StatefulSet`, lo que permite:

- mantener identidad fija del Pod
- usar almacenamiento persistente
- conservar los datos aunque el contenedor o Pod se reinicie

Pod utilizado:

```text
postgres-sts-0
```

Namespace utilizado:

```text
egarcia
```

---

## Paso 1: Ingresar a PostgreSQL

Se accedió al contenedor con el siguiente comando:

```bash
kubectl exec -it postgres-sts-0 -n egarcia -- psql -U admin -d demo
```

Esto abrió la consola interactiva de PostgreSQL (`psql`).

---

## Paso 2: Crear tabla de prueba

Se creó una tabla simple para validar persistencia:

```sql
CREATE TABLE test (
    id SERIAL PRIMARY KEY,
    name TEXT
);
```

Resultado:

```text
CREATE TABLE
```

---

## Paso 3: Insertar datos

Se insertó un registro de prueba:

```sql
INSERT INTO test (name)
VALUES ('Persistencia OK');
```

Resultado:

```text
INSERT 0 1
```

---

## Paso 4: Verificar inserción

Se consultó la tabla:

```sql
SELECT * FROM test;
```

Resultado:

```text
 id |      name
----+----------------
  1 | Persistencia OK
(1 row)
```

Esto confirmó que los datos fueron almacenados correctamente.

---

## Paso 5: Salir de PostgreSQL

```sql
\q
```

---

## Paso 6: Eliminar el Pod

Se eliminó manualmente el Pod:

```bash
kubectl delete pod postgres-sts-0 -n egarcia
```

Resultado:

```text
pod "postgres-sts-0" deleted
```

---

## Paso 7: Kubernetes recrea automáticamente el Pod

Como el Pod pertenece a un `StatefulSet`, Kubernetes lo recreó automáticamente.

Se verificó con:

```bash
kubectl get pods -w -n egarcia
```

Resultado:

```text
postgres-sts-0   1/1   Running
```

Esto demuestra que el Pod volvió a levantarse correctamente.

---

## Paso 8: Volver a ingresar a PostgreSQL

```bash
kubectl exec -it postgres-sts-0 -n egarcia -- psql -U admin -d demo
```

---

## Paso 9: Validar persistencia de los datos

Se ejecutó nuevamente:

```sql
SELECT * FROM test;
```

Resultado:

```text
 id |      name
----+----------------
  1 | Persistencia OK
(1 row)
```

El registro seguía existiendo después de eliminar y recrear el Pod.

---

## Resultado Final

La persistencia funcionó correctamente.

Esto demuestra que:

```text
los datos no están dentro del contenedor,
están almacenados en el volumen persistente
(PVC + PV)
```

Aunque el Pod sea eliminado, los datos permanecen guardados.

---

## Importancia de esta prueba

Esta validación confirma un escenario real de producción:

- si un Pod falla
- si Kubernetes lo reinicia
- si el contenedor se reemplaza

la base de datos conserva toda la información.

Esto es fundamental para sistemas empresariales y ambientes productivos.

---

## Conclusión

La práctica confirmó exitosamente que PostgreSQL desplegado con StatefulSet en Kubernetes mantiene persistencia de datos utilizando almacenamiento persistente.

La prueba consistió en:

```text
crear datos
→ eliminar Pod
→ recrear Pod
→ verificar que los datos siguen existiendo
```

El resultado fue exitoso, demostrando que la infraestructura está correctamente configurada para soportar persistencia real en bases de datos dentro de Kubernetes.
