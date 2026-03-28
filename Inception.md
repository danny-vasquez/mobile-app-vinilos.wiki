# 📌 Backlog de Producto - App Móvil Vinilos (Android - Kotlin)

## Stack sugerido
- Kotlin
- Retrofit (consumo API)
- ViewModel + LiveData / StateFlow
- Navigation Component
- (Opcional) Jetpack Compose

---

## Historias de Usuario (MVP)

---

### HU01 - Consultar catálogo de álbumes
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Tareas:**
- Configurar cliente HTTP con Retrofit
- Crear interface API (`AlbumService`)
- Definir data class `Album`
- Implementar Repository para álbumes
- Crear ViewModel (`AlbumListViewModel`)
- Implementar pantalla de listado de álbumes
- Manejo de estados (Loading, Success, Error)
- Implementar navegación a detalle
- Pruebas básicas de consumo API

---

### HU02 - Consultar información detallada de un álbum
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Tareas:**
- Extender `AlbumService` para detalle de álbum
- Crear Repository method `getAlbumById`
- Crear `AlbumDetailViewModel`
- Implementar pantalla de detalle de álbum
- Renderizar tracks, artista, fecha, género
- Manejo de estados
- Navegación desde listado
- Pruebas de renderizado

---

### HU03 - Consultar listado de artistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

**Tareas:**
- Crear interface API para artistas
- Definir data class `Artist`
- Implementar Repository
- Crear `ArtistListViewModel`
- Implementar pantalla listado de artistas
- Navegación a detalle
- Manejo de estados
- Pruebas básicas

---

### HU04 - Consultar información detallada de un artista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Tareas:**
- Método API `getArtistById`
- Repository para detalle
- `ArtistDetailViewModel`
- Pantalla detalle artista
- Mostrar álbumes asociados
- Manejo de estados
- Pruebas de UI

---

### HU05 - Consultar listado de coleccionistas
**Puntos:** 5  

**Descripción:**  
Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

**Tareas:**
- Crear API service para coleccionistas
- Data class `Collector`
- Repository
- `CollectorListViewModel`
- Pantalla listado coleccionistas
- Navegación a detalle
- Manejo de estados
- Pruebas básicas

---

### HU06 - Consultar información detallada de coleccionista
**Puntos:** 3  

**Descripción:**  
Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Tareas:**
- Método API `getCollectorById`
- Repository
- `CollectorDetailViewModel`
- Pantalla detalle coleccionista
- Mostrar álbumes favoritos / comentarios
- Manejo de estados
- Pruebas de UI

---

### HU07 - Crear un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar un álbum al listado.

**Tareas:**
- Definir request model `CreateAlbumRequest`
- Implementar endpoint POST en Retrofit
- Crear formulario UI (inputs + validaciones)
- `CreateAlbumViewModel`
- Manejo de estado (Loading/Success/Error)
- Navegación tras creación
- Validaciones de campos
- Pruebas de flujo completo

---

### HU08 - Asociar tracks a un álbum
**Puntos:** 8  

**Descripción:**  
Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

**Tareas:**
- Definir request model `TrackRequest`
- Implementar endpoint de asociación en Retrofit
- Crear UI para agregar tracks
- `TrackViewModel`
- Actualizar UI dinámicamente (lista de tracks)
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