# 📌 Backlog de Producto - App Móvil Vinilos

## Historias de Usuario (MVP)

---

### HU01 - Consultar catálogo de álbumes
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Tareas:**
- Implementar servicio para consumo de API de álbumes
- Modelar DTO de álbum en frontend
- Crear pantalla de listado de álbumes (cards/list)
- Implementar navegación a detalle de álbum
- Manejar estados (loading, error, empty)
- Implementar scroll/paginación si aplica
- Pruebas de consumo API

---

### HU02 - Consultar información detallada de un álbum
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Tareas:**
- Implementar servicio para obtener detalle de álbum
- Crear pantalla de detalle de álbum
- Mostrar información relevante (tracks, artista, fecha, género)
- Integrar navegación desde listado
- Manejo de estados (loading/error)
- Pruebas de navegación y render

---

### HU03 - Consultar listado de artistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

**Tareas:**
- Implementar servicio de consumo API de artistas
- Modelar DTO de artista
- Crear pantalla listado de artistas
- Implementar navegación a detalle de artista
- Manejo de estados (loading/error)
- Pruebas de consumo API

---

### HU04 - Consultar información detallada de un artista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Tareas:**
- Implementar servicio para obtener detalle de artista
- Crear pantalla de detalle de artista
- Mostrar información (álbumes, descripción, etc.)
- Integrar navegación desde listado
- Manejo de estados
- Pruebas de render

---

### HU05 - Consultar listado de coleccionistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

**Tareas:**
- Implementar servicio de consumo API de coleccionistas
- Modelar DTO de coleccionista
- Crear pantalla listado de coleccionistas
- Implementar navegación a detalle
- Manejo de estados
- Pruebas de consumo API

---

### HU06 - Consultar información detallada de coleccionista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Tareas:**
- Implementar servicio para obtener detalle de coleccionista
- Crear pantalla de detalle
- Mostrar información (álbumes favoritos, comentarios, etc.)
- Integrar navegación desde listado
- Manejo de estados
- Pruebas de render

---

### HU07 - Crear un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar un álbum al listado.

**Tareas:**
- Crear formulario de creación de álbum
- Implementar validaciones en frontend
- Integrar consumo de API (POST álbum)
- Manejar estados de envío (loading/success/error)
- Navegación tras creación exitosa
- Pruebas de formulario

---

### HU08 - Asociar tracks a un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

**Tareas:**
- Crear UI para agregar tracks a un álbum
- Implementar formulario de tracks
- Integrar consumo de API para asociación
- Actualizar vista de detalle dinámicamente
- Manejo de estados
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