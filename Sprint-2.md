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
## Resultados
**Xioami redmi note 13 pro API 34 **
View Live version 1.5.0.
<img width="1158" height="940" alt="image" src="https://github.com/user-attachments/assets/86b1e32c-e699-488f-84a2-4ee20ee7b422" />
View Live version actual
<img width="1172" height="1039" alt="image" src="https://github.com/user-attachments/assets/0dfa4b83-ea1b-4f66-85ff-bb466ddc2bba" />
Kotlin allocations version 1.5.0.
<img width="1175" height="557" alt="image" src="https://github.com/user-attachments/assets/22212a58-0699-485e-8cb2-ed3f457fcd02" />
View Live version actual
<img width="1174" height="522" alt="image" src="https://github.com/user-attachments/assets/802477ac-daac-4227-a77d-798882c965b8" />

**Samsung A16 API 36 **
View Live version 1.5.0.
<img width="1149" height="528" alt="image" src="https://github.com/user-attachments/assets/7803a419-13c9-4575-88c9-aa3a18eeb7cf" />
View Live version actual
<img width="1157" height="574" alt="image" src="https://github.com/user-attachments/assets/daa9ab86-08df-4d66-a76d-e6d15e979146" />
Kotlin allocations version 1.5.0.
<img width="1157" height="497" alt="image" src="https://github.com/user-attachments/assets/77a1c7d6-1c8e-474d-9512-45854bb8cb96" />
View Live version actual
<img width="1157" height="494" alt="image" src="https://github.com/user-attachments/assets/586e106b-d331-4fa1-a7a8-388d1e3cc2af" />

# Análisis de perfilación y microoptimizaciones de la aplicación Android

## Contexto general

Se realizó una comparación entre dos versiones de la aplicación en dos dispositivos distintos:

- **Dispositivo 1:** API 34
- **Dispositivo 2:** API 36

Las pruebas se ejecutaron utilizando:

- Live View Telemetry
- Kotlin/Java Allocations
- Memory Profiler
- CPU Profiler

El objetivo fue identificar diferencias de rendimiento entre la versión anterior y la nueva, enfocándose en:

- Consumo de memoria
- Comportamiento del CPU
- Gestión de objetos y allocations
- Estabilidad del heap
- Posibles microoptimizaciones

---

# 1. Análisis general del comportamiento

## 1.1 Uso de CPU

En ambas versiones y dispositivos se observa:

- Un comportamiento relativamente estable del CPU.
- Picos periódicos asociados principalmente al:
  - `RenderThread`
  - tareas asincrónicas
  - procesamiento gráfico.

Sin embargo, en la versión nueva:

- Los picos son más controlados.
- Hay menor variabilidad brusca.
- El renderizado parece más uniforme.

### Hallazgo importante

No se evidencian bloqueos graves del hilo principal (`MainActivity`) ni saturaciones prolongadas del CPU.

Esto indica que:

- La UI mantiene capacidad de respuesta.
- No existen operaciones pesadas continuas en el hilo principal.
- El manejo de tareas en background es aceptable.

---

# 2. Análisis de memoria — API 34

## 2.1 Live Memory View

En las primeras imágenes (API 34):

### Versión anterior

Se observa:

- Incremento progresivo de memoria.
- Saltos abruptos entre los segundos 7 y 10.
- Consumo total cercano a:
  - ~230 MB.

La memoria gráfica (`Graphics`) y nativa (`Native`) ocupan una proporción importante.

### Versión nueva

La nueva versión presenta:

- Mayor estabilidad del heap.
- Menor crecimiento sostenido.
- Liberación de memoria más consistente.
- Disminución gradual después de ciertos eventos.

Esto sugiere:

- Mejor manejo del ciclo de vida.
- Reducción de objetos retenidos.
- Mejor comportamiento del Garbage Collector.

---

## 2.2 Kotlin/Java Allocations

### Versión anterior

Se detecta:

- Alta cantidad de allocations:
  - ~129 mil objetos.
- Elevada presencia de:
  - `Object[]`
  - `String`
  - `byte[]`

Esto puede indicar:

- Creación frecuente de colecciones temporales.
- Conversión innecesaria de strings.
- Re-renderizados repetitivos.
- Serialización/deserialización excesiva.

---

### Versión nueva

Aunque sigue existiendo alta asignación de memoria:

- El número de deallocations aumenta.
- El heap se estabiliza más rápido.
- Se observa mejor reutilización de memoria.

Esto indica:

- Optimización parcial de estructuras temporales.
- Menor retención accidental de objetos.
- Mejor limpieza del heap.

---

# 3. Análisis de memoria — API 36

En el dispositivo con API 36 el comportamiento mejora aún más.

## 3.1 Estabilidad del heap

La nueva versión muestra:

- Curvas más uniformes.
- Menos crecimiento acumulativo.
- Menor fragmentación aparente.
- Liberaciones más agresivas del GC.

Esto probablemente se debe a:

- Mejoras internas de ART en Android 15/API 36.
- Gestión más eficiente del heap nativo.
- Mejor optimización de RenderThread.

---

## 3.2 Comparación visual

### Versión anterior

Presenta:

- Variaciones frecuentes.
- Más ruido en el heap.
- Picos abruptos durante navegación/render.

### Versión nueva

Presenta:

- Heap más plano.
- Menor presión de memoria.
- Reducción visible en uso gráfico.
- Menor oscilación del componente Native.

---

# 4. Hallazgos técnicos importantes

## 4.1 RenderThread dominante

En ambos dispositivos aparece constantemente:

- `RenderThread`

Esto indica que gran parte del costo está en:

- Renderizado UI
- Dibujado de componentes
- Invalidaciones frecuentes
- Recomposición/re-renderizado

---

## 4.2 Alto uso de memoria gráfica

La categoría `Graphics` consume una gran proporción del heap.

Posibles causas:

- Imágenes grandes.
- Recursos no reciclados.
- Overdraw.
- Uso excesivo de composables/views complejas.
- Renderizado innecesario.

---

## 4.3 Allocations frecuentes de String y Object[]

Esto suele indicar:

- Creación reiterativa de listas.
- Uso excesivo de `.map`, `.filter`, `.copy`.
- Strings concatenados repetidamente.
- Re-renderizados de adapters/composables.

---

# 5. Comparación global entre versiones

| Métrica | Versión anterior | Versión nueva |
|---|---|---|
| Estabilidad de memoria | Media | Alta |
| Picos de CPU | Más frecuentes | Más controlados |
| Allocations | Altas | Moderadas |
| Liberación de memoria | Irregular | Más eficiente |
| RenderThread | Más activo | Más estable |
| Heap gráfico | Más variable | Más uniforme |
| Riesgo de GC frecuente | Mayor | Menor |
| Fluidez esperada | Media | Mejorada |

---

# 6. Conclusión general

La nueva versión de la aplicación presenta mejoras claras respecto a la anterior en ambos dispositivos:

- Mejor estabilidad del heap.
- Menor presión de memoria.
- Comportamiento más uniforme del CPU.
- Mejor liberación de objetos.
- Menor crecimiento acumulativo del uso de memoria.

No se observan fugas graves de memoria ni bloqueos críticos del hilo principal, lo que indica una arquitectura relativamente estable.

Sin embargo, todavía existen oportunidades importantes de microoptimización relacionadas con:

- Renderizado UI.
- Uso de memoria gráfica.
- Allocations temporales.
- Reutilización de objetos.
- Recomposición/renderizado innecesario.

Las optimizaciones futuras deberían enfocarse principalmente en:

1. Reducir trabajo del `RenderThread`.
2. Minimizar allocations frecuentes.
3. Optimizar imágenes y recursos gráficos.
4. Mejorar estabilidad del heap en navegación prolongada.

En términos generales, la evolución entre versiones es positiva y demuestra una mejora real en eficiencia y comportamiento de memoria, especialmente visible en el dispositivo con API 36.

# --> Estrategia de Pruebas

link documento estrategia de pruebas: [link-estrategia](https://uniandes-my.sharepoint.com/:w:/g/personal/al_ospinar1_uniandes_edu_co/IQDX3wrqILL0Tbf7XbAILSWcAb-ynSK4P8ZQfzPrl-w0n7c?e=zShWHs)

# --> Pruebas E2E y Resultados

**Herramienta**

**Espresso** (androidx.test.espresso:espresso-core:3.6.1)  
Framework oficial de Android para pruebas de UI instrumentadas (end-to-end).

**Compatibilidad de emulador ->**
Espresso requiere **API 34 (Android 14)** o inferior. Las versiones API 35+ bloquean el acceso por reflexión a `InputManager.getInstance()` que Espresso usa para inyectar eventos táctiles. En el ejemplo se hizo con un Pixel 4 API 34.

**Casos de prueba**
Espresso (androidx.test.espresso:espresso-core:3.6.1)
Framework oficial de Android para pruebas de UI instrumentadas (end-to-end).

Compatibilidad de emulador -> Espresso requiere API 34 (Android 14) o inferior. Las versiones API 35+ bloquean el acceso por reflexión a InputManager.getInstance() que Espresso usa para inyectar eventos táctiles. En el ejemplo se hizo con un Pixel 4 API 34.

Casos de prueba Listado de artistas 

ArtistsListE2ETest — Lista de artistas

#	Caso de prueba	Resultado esperado
1	artistsListIsDisplayed	El RecyclerView de artistas es visible al iniciar la pantalla

2	artistsAreLoadedSuccessfully	Se muestra al menos un artista después de cargar

3	progressBarIsHiddenAfterLoad	El indicador de carga desaparece tras recibir datos

4	swipeRefreshIsDisplayed	El componente SwipeRefreshLayout es visible en pantalla

5	emptyViewIsHiddenWhenArtistsExist	El mensaje de lista vacía no es visible cuando hay artistas

6	clickingFirstArtistNavigatesToDetail	Al tocar el primer artista se navega a la pantalla de detalle

<img width="1830" height="472" alt="image" src="https://github.com/user-attachments/assets/31031283-d3e6-4364-9724-bc154a370ba3" />

ArtistsViewModelTest — Modelo y lógica de artistas

#	Caso de prueba	Resultado esperado
1	artist stores correct values	El modelo Artist almacena id, nombre, imagen, descripción y fecha correctamente

2	artists with same data are equal	Dos objetos Artist con los mismos datos son iguales

3	artists with different id are not equal	Artistas con id distinto no son iguales

4	artists with different name are not equal	Artistas con nombre distinto no son iguales

5	formatDate parses ISO date to readable format	Convierte "1948-07-16T05:00:00.000Z" a "16 jul. 1948"

6	formatDate returns original value when input is invalid	Una fecha inválida retorna el texto original sin lanzar excepción

7	formatDate returns empty string when input is empty	Entrada vacía retorna cadena vacía

8	formatDate handles december	El mes de diciembre se formatea correctamente en español

9	all artists in list have positive id	Todos los artistas de una lista tienen id > 0

10	no artist in list has blank name	Ningún artista tiene nombre en blanco

11	filter by name returns correct result	Filtrar por nombre devuelve únicamente el artista correcto

12	sorted list is alphabetical	La lista ordenada sigue el orden alfabético por nombre

13	empty list has size zero	Una lista vacía tiene tamaño 0

14	empty list isEmpty is true	isEmpty() retorna true en lista vacía

15	non empty list isEmpty is false	isEmpty() retorna false cuando hay artistas

16	empty list triggers empty view logic	La lógica del empty state se activa con lista vacía

17	non empty list triggers recycler visible logic	La lógica del RecyclerView se activa con datos presentes

18	empty view hidden on error regardless of list state	El empty view se oculta cuando hay un mensaje de error

19	error message for no connection is not blank	El mensaje "Sin conexión a internet" no está vacío

20	error message for server error is not blank	El mensaje de error 500 no está vacío

21	error message for not found is not blank	El mensaje de error 404 no está vacío

22	artist with empty birthDate is valid	Un artista sin fecha de nacimiento es un objeto válido

23	artist with empty image is valid	Un artista sin imagen es un objeto válido

<img width="1381" height="710" alt="image" src="https://github.com/user-attachments/assets/fa293bd5-0548-4f5b-96f5-78da39b12c58" />

Total: 29 casos de prueba (6 E2E + 23 unitarios)

Configuración técnica

Sincronización de red (IdlingResource)

La app usa Volley para llamadas HTTP asíncronas. Para que Espresso espere a que las respuestas lleguen antes de verificar la UI, se implementó un CountingIdlingResource en EspressoIdlingResource.kt integrado al NetworkServiceAdapter.

NetworkServiceAdapter.getArtists()
  │── increment()  ← antes de enviar la petición
  └── decrement()  ← al recibir respuesta o error
Los tests registran el IdlingResource en @Before y lo desregistran en @After.

