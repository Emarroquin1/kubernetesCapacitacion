# 🚀 Temario Taller Práctico – OKE + GitLab CI/CD

## 📦 Bloque 1: Fundamentos en OKE (4 hrs)

### 🔹 Subtemas

- Configuración de acceso al clúster OKE con `kubectl`.
- Validación de namespaces y Service Accounts por defecto.
- Primer despliegue: Pods y Deployments.
- Escalado manual y observación de réplicas.
- Exposición de aplicaciones con Services:
  - ClusterIP
  - LoadBalancer
- Ejercicio de troubleshooting:
  - Borrar Pods y ver ReplicaSets en acción.

---

## 🔐 Bloque 2: Persistencia y Seguridad (4 hrs)

### 🔹 Subtemas

- StatefulSets en OKE:
  - Despliegue de MySQL/Postgres.
- Uso de PersistentVolumeClaims (PVC):
  - Almacenamiento en Oracle Cloud.
- Simulación de fallo de Pod:
  - Verificación de integridad de datos.
- Configuración de Graceful Shutdown:
  - `terminationGracePeriodSeconds`
- Creación y uso de ConfigMaps.
- Creación y uso de Secrets.
- Service Accounts personalizados y RBAC:
  - Roles
  - RoleBindings

---

## ⚙️ Bloque 3: CI/CD y Despliegues Avanzados (4 hrs)

### 🔹 Subtemas

- Integración GitLab–OKE:
  - Configuración de GitLab Runner.
- Pipeline básico:
  - Archivo `.gitlab-ci.yml` para despliegue automático.
- Implementación de readiness probes:
  - Aplicaciones web.
- Estrategias de despliegue:
  - Rolling Update
  - Rollback
  - Blue/Green
- Node Selectors y Node Affinity:
  - Etiquetar nodos y asignar Pods.
- 🧪 Mini-reto final:
  - Despliegue completo con:
    - Deployment
    - Service
    - ConfigMap
    - Secret
    - Readiness Probe
    - Pipeline en GitLab

---

## 🎯 Objetivo del Taller

Al finalizar el taller, serás capaz de:

- Administrar aplicaciones en Kubernetes (OKE).
- Implementar almacenamiento persistente.
- Aplicar buenas prácticas de seguridad (RBAC, Secrets).
- Automatizar despliegues con GitLab CI/CD.
- Diseñar pipelines modernos de integración y entrega continua.

---

## 🛠️ Tecnologías a utilizar

- Kubernetes (OKE)
- Docker
- GitLab CI/CD
- kubectl
- Oracle Cloud Infrastructure (OCI)

---

## 📌 Nota

Este taller es **100% práctico**, por lo que se recomienda:

- Tener conocimientos básicos de Linux.
- Entender conceptos básicos de contenedores.
- Manejo básico de Git.

---
