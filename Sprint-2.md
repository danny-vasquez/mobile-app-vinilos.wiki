# --> HUs a desarrollar

| ID   | Historia de Usuario                     |
|------|----------------------------------------|
| HU03 |  Consultar listado de artistas          |
| HU04 | Consultar información detallada de un artista |
| HU09 | Comentar un álbum |

# --> Diseño arquitectónico

**Diagrama de paquetes:**
<img width="1047" height="802" alt="image" src="https://github.com/user-attachments/assets/f56ab7ca-4fc9-40c7-bec7-1c0bc7004da7" />


**Diagrama de componentes:**

<img width="1360" height="761" alt="image" src="https://github.com/user-attachments/assets/b3c7af8f-c1cf-49c6-bd6e-0a49488b0a0e" />



**Diagrama de clases:**
<img width="1077" height="831" alt="image" src="https://github.com/user-attachments/assets/19eda045-3460-4c44-8136-b53046e30e01" />
# Reflexión de la estimación – Iteración 1

Durante la iteración 1, el equipo trabajó en dos Historias de Usuario relacionadas con la consulta de álbumes y visualización de detalles dentro de la aplicación. La planeación inicial contempló un total de **8 puntos de historia**, distribuidos en la HU01 con 5 puntos y la HU02 con 3 puntos.

El sprint tuvo una duración de **2 semanas** y contó con la participación de **4 integrantes del equipo**. Al finalizar la iteración, ambas historias fueron completadas exitosamente, logrando cumplir el 100% de los objetivos definidos para el sprint.

La estimación realizada fue adecuada para la capacidad del equipo, ya que las tareas pudieron desarrollarse dentro del tiempo previsto sin generar sobrecarga significativa. Además, la división de actividades entre diseño de interfaz, manejo de datos, gestión de estados y pruebas permitió mantener una distribución equilibrada del trabajo.

Uno de los aspectos positivos identificados fue que las tareas técnicas estaban claramente definidas desde el inicio, lo que facilitó la organización y redujo la incertidumbre durante el desarrollo. Asimismo, la reutilización de componentes entre el listado y el detalle de álbum ayudó a optimizar tiempos de implementación.

Como oportunidad de mejora, el equipo considera importante seguir refinando las estimaciones en futuras iteraciones, especialmente en tareas relacionadas con pruebas e integración de navegación, ya que estas pueden requerir más tiempo del esperado dependiendo de la complejidad de la aplicación.

En conclusión, la iteración 1 tuvo una velocidad estable y acorde con la capacidad del equipo, alcanzando una velocidad de **8 puntos completados por sprint**, lo que servirá como referencia para planificar próximas iteraciones.

---

# Tabla de Historias de Usuario – Sprint 1

| Historia de Usuario | Descripción | Puntos | Estado |
|---|---|---|---|
| HU01 | Consultar catálogo de álbumes | 5 | Completada |
| HU02 | Consultar información detallada de un álbum | 3 | Completada |

---

# Velocidad del Sprint 1

| Sprint | Puntos comprometidos | Puntos completados | Velocidad |
|---|---|---|---|
| Sprint 1 | 8 | 8 | 8 |

---

# Gráfica de velocidad del Sprint 1

<img width="1400" height="1000" alt="velocidad" src="https://github.com/user-attachments/assets/09ec31d2-418b-4fab-bc7a-2b56857f3c7a" />

# Micro-optimizaciones realizadas

Se realizó un análisis de la arquitectura actual de la aplicación antes de aplicar cualquier cambio, evaluando cuatro áreas: concurrencia, caché en memoria, estructuras de datos y carga de imágenes. A continuación se documentan las decisiones técnicas tomadas y su justificación.

---

## 1. Caché en memoria para pantallas de detalle

**Archivos modificados:** `NetworkServiceAdapter.kt`

**Problema identificado:**  
Cada vez que el usuario navegaba al detalle de un álbum o artista y regresaba (`navigateUp()`), el Fragment de detalle era destruido junto con su ViewModel. Al volver a abrir el mismo detalle, se disparaba una nueva llamada de red aunque los datos no hubieran cambiado.

**Solución implementada:**  
Se agregaron dos mapas de caché como campos del Singleton de `NetworkServiceAdapter`:

```kotlin
private val albumCache = HashMap<Int, Album>()
private val artistCache = HashMap<String, ArtistDetail>()
```

Los métodos `getAlbum()` y `getArtistDetail()` consultan el caché antes de hacer la petición de red. Si el dato existe, lo retornan inmediatamente; si no, realizan la petición HTTP y almacenan el resultado antes de entregarlo al caller.

La clave del caché de artistas usa el formato `"${type}_${id}"` (por ejemplo, `"musician_3"` o `"band_7"`) para evitar colisiones entre músicos y bandas que puedan compartir el mismo identificador numérico en la API.

**Decisión sobre comentarios:**  
`getComments()` no fue cacheado deliberadamente. Los comentarios son mutables: el usuario puede agregar uno nuevo desde la misma pantalla de detalle. Cachearlos implicaría mostrar una lista desactualizada inmediatamente después de una inserción exitosa, generando una inconsistencia visible en la UI.

**Por qué el caché vive en el Singleton y no en el ViewModel:**  
El ViewModel de detalle es destruido al ejecutar `navigateUp()`. Si el caché viviera en el ViewModel, se perdería en cada navegación. El `NetworkServiceAdapter` es un Singleton con el ciclo de vida de la aplicación, lo que garantiza que el caché persiste durante toda la sesión.

---

## 2. Guardia de datos en ViewModels de lista

**Archivos modificados:** `AlbumsViewModel.kt`, `ArtistsViewModel.kt`

**Problema identificado:**  
En Navigation Component, al navegar de la pantalla de lista al detalle y volver, el Fragment de lista pasa por `onViewCreated()` nuevamente, invocando `refreshDataFromNetwork()` aunque el LiveData ya tuviera datos válidos. Esto generaba una llamada de red innecesaria cuyo resultado era idéntico al ya mostrado.

**Solución implementada:**  
Se agregó un parámetro `forceRefresh: Boolean = false` al método de carga de datos. Al inicio del método se evalúa la siguiente condición:

```kotlin
if (!forceRefresh && !data.value.isNullOrEmpty()) return
```

Si el LiveData ya contiene datos y no se solicitó una actualización explícita, el método retorna sin realizar ninguna operación de red.

**Integración con flujos de actualización explícita:**  
Los dos puntos donde el usuario puede solicitar datos frescos pasan `forceRefresh = true`:

- **Swipe-to-refresh:** garantiza que el gesto del usuario siempre produzca una llamada de red real.
- **Botón de reintento del Snackbar de error:** al reintentar luego de un fallo de red, se fuerza la actualización para no retornar vacío desde el estado previo del ViewModel.

---

## 3. DiffUtil en `CommentAdapter` y `ArtistAlbumAdapter`

**Archivos modificados:** `CommentAdapter.kt`, `ArtistAlbumAdapter.kt`

**Problema identificado:**  
Ambos adaptadores usaban `notifyDataSetChanged()` para reflejar cambios en la lista. Este método invalida la totalidad del RecyclerView independientemente de cuántos ítems hayan cambiado, suprimiendo las animaciones de ítem y forzando el re-binding de todos los ViewHolder visibles, incluso los que no cambiaron.

**Solución implementada:**  
Se reemplazó `notifyDataSetChanged()` por `DiffUtil.calculateDiff()` en ambos adaptadores, implementando:

- `areItemsTheSame()`: compara por `id` como identificador estable de cada entidad.
- `areContentsTheSame()`: compara el contenido completo del objeto para detectar actualizaciones.

**Impacto diferenciado por adaptador:**

| Adaptador | Impacto |
|---|---|
| `CommentAdapter` | Al agregar un comentario, el nuevo ítem aparece con animación de inserción en lugar de redibujar toda la lista, confirmando visualmente al usuario que su acción fue exitosa. |
| `ArtistAlbumAdapter` | Mantiene consistencia arquitectónica y evita redraws innecesarios si en el futuro la lista puede actualizarse dinámicamente. |

---

## 4. Consistencia en la configuración de Glide

**Archivos modificados:** `ArtistAlbumAdapter.kt`, `AlbumDetailFragment.kt`, `ArtistDetailFragment.kt`

**Problema identificado:**  
`AlbumAdapter` y `ArtistAdapter` tenían Glide correctamente configurado con `placeholder`, `error` y `crossfade`. Sin embargo, tres puntos de carga de imágenes carecían de alguna de estas configuraciones:

| Punto de carga | Configuración faltante |
|---|---|
| `ArtistAlbumAdapter` | `placeholder`, `error`, `crossfade` |
| `AlbumDetailFragment` | `crossfade` |
| `ArtistDetailFragment` | `error`, `crossfade` |

**Solución implementada:**  
Se aplicó la configuración completa y consistente de Glide en los tres puntos:

- **`placeholder`:** imagen mostrada mientras la petición de red está en curso, evitando espacios en blanco visibles.
- **`error`:** imagen de fallback cuando la URL es inválida, la red falla o Glide no puede decodificar el recurso.
- **`crossfade`:** transición suave al momento en que la imagen real reemplaza al placeholder, mejorando la percepción de fluidez.

---

## Decisiones de no intervención

| Área | Justificación |
|---|---|
| **Concurrencia (Volley + callbacks)** | El modelo funciona correctamente. Los callbacks de Volley se entregan en el hilo principal; `postValue()` maneja la entrega segura a observadores de LiveData sin condiciones de carrera. Migrar a corrutinas requeriría envolver Volley en `suspendCancellableCoroutine` y refactorizar todas las interfaces de repositorio y ViewModels, lo que constituye un refactor de arquitectura que no aporta mejora de rendimiento para la escala actual de la app. |
| **`AlbumAdapter` y `ArtistAdapter`** | Ya utilizan DiffUtil y tienen Glide completamente configurado. Sin cambios necesarios. |
| **`TrackAdapter`** | Usa `notifyDataSetChanged()` pero la lista de tracks se carga una única vez al abrir el detalle del álbum y nunca se actualiza durante el ciclo de vida de la pantalla. Introducir DiffUtil no aporta valor práctico medible. |
| **Estructuras de datos (`ArrayMap`)** | No se identificaron `HashMap` en rutas críticas de rendimiento ni con colecciones de tamaño suficiente para que el overhead de `ArrayMap` sea relevante. Los mapas existentes son de configuración interna con pocas claves. |
| **Parseo JSON, lógica de negocio, layouts, navegación** | Fuera del alcance de las optimizaciones y sin problemas funcionales identificados. |


