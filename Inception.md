info Inception


# 📌 Backlog de Producto - Inception

## Historias de Usuario (MVP)

---

### HU01 - Consultar catálogo de álbumes
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Tareas:**
- Crear endpoint GET `/albums`
- Implementar servicio en frontend para consumo API
- Diseñar vista tipo lista/grid de álbumes
- Manejar estados (loading, error)
- Pruebas básicas de consumo API

---

### HU02 - Consultar información detallada de un álbum
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Tareas:**
- Crear endpoint GET `/albums/{id}`
- Implementar servicio de detalle en frontend
- Diseñar vista de detalle de álbum
- Navegación desde listado
- Pruebas de integración básica

---

### HU03 - Consultar listado de artistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

**Tareas:**
- Crear endpoint GET `/artists`
- Servicio frontend para artistas
- Vista listado de artistas
- Manejo de estados
- Pruebas básicas

---

### HU04 - Consultar información detallada de un artista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Tareas:**
- Crear endpoint GET `/artists/{id}`
- Servicio frontend detalle artista
- Vista detalle artista
- Navegación desde listado
- Pruebas básicas

---

### HU05 - Consultar listado de coleccionistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

**Tareas:**
- Crear endpoint GET `/collectors`
- Servicio frontend
- Vista listado de coleccionistas
- Manejo de estados
- Pruebas básicas

---

### HU06 - Consultar información detallada de coleccionista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Tareas:**
- Crear endpoint GET `/collectors/{id}`
- Servicio frontend detalle
- Vista detalle coleccionista
- Navegación desde listado
- Pruebas básicas

---

### HU07 - Crear un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar un álbum al listado.

**Tareas:**
- Crear endpoint POST `/albums`
- Validaciones backend
- Formulario en frontend
- Manejo de errores y validaciones UI
- Pruebas de creación

---

### HU08 - Asociar tracks a un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

**Tareas:**
- Crear endpoint POST `/albums/{id}/tracks`
- Validaciones backend
- UI para agregar tracks
- Actualización dinámica del álbum
- Pruebas de integración

---

## 📌 Planeación de Sprints

### Sprint 1
- HU01 - Consultar catálogo de álbumes
- HU02 - Detalle de álbum

### Sprint 2
- HU03 - Listado de artistas
- HU04 - Detalle de artista
- HU05 - Listado de coleccionistas

### Sprint 3
- HU06 - Detalle de coleccionista
- HU07 - Crear álbum
- HU08 - Asociar tracks