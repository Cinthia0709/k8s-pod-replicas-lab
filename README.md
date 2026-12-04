# Gestión de Contenedores y Despliegue en Kubernetes

**Asignatura:** Computación Distribuida y Paralela 
**Autor:** Cinthia America Blanco Rodrigo
**Docente:** Luis Enrique Patiño Herrera  

---

## 1. Descripción del Proyecto

Este proyecto consiste en la contenerización de un microservicio web desarrollado en Python (Flask) mediante **Docker**, su verificación en ejecución local y su posterior despliegue en un clúster de **Kubernetes** con 3 réplicas gestionadas mediante un `Deployment` y expuestas a través de un `Service`. Finalmente, se valida la capacidad de auto-recuperación (*self-healing*) del clúster ante la eliminación manual de un Pod.

---

## 2. Arquitectura y Archivos

* **`app.py`**: Microservicio HTTP en el puerto `5000` que consulta el `hostname` del entorno para identificar el contenedor o Pod exacto que atiende cada petición.
* **`Dockerfile`**: Imagen basada en `python:3.10-slim` que instala Flask y ejecuta la aplicación.
* **`k8s-deploy.yaml`**: Manifiesto declarativo que define:
  * **`Deployment` (`api-pod-deployment`)**: Mantiene 3 réplicas activas usando la imagen local `mi-api-pod:v1`.
  * **`Service` (`api-pod-service`)**: Expone y balancea el tráfico hacia los Pods disponibles.

---

## 3. Ejecución Local con Docker

1. Construcción de la imagen local:
   ```bash
   docker build -t mi-api-pod:v1 .

   Ejecución y prueba en contenedor aislado:

```Bash
docker run -d -p 5000:5000 --name prueba-local mi-api-pod:v1