# -->  reporte del perfilamiento de la app

# --> Estrategia de Pruebas

link documento estrategia de pruebas: [link-estrategia](https://uniandes-my.sharepoint.com/:w:/g/personal/al_ospinar1_uniandes_edu_co/IQDX3wrqILL0Tbf7XbAILSWcAb-ynSK4P8ZQfzPrl-w0n7c?e=zShWHs)

# --> Pruebas E2E y Resultados

**Herramienta**

**Espresso** (androidx.test.espresso:espresso-core:3.6.1)  
Framework oficial de Android para pruebas de UI instrumentadas (end-to-end).

**Compatibilidad de emulador ->**
Espresso requiere **API 34 (Android 14)** o inferior. Las versiones API 35+ bloquean el acceso por reflexión a `InputManager.getInstance()` que Espresso usa para inyectar eventos táctiles. En el ejemplo se hizo con un Pixel 4 API 34.

**Casos de prueba**

**AlbumsListE2ETest — Lista de álbumes**

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `albumsListIsDisplayed` | El RecyclerView de álbumes es visible al iniciar la app |
| 2 | `albumsAreLoadedSuccessfully` | Se muestra al menos un álbum después de cargar |
| 3 | `progressBarIsHiddenAfterLoading` | El indicador de carga desaparece tras recibir datos |
| 4 | `emptyViewIsHiddenWhenAlbumsExist` | El mensaje de lista vacía no es visible cuando hay álbumes |
| 5 | `clickingFirstAlbumNavigatesToDetail` | Al tocar el primer álbum se navega a la pantalla de detalle |
<img width="1356" height="423" alt="image" src="https://github.com/user-attachments/assets/9ae428c7-e5c1-454a-be7f-d773554a5a7b" />

**AlbumDetailE2ETest — Detalle de álbum**

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `albumDetailScrollViewIsDisplayed` | El contenido del detalle es visible |
| 2 | `albumNameIsDisplayedAndNotEmpty` | El nombre del álbum se muestra con texto |
| 3 | `albumGenreIsDisplayed` | El género es visible |
| 4 | `albumReleaseDateIsDisplayed` | La fecha de lanzamiento es visible |
| 5 | `albumRecordLabelIsDisplayed` | El sello discográfico es visible |
| 6 | `albumDescriptionIsDisplayed` | La descripción es visible |
| 7 | `albumCoverIsDisplayed` | La portada del álbum es visible |
| 8 | `progressBarIsHiddenAfterLoading` | El indicador de carga desaparece tras recibir datos |
<img width="1447" height="370" alt="image" src="https://github.com/user-attachments/assets/b6f437ff-7c5d-4eb8-9572-47f8d1466835" />

**commentE2ETest/CommentModelTest— Comentar un album**

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `comment data class holds expected values` | Los datos (id, descripción, calificación, collectorId y nombre) se almacenan correctamente en el modelo. |
| 2 | `can update collectorName` | El campo collectorName es mutable y permite ser actualizado tras la creación del objeto (necesario para el cruce de datos). |
| 3 | `two comments with same data are equal` | La lógica de comparación de objetos funciona correctamente para la gestión de listas en el adaptador. |
| 4 | `testAddCommentFlow` | (E2E) El usuario puede navegar al detalle, abrir el diálogo, llenar los datos, calificar y ver el mensaje de éxito "Comentario agregado exitosamente". |
| 5| `testAddCommentFlow` | (E2E) Si el usuario intenta guardar el comentario con campos vacíos, se muestra el error "Por favor complete todos los campos". |
<img width="1757" height="326" alt="image" src="https://github.com/user-attachments/assets/26f2c3bc-8bce-4cbc-8a11-67fe5ea03a77" />
<img width="1463" height="324" alt="image" src="https://github.com/user-attachments/assets/9c82a8c8-708f-49d2-a561-444999156530" />


**Total: 16 casos de prueba**

**Configuración técnica**

**Sincronización de red (IdlingResource)**

La app usa Volley para llamadas HTTP asíncronas. Para que Espresso espere a que las respuestas lleguen antes de verificar la UI, se implementó un `CountingIdlingResource` en `EspressoIdlingResource.kt` integrado al `NetworkServiceAdapter`.

```
NetworkServiceAdapter.getAlbums() / getAlbum()
  │── increment()  ← antes de enviar la petición
  └── decrement()  ← al recibir respuesta o error
```

Los tests registran el IdlingResource en `@Before` y lo desregistran en `@After`.
