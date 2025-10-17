# Evaluación práctica (Django + DRF)

## Objetivo

## Demostrar comprensión de:

• RESTful API (recursos, verbos, códigos, stateless, versionado).
• Arquitectura REST por capas en un proyecto Django.
• Implementación mínima con DRF.
Entregables (3 archivos obligatorios)

1. README.md (1 página)
   o Recursos y URIs: /api/v1/tasks/, /api/v1/tasks/{id}/.
   o Verbos y códigos: qué hace cada endpoint y códigos esperados.
2. Código Django (carpeta del proyecto) con:
   o Modelo, serializer, viewset/urls funcionando.
   o Config DRF básica
3. tests.md con 5 comandos curl que muestren: listar, crear, detalle, actualizar done, 404, o en su defecto capturas de pantalla de Postman con cada endpoint funcionando
   Nota: Se evalúa que corra localmente y responda JSON.
   Requisitos funcionales mínimos
   Recurso principal
   Tarea con campos:
   • id (auto)
   • titulo (string, requerido)
   • hecho (boolean, por defecto false)
   • created_at (auto)
   Endpoints (DRF)
   • GET /api/v1/tareas/ → lista paginada.
   • POST /api/v1/tareas/ → crea.
   • GET /api/v1/tareas/{id}/ → detalle.
   • PATCH /api/v1/tareas/{id}/ → actualiza title o done.
   • DELETE /api/v1/tareas/{id}/ → 204.
   Códigos HTTP esperados
   • 200 OK (GET/PATCH), 201 Created (POST), 204 No Content
   • 400 Bad Request (validación), 404 Not Found (id inexistente).
   Reglas REST que debes mencionar y explicar con tus palabras en README
   • Stateless (sin sesiones para esta práctica).
   • JSON (Content-Type: application/json).
   • Versionado en la ruta: /api/v1/....
   • Idempotencia: GET no cambia estado; PATCH repetido deja mismo estado.
   Diagrama de arquitectura (inclúyelo en README)
   [Cliente (curl/SPA)]
   |
   HTTP/JSON
   |
   [ API /api/v1 (DRF ViewSets/URLs) ]
   |
   [ Lógica/Serializers (validación) ]
   |
   [ Modelo Django (ORM) ]
   |
   [ DB SQLite (local) ]
   Una línea por capa describiendo su función.

# API RESTful – Sistema de Gestión de Tareas (EVA3 – Django REST Framework)

## Descripción general

Esta API implementa un servicio RESTful para gestionar tareas.  
Fue desarrollada con **Django 5 + Django REST Framework**, siguiendo los principios **REST**, arquitectura por capas y buenas prácticas de desarrollo backend.

El recurso principal del sistema es **Tarea**, y su objetivo es permitir crear, listar, actualizar y eliminar tareas, devolviendo siempre respuestas en formato **JSON**.

---

## Recursos y URIs

| Método | URI                    | Descripción                                       | Código HTTP esperado              |
| ------ | ---------------------- | ------------------------------------------------- | --------------------------------- |
| GET    | `/api/v1/tareas/`      | Lista todas las tareas (paginadas)                | `200 OK`                          |
| POST   | `/api/v1/tareas/`      | Crea una nueva tarea                              | `201 Created` / `400 Bad Request` |
| GET    | `/api/v1/tareas/{id}/` | Muestra una tarea específica                      | `200 OK` / `404 Not Found`        |
| PATCH  | `/api/v1/tareas/{id}/` | Actualiza parcialmente una tarea (título o hecho) | `200 OK`                          |
| DELETE | `/api/v1/tareas/{id}/` | Elimina una tarea existente                       | `204 No Content`                  |

---

## Reglas REST explicadas

**1️ Stateless (sin sesiones):**  
Cada petición HTTP se procesa de forma independiente, sin depender de datos de sesiones anteriores.  
Ejemplo: cada vez que hago un `GET /api/v1/tareas/`, el servidor me entrega la lista actualizada sin recordar mi estado previo.

**2️ JSON (Content-Type: application/json):**  
Todas las solicitudes y respuestas se intercambian en formato **JSON**, asegurando compatibilidad entre cliente y servidor.  
Ejemplo: al crear una tarea con `POST`, envío:

```json
{ "titulo": "Primera tarea" }
{ "id": 1, "titulo": "Primera tarea", "hecho": false, "created_at": "2025-10-16T19:12:20Z" }
```

## Diagrama de Arquitectura REST

```JSON
[Cliente (Postman/cURL/SPA)]
↓ HTTP/JSON
[API /api/v1 (ViewSets/URLs DRF)]
↓
[Lógica/Serializers (validación y transformación)]
↓
[Modelo Django (ORM)]
↓
[Base de Datos SQLite (local)]

```

**Descripción de capas**

• Cliente: envía peticiones HTTP desde Postman o cURL.

• API /api/v1: define rutas y métodos HTTP usando ViewSets del DRF.

• Serializer: valida datos y convierte objetos Python ↔ JSON.

• Modelo: representa las tareas en la base de datos (ORM).

• Base de datos: almacena los registros persistentes en SQLite.

## Comandos usados

**1 Crear y activar entorno virtual:**

python -m venv .venv
.venv\Scripts\activate # En Windows

**2 Instalar dependencias:**

pip install django djangorestframework

**3 Ejecutar migraciones iniciales:**

python manage.py makemigrations
python manage.py migrate

**4 Levantar el servidor:**

python manage.py runserver

**SS5 Verificar respuesta JSON en el navegador o Postman:**

http://127.0.0.1:8000/api/v1/tareas/

```JSON
{
  "id": 1,
  "titulo": "Primera tarea",
  "hecho": true,
  "created_at": "2025-10-16T19:20:45Z"
}

```

### 1️⃣ Creación del entorno virtual

![Creación del entorno virtual](CAPTURAS/entorno_virtual.jpg)

### 2️⃣ Instalación de dependencias Django y DRF

![Instalación dependencias](CAPTURAS/dependencias.jpg)

### 3️⃣ Migraciones iniciales

![Migraciones y base de datos](CAPTURAS/makemigrations_migrate.jpg)

### 4️⃣ Modificación de settings.py (INSTALLED_APPS)

![Configuración apps en settings.py](CAPTURAS/modificar_apps.jpg)

### 5️⃣ Configuración de rutas (urls.py)

![Archivo urls.py](CAPTURAS/ev3_url.py.jpg)

### 6️⃣ Modelo Tarea (models.py)

![Modelo Tarea](CAPTURAS/tareas_models.py.jpg)

### 7️⃣ Serializador (serializers.py)

![Archivo serializers.py](CAPTURAS/tareas_serializers.py.jpg)

### 8️⃣ Vistas (views.py)

![Archivo views.py](CAPTURAS/tareas_views.py.jpg)

### 9️⃣ Ejecución del servidor y visualización API Root

![Servidor ejecutado y API Root](CAPTURAS/servidor_ejecutado.jpg)
