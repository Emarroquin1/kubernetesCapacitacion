# 🚀 Configuración de GitLab Runner en Kubernetes (OKE)

Durante la práctica se realizó la configuración de un **GitLab Runner** dentro de un clúster de Kubernetes (OKE), logrando su registro exitoso en GitLab.

## 📌 Proceso realizado

Primero, se creó un **namespace personalizado (`egarcia`)** para aislar los recursos del runner dentro del clúster.

Posteriormente, se obtuvo el **token de registro del runner** desde GitLab, específicamente en la sección:

Settings → CI/CD → Runners

Con este token, se creó un **Secret en Kubernetes**, permitiendo manejar de forma segura la autenticación sin exponer credenciales directamente en los archivos YAML.

Luego, se configuró un **Pod temporal (`runner-register`)** cuyo propósito fue ejecutar el comando de registro del runner de forma automática dentro del contenedor. Este pod utilizó la imagen oficial de GitLab Runner y tomó el token desde el Secret previamente creado.

Dentro del archivo YAML se definieron parámetros importantes como:

* URL del servidor GitLab (`https://registry.ansp.gob.sv/`)
* Token de registro
* Tipo de executor (`kubernetes`)
* Descripción del runner
* Tags para identificación (`oke`, `k8s`)

## 🔍 Verificación

Una vez desplegado el pod, se validó su ejecución mediante:

kubectl get pods -n egarcia

y posteriormente se revisaron los logs:

kubectl logs runner-register -n egarcia

Obteniendo como resultado:

Runner registered successfully.

Esto confirma que el runner fue registrado correctamente en GitLab y que la configuración fue almacenada dentro del contenedor en el archivo:

/etc/gitlab-runner/config.toml

## 🧠 Consideraciones importantes

* El pod `runner-register` es **temporal**, únicamente sirve para registrar el runner.
* El registro exitoso no implica que el runner esté ejecutando jobs.
* Para ejecutar pipelines, es necesario desplegar un runner de forma **persistente (Deployment)**.

## 🎯 Estado actual

* ✔ Runner registrado correctamente en GitLab
* ✔ Comunicación exitosa con el servidor GitLab
* ❌ Runner aún no activo para ejecutar pipelines (falta despliegue permanente)

## 🏁 Conclusión

Se logró completar exitosamente la fase de **registro del GitLab Runner en Kubernetes**, comprendiendo el uso de Secrets, Pods temporales y la integración con GitLab.

El siguiente paso consiste en implementar un runner persistente para permitir la ejecución automática de pipelines CI/CD.
