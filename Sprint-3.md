# HUs A DESARROLLAR

| ID   | Historia de Usuario                     |
|------|----------------------------------------|
| HU07 |  Crear un álbum          |
| HU08 | Asociar tracks a un álbum |
| HU11 | Agregar álbum a coleccionista |

# DISEÑO ARQUITECTÓNICO

**Diagrama de paquetes:**
<img width="1101" height="716" alt="image" src="https://github.com/user-attachments/assets/d0284dcb-b637-439b-9971-fd6110bae010" />


**Diagrama de componentes:**
<img width="1117" height="777" alt="image" src="https://github.com/user-attachments/assets/ca1fac68-4917-428a-8d06-18b1c609c80f" />



**Diagrama de clases:**

<img width="1307" height="787" alt="image" src="https://github.com/user-attachments/assets/d6f130ec-bf7a-4c51-b8aa-f70644698247" />
<img widt
h="1141" height="505" alt="image" src="https://github.com/user-attachments/assets/0218ba6f-83e9-4015-8cda-799a7e76466d" />


para una visualizacion mas clara adjunto archivo de diagramacion.
[Diagramas_Sprint3.drawio](https://github.com/user-attachments/files/27904522/Diagramas_Sprint3.drawio)



# Reflexión de la estimación – Iteración 2

Durante la iteración 2, el equipo trabajó en tres Historias de Usuario orientadas a la gestión activa de contenido dentro de la aplicación: creación de álbumes, asociación de tracks y vinculación de álbumes a coleccionistas. La planeación inicial contempló un total de 13 puntos de historia, distribuidos en la HU07 con 5 puntos, la HU08 con 3 puntos y la HU11 con 5 puntos.

El sprint tuvo una duración de 2 semanas y contó con la participación de 4 integrantes del equipo. Al finalizar la iteración, las tres historias fueron completadas exitosamente, logrando cumplir el 100% de los objetivos definidos para el sprint.

La estimación resultó apropiada en términos generales, aunque la HU07 y la HU11 demandaron una atención particular en la validación de formularios y en el manejo de respuestas de la API para operaciones de escritura (POST), lo que implicó un esfuerzo ligeramente mayor al anticipado en las pruebas de integración. Sin embargo, este esfuerzo se compensó gracias a la infraestructura de red y de repositorio ya establecida en el sprint anterior, que facilitó la extensión de `NetworkServiceAdapter` y la incorporación de `CollectorRepository` sin necesidad de rediseñar la arquitectura base.

Uno de los aspectos positivos identificados fue la solidez de la arquitectura MVVM construida en la iteración previa: agregar `AddAlbumViewModel` y `CollectorViewModel` siguió un patrón claro y conocido por todo el equipo, lo que redujo la curva de aprendizaje y aceleró el desarrollo. Asimismo, la separación entre interfaces de repositorio e implementaciones permitió avanzar en paralelo sobre distintas HUs sin generar conflictos de integración.

Como oportunidad de mejora, el equipo identifica que las historias de usuario que involucran flujos de escritura hacia la API (POST/asociaciones) requieren criterios de aceptación más detallados desde la planeación, especialmente en lo referente a manejo de errores, estados de carga y retroalimentación visual al usuario. Esto permitiría estimar con mayor precisión el esfuerzo real de pruebas en estas tareas.

En conclusión, la iteración 2 reflejó un incremento en la velocidad del equipo respecto a la iteración 1, alcanzando 13 puntos completados por sprint. Este aumento es consistente con el nivel de madurez técnica acumulada y con la familiaridad del equipo con los patrones arquitectónicos del proyecto, y servirá como referencia base para la planificación de futuras iteraciones.
---

# Tabla de Historias de Usuario – Sprint 3

| Historia de Usuario | Descripción | Puntos | Estado |
|---|---|---|---|
| HU07 | Crear un álbum | 5 | Completada |
| HU08 | Asociar tracks a un álbum | 3 | Completada |
| HU11 | Agregar álbum a coleccionista | 5 | Completada |

---

# Velocidad del Sprint 2

| Sprint | Puntos comprometidos | Puntos completados | Velocidad |
|---|---|---|---|
| Sprint 2 | 8 | 8 | 8 |

---

# Gráfica de velocidad del Sprint 2

<img width="1400" height="1000" alt="velocidad" src="https://github.com/user-attachments/assets/09ec31d2-418b-4fab-bc7a-2b56857f3c7a" />

# MICRO-OPTIMIZACIONES REALIZADAS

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


# REPORTE DEL PERFILAMIENTO DE LA APP
## Resultados
**Xioami redmi note 13 pro API 34**

View Live version 1.5.0
<img width="1158" height="940" alt="image" src="https://github.com/user-attachments/assets/86b1e32c-e699-488f-84a2-4ee20ee7b422" />
View Live version actual
<img width="1172" height="1039" alt="image" src="https://github.com/user-attachments/assets/0dfa4b83-ea1b-4f66-85ff-bb466ddc2bba" />
Kotlin allocations version 1.5.0.
<img width="1175" height="557" alt="image" src="https://github.com/user-attachments/assets/22212a58-0699-485e-8cb2-ed3f457fcd02" />
Kotlin allocations version actual
<img width="1174" height="522" alt="image" src="https://github.com/user-attachments/assets/802477ac-daac-4227-a77d-798882c965b8" />

**Samsung A16 API 36**

View Live version 1.5.0.
<img width="1149" height="528" alt="image" src="https://github.com/user-attachments/assets/7803a419-13c9-4575-88c9-aa3a18eeb7cf" />
View Live version actual
<img width="1157" height="574" alt="image" src="https://github.com/user-attachments/assets/daa9ab86-08df-4d66-a76d-e6d15e979146" />
Kotlin allocations version 1.5.0.
<img width="1157" height="497" alt="image" src="https://github.com/user-attachments/assets/77a1c7d6-1c8e-474d-9512-45854bb8cb96" />
Kotlin allocations version actual
<img width="1157" height="494" alt="image" src="https://github.com/user-attachments/assets/586e106b-d331-4fa1-a7a8-388d1e3cc2af" />

**Samsung A15 API 36**

<br>View Live version 1.5.0<br>
<img width="717" height="505" alt="image" src="https://github.com/user-attachments/assets/8e925085-b731-4e09-bed7-03dfceab9ca1" />
<br>View Live version actual<br>
<img width="661" height="450" alt="image" src="https://github.com/user-attachments/assets/c81af9f6-22f5-48c4-abfe-575772d3ef6f" />
<br>Kotlin allocations version 1.5.0.<br>
<img width="1050" height="667" alt="image" src="https://github.com/user-attachments/assets/92351741-3129-4bec-af18-b97aa2ec7d50" />
<br>Kotlin allocations version actual<br>
<img width="942" height="717" alt="image" src="https://github.com/user-attachments/assets/6b6a299b-5d13-492e-a1c6-9cc47f50dc1c" />

# Análisis de perfilación y microoptimizaciones de la aplicación Android

## Contexto general

Se realizó una comparación entre dos versiones de la aplicación en dos dispositivos distintos:

- **Dispositivo 1:** API 34
- **Dispositivo 2:** API 36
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

---

# ANÁLISIS DE ACCESIBILIDAD

---
# ESTRATEGIA DE PRUEBAS

link documento estrategia de pruebas: [link-estrategia](https://uniandes-my.sharepoint.com/:w:/g/personal/al_ospinar1_uniandes_edu_co/IQDX3wrqILL0Tbf7XbAILSWcAb-ynSK4P8ZQfzPrl-w0n7c?e=zShWHs)

# PRUEBAS E2E Y RESULTADOS

**Herramienta**

**Espresso** (androidx.test.espresso:espresso-core:3.6.1)  
Framework oficial de Android para pruebas de UI instrumentadas (end-to-end).

**Compatibilidad de emulador ->**
Espresso requiere **API 34 (Android 14)** o inferior. Las versiones API 35+ bloquean el acceso por reflexión a `InputManager.getInstance()` que Espresso usa para inyectar eventos táctiles. En el ejemplo se hizo con un Pixel 4 API 34.

**Casos de prueba**
Espresso (androidx.test.espresso:espresso-core:3.6.1)
Framework oficial de Android para pruebas de UI instrumentadas (end-to-end).

Compatibilidad de emulador -> Espresso requiere API 34 (Android 14) o inferior. Las versiones API 35+ bloquean el acceso por reflexión a InputManager.getInstance() que Espresso usa para inyectar eventos táctiles. En el ejemplo se hizo con un Pixel 4 API 34.

## ArtistsListE2ETest — Lista de artistas

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `artistsListIsDisplayed` | El RecyclerView de artistas es visible al navegar a la pestaña de artistas |
| 2 | `artistsAreLoadedSuccessfully` | Se muestra al menos un artista después de cargar |
| 3 | `progressBarIsHiddenAfterLoading` | El indicador de carga desaparece tras recibir datos |
| 4 | `emptyViewIsHiddenWhenArtistsExist` | El mensaje de lista vacía no es visible cuando hay artistas |
| 5 | `clickingFirstArtistNavigatesToDetail` | Al tocar el primer artista se navega a la pantalla de detalle |
Configuración técnica

<img width="1339" height="391" alt="image" src="https://github.com/user-attachments/assets/6d1a6b2e-c745-4029-9be6-eaf11e7f3604" />

## ArtistDetailE2ETest — Detalle de artista

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `artistDetailScrollViewIsDisplayed` | El contenido del detalle es visible tras cargar |
| 2 | `artistNameIsDisplayedAndNotEmpty` | El nombre del artista es visible y no está vacío |
| 3 | `artistDateIsDisplayed` | La fecha del artista es visible |
| 4 | `artistDescriptionIsDisplayed` | La descripción del artista es visible |
| 5 | `artistImageIsDisplayed` | La imagen del artista es visible |
| 6 | `progressBarIsHiddenAfterLoading` | El indicador de carga desaparece tras recibir los datos del artista |

<img width="1283" height="397" alt="image" src="https://github.com/user-attachments/assets/aed17187-9866-4ed4-985f-fdd55fda7b90" />

## CommentE2ETest — Comentarios en álbum

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `testAddCommentFlow` | Al completar todos los campos del formulario y guardar, se muestra el mensaje de éxito |
| 2 | `testAddCommentValidation` | Al intentar guardar con el formulario vacío, se muestra el mensaje de error de campos obligatorios |

<img width="1283" height="387" alt="image" src="https://github.com/user-attachments/assets/0c854e96-d010-4d4d-be4c-41cb8591d45e" />

Sincronización de red (IdlingResource)

La app usa Volley para llamadas HTTP asíncronas. Para que Espresso espere a que las respuestas lleguen antes de verificar la UI, se implementó un CountingIdlingResource en EspressoIdlingResource.kt integrado al NetworkServiceAdapter.

NetworkServiceAdapter.getArtists()
  │── increment()  ← antes de enviar la petición
  └── decrement()  ← al recibir respuesta o error
Los tests registran el IdlingResource en @Before y lo desregistran en @After.

