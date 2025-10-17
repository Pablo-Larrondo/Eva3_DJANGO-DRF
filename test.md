# Pruebas – API RESTful Tareas (EVA3 – Django REST Framework)

Este documento evidencia el funcionamiento de la API **usando Postman** (método recomendado por el profesor).
Se cubren **todos los endpoints obligatorios** y **códigos HTTP esperados**:

- GET lista (200)
- POST crear (201 / 400 validación)
- GET detalle (200 / 404 inexistente)
- PATCH parcial (200, idempotencia)
- DELETE (204)

> **Environment Postman**  
> `base_url = http://127.0.0.1:8000/api/v1`

> **Collection Postman**  
> `EVA3 – Tareas (DRF)`  
> (Incluye las 6 requests descritas abajo)

---

## 1️ Listar tareas – GET {{base_url}}/tareas/

**Objetivo:** comprobar que la API responde JSON y (si aplica) paginación DRF.  
**Método:** GET  
**URL:** `{{base_url}}/tareas/`  
**Headers:** _(ninguno obligatorio)_

**Esperado:**

- **200 OK**
- JSON con lista (vacía o con objetos):

```json
[
  {
    "id": 1,
    "titulo": "Primera tarea",
    "hecho": false,
    "created_at": "2025-10-16T19:12:20Z"
  }
]
```

## 2 Crear tarea – POST {{base_url}}/tareas/

**Objetivo:** validar la creación de una nueva tarea y la respuesta correcta del servidor.
**Método:** POST  
**URL:** `{{base_url}}/tareas/`  
**Headers:** Content-Type: application/json
body
{
"titulo": "Primera tarea"
}

**Esperado:**

- **201 Created**
- JSON con lista (vacía o con objetos):

```json
{
  "id": 1,
  "titulo": "Primera tarea",
  "hecho": false,
  "created_at": "2025-10-16T19:12:20Z"
}
```

## 3 Ver detalle de tarea (GET {{base_url}}/tareas/1/)

**Objetivo:** consultar una tarea específica por su ID.
**Método:** GET  
**URL:** `{{base_url}}/tareas/1/`  
**Headers:** Content-Type: application/json

**Esperado:**

- **200 OK**
- JSON del curso:

```json
{
  "id": 1,
  "titulo": "Primera tarea",
  "hecho": false,
  "created_at": "2025-10-16T19:12:20Z"
}
```

## 4 Actualizar parcialmente – PATCH {{base_url}}/tareas/1/

**Objetivo:** modificar un campo concreto y demostrar idempotencia.
**Método:** PATCH
**URL:** `{{base_url}}/tareas/1/`  
**Headers:** Content-Type: application/json

**Body** (raw JSON):

```json
{ "hecho": true }
```

**Esperado:**

- **200 OK**
- JSON del curso:

```json
{
  "id": 1,
  "titulo": "Primera tarea",
  "hecho": false,
  "created_at": "2025-10-16T19:12:20Z"
}
```

## 5 Eliminar – DELETE {{base_url}}/tareas/1/

**Objetivo:** eliminar un recurso y validar el código 204.
**Método:** DELETE
**URL:** `{{base_url}}/tareas/1/`  
**Headers:** Content-Type: application/json

**Esperado:**

- **204 No Content**
- Sin body:

## 6 Recurso inexistente – GET {{base_url}}/tareas/99999/

**Objetivo:** evidenciar 404 Not Found en un ID inexistente.
**Método:** GET
**URL:** `{{base_url}}/tareas/99999/`  
**Headers:** Content-Type: application/json

**Esperado:**

- **404 Not Found**
- JSON de error estándar DRF

```json
{ "detail": "Not found." }
```

## 1 Listar tareas

## ![post 200](CAPTURAS/post_200.jpg)

## 2 Crear tarea

## ![post 201](CAPTURAS/post_201.jpg)

## ![post 400](CAPTURAS/post_400.jpg)

## 3 Ver detalle

## ![post 200 detalle](CAPTURAS/post_200_detalle.jpg)

## 4 Actualizar parcialmente

## ![post 200 pacht](CAPTURAS/post_200_pacht.jpg)

## 5 Eliminar tarea

## ![delete 204](CAPTURAS/delete_204.jpg)

## 6 Error 404

## ![not found 404](CAPTURAS/not_found_404.jpg)
