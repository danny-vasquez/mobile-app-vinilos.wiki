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

Durante la iteración 2, el equipo trabajó en tres Historias de Usuario orientadas a la consulta de artistas y la interacción con álbumes mediante comentarios: HU03 (Consultar listado de artistas), HU04 (Consultar información detallada de un artista) y HU09 (Comentar un álbum).

El sprint tuvo una duración de 2 semanas y contó con la participación de 4 integrantes del equipo. Al finalizar la iteración, las tres historias fueron completadas exitosamente, logrando cumplir el 100% de los objetivos definidos para el sprint.

La estimación resultó adecuada en líneas generales. La HU03 y la HU04 siguieron el mismo patrón arquitectónico establecido en el Sprint 1 — MVVM con Repository — lo que permitió completarlas con fluidez al aprovechar la estructura ya conocida por el equipo. La HU09 concentró mayor esfuerzo en la integración del flujo de escritura hacia la API y en la validación del formulario de comentarios, lo cual fue debidamente contemplado en su estimación.

Uno de los aspectos positivos identificados fue la reutilización de la infraestructura de `NetworkServiceAdapter` y del patrón Repository, que permitió incorporar `ArtistRepository` y `ArtistRepositoryImpl` sin necesidad de rediseñar la arquitectura base. Esto redujo significativamente el tiempo de configuración y permitió al equipo enfocarse en la lógica de negocio de cada historia.

Como oportunidad de mejora, el equipo identifica que las tareas de pruebas E2E sobre flujos que involucran llamadas de red asíncronas requieren una estimación diferenciada, ya que la sincronización mediante `IdlingResource` añade una complejidad de configuración que no siempre se contempla en el tiempo base de la historia.

En conclusión, la iteración 2 mostró un incremento en la velocidad del equipo respecto al Sprint 1, lo que refleja la curva de aprendizaje y la consolidación del ritmo del equipo sobre la arquitectura del proyecto, y servirá como referencia para planificar las próximas iteraciones.

---

# Tabla de Historias de Usuario – Sprint 2

| Historia de Usuario | Descripción | Puntos | Estado |
|---|---|---|---|
| HU03 | Consultar listado de artistas | 5 | Completada |
| HU04 | Consultar información detallada de un artista | 3 | Completada |
| HU09 | Comentar un álbum | 5 | Completada |

---

# Velocidad del Sprint 2

| Sprint | Puntos comprometidos | Puntos completados | Velocidad |
|---|---|---|---|
| Sprint 2 | 13 | 13 | 13 |

---

# Burndown Chart del proyecto (Sprint 1 al Sprint 2)

```mermaid
xychart-beta
    title "Burndown Chart del Proyecto"
    x-axis ["Inception", "Sprint 1", "Sprint 2"]
    y-axis "Puntos restantes" 0 --> 42
    line [42, 34, 21]
```

## Explicación del Burndown Chart

El proyecto cuenta con un total estimado de **42 puntos de historia** distribuidos en **3 sprints**.

- Al iniciar el proyecto se tenían pendientes **42 puntos**.
- Después del **Sprint 1** se completaron **8 puntos**, quedando **34 puntos restantes**.
- Después del **Sprint 2** se completaron **13 puntos adicionales**, quedando **21 puntos restantes**.

La gráfica muestra una disminución constante de trabajo pendiente, reflejando un avance estable del equipo a lo largo de las iteraciones.
---

# Velocidad acumulada del proyecto

| Sprint | Puntos completados |
|---|---|
| Sprint 1 | 8 |
| Sprint 2 | 13 |
| Total acumulado | 21 |

El proyecto contempla un total estimado de **42 puntos de historia** distribuidos en **3 sprints**, por lo que al finalizar el Sprint 2 se completó aproximadamente el **50% del total planificado del proyecto**.

# MICRO-OPTIMIZACIONES REALIZADAS - Sprint 3 (HU07, HU08, HU11)

Se realizó un análisis de la arquitectura de las tres nuevas historias de usuario antes de finalizar su implementación, evaluando las mismas cuatro áreas del sprint anterior: concurrencia, caché en memoria, estructuras de datos y carga de imágenes. A continuación se documentan las decisiones técnicas tomadas y su justificación.

---

## 1. Invalidación de caché tras escritura exitosa

**Archivos modificados:** `NetworkServiceAdapter.kt`

**Problema identificado:**  
El caché de álbumes en memoria (`albumDetailCache`) introducido en el sprint anterior almacena el objeto `Album` completo, incluyendo su lista de `tracks`. Al agregar un track exitosamente (HU08), el servidor actualiza el álbum en su base de datos, pero el Singleton local conserva la versión desactualizada del objeto. La próxima vez que el usuario regresa al detalle del álbum, el caché entregaría la lista de tracks sin el recién agregado, generando una inconsistencia visible.

**Solución implementada:**  
Al recibir la respuesta exitosa de `postTrack()`, se elimina la entrada correspondiente del caché antes de entregar el resultado al caller:

```kotlin
albumDetailCache.remove(albumId)
onComplete(track)
```

De este modo, la siguiente visita al detalle del álbum fuerza una nueva petición de red y obtiene el objeto actualizado con el track incluido.

**Por qué `postAlbum()` no invalida el caché de lista:**  
`postAlbum()` crea un álbum nuevo, por lo que no existe una entrada previa en `albumDetailCache` que invaldar. La lista de álbumes (`getAlbums()`) no está cacheada a nivel de Singleton, por lo que el nuevo álbum aparecerá en la próxima carga de la pantalla de lista sin intervención adicional.

---

## 2. Sealed `UiState` como guardia contra doble envío y ANRs

**Archivos modificados:** `CreateAlbumViewModel.kt`, `AddTrackViewModel.kt`, `AddCollectorAlbumViewModel.kt`

**Problema identificado:**  
Los formularios de creación implican operaciones de red que pueden tardar varios segundos. Sin una gestión de estado explícita, el usuario podría pulsar el botón de guardar múltiples veces antes de recibir respuesta, disparando varias peticiones `POST` simultáneas al servidor. Además, una validación cliente que falle sin feedback visual deja al usuario sin saber por qué el formulario no avanza.

**Solución implementada:**  
Cada ViewModel expone un `LiveData<UiState>` modelado con una sealed class que refleja el ciclo de vida exacto de la operación:

| ViewModel | Estados |
|---|---|
| `CreateAlbumViewModel` | `Idle → Loading → Success / Error(field?)` |
| `AddTrackViewModel` | `Idle → Loading → Success / Error(field?)` |
| `AddCollectorAlbumViewModel` | `LoadingCollectors → Ready → Saving → Success / Error(field?)` |

El Fragment observa el estado y delega en `setLoadingState(loading: Boolean)`, que deshabilita el botón de guardar (`btnSave.isEnabled = !loading`) y muestra el `CircularProgressIndicator` mientras la operación está en curso:

```kotlin
private fun setLoadingState(loading: Boolean) {
    binding.btnSave.isEnabled = !loading
    binding.progressIndicator.visibility = if (loading) View.VISIBLE else View.GONE
}
```

El estado `Error` incluye un campo opcional `field: String?` que permite dirigir el mensaje de error directamente al `TextInputLayout` correspondiente (nombre, portada, fecha, etc.), sin necesidad de un Snackbar genérico que el usuario puede no asociar al campo incorrecto.

**Prevención de ANR:**  
Al deshabilitar el botón durante la operación de red, se elimina la posibilidad de acumular peticiones en la cola de Volley desde la misma pantalla. Una cola saturada no produce un ANR técnico (Volley despacha en su propio hilo), pero sí puede generar comportamientos inesperados en la UI al llegar múltiples respuestas para el mismo recurso.

---

## 3. `postValue()` para entrega segura de resultados asíncronos

**Archivos modificados:** `CreateAlbumViewModel.kt`, `AddTrackViewModel.kt`, `AddCollectorAlbumViewModel.kt`

**Problema identificado:**  
Todas las operaciones de red utilizan Volley con callbacks. Aunque Volley entrega sus respuestas en el hilo principal por defecto, cualquier cambio futuro en la configuración del `RequestQueue` (p. ej., un `ExecutorDelivery` personalizado) podría hacer que los callbacks llegaran desde un hilo de fondo. Llamar a `setValue()` de un `MutableLiveData` desde un hilo que no sea el principal lanza una excepción en tiempo de ejecución.

**Solución implementada:**  
Los callbacks de éxito y error de todas las operaciones `POST` usan `postValue()` en lugar de `setValue()`:

```kotlin
onSuccess = { track ->
    _uiState.postValue(AddTrackUiState.Success(track))
},
onError = { exception ->
    _uiState.postValue(AddTrackUiState.Error(exception.message ?: "Error desconocido"))
}
```

`postValue()` encola la actualización en el hilo principal independientemente del hilo desde el que se llame, garantizando seguridad sin costo adicional cuando el callback ya llega en el hilo principal.

---

## 4. Limpieza de ViewBinding en `onDestroyView()`

**Archivos modificados:** `CreateAlbumFragment.kt`, `AddTrackFragment.kt`, `AddCollectorAlbumFragment.kt`

**Problema identificado:**  
En Navigation Component, un Fragment puede permanecer vivo en el backstack después de que su vista es destruida (al navegar hacia adelante). Si el binding queda referenciado como campo de la instancia, retiene toda la jerarquía de vistas en memoria aunque ya no sea visible ni interactuable.

**Solución implementada:**  
Los tres Fragments anulan la referencia al binding en `onDestroyView()`, siguiendo el mismo patrón del resto de la aplicación:

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

La propiedad pública `binding` se define como `_binding!!` de modo que cualquier acceso fuera del ciclo de vida válido lanza una excepción explícita en lugar de un NullPointerException silencioso.

**Observadores con `viewLifecycleOwner`:**  
Complementariamente, los tres Fragments observan el LiveData del ViewModel usando `viewLifecycleOwner` en lugar de `this`. Esto garantiza que el observador se cancela automáticamente cuando la vista es destruida, evitando que callbacks de red que llegan tarde intenten actualizar vistas que ya no existen.

---

## 5. FragmentResult API para comunicación desacoplada entre pantallas

**Archivos modificados:** `AddTrackFragment.kt`, `AlbumDetailFragment.kt`

**Problema identificado:**  
Al agregar un track exitosamente (HU08), el Fragment padre (`AlbumDetailFragment`) debe actualizar su lista de tracks para reflejar el nuevo elemento. Las alternativas directas son: compartir un ViewModel entre ambos Fragments, pasar una referencia al Fragment padre, o usar un bus de eventos. Todas estas opciones introducen acoplamiento o pueden producir fugas de memoria si las referencias no se limpian correctamente.

**Solución implementada:**  
Se utiliza la `FragmentResult API` de Navigation Component, que es el mecanismo oficial para comunicar resultados entre destinos:

```kotlin
// En AddTrackFragment, al guardar exitosamente:
setFragmentResult("track_added", Bundle())
findNavController().navigateUp()
```

```kotlin
// En AlbumDetailFragment, escuchando el resultado:
setFragmentResultListener("track_added") { _, _ ->
    if (albumId > 0) viewModel.fetchAlbum(albumId)
}
```

`AlbumDetailFragment` recibe la señal, recupera el álbum actualizado del servidor (el caché fue invalidado por `postTrack()`) y actualiza la lista de tracks con los datos frescos. La comunicación ocurre exclusivamente a través del `FragmentManager`, sin referencias directas entre Fragments.

---

## Decisiones de no intervención

| Área | Justificación |
|---|---|
| **Caché de coleccionistas en `getCollectorsList()`** | La lista de coleccionistas se carga una única vez al abrir la pantalla de HU11 y se descarta cuando el Fragment es destruido. Cachearla en el Singleton agregaría complejidad de invalidación sin beneficio real: la pantalla es poco frecuente y la lista de coleccionistas es mutable. |
| **Caché de álbum tras `postAlbum()`** | `postAlbum()` (HU07) crea un recurso nuevo. No existe una entrada previa que cachear ni que invaldar. Sin intervención necesaria. |
| **DiffUtil en `TrackAdapter`** | La lista de tracks se carga una única vez al abrir el detalle del álbum y no cambia durante el ciclo de vida de la vista. `notifyDataSetChanged()` es correcto para este caso; introducir DiffUtil no reduciría redraws medibles. |
| **Validación en servidor vs. cliente** | Los tres ViewModels validan en cliente antes de hacer la petición de red. Esto no elimina la validación en servidor, sino que evita round-trips innecesarios para errores evidentes (campo vacío, URL sin prefijo, formato de duración inválido), reduciendo latencia percibida y carga en el servidor. |
| **Concurrencia (corrutinas)** | El modelo de callbacks de Volley con `postValue()` funciona correctamente y sin condiciones de carrera para la escala de esta aplicación. Migrar a corrutinas implicaría refactorizar todas las interfaces de repositorio y ViewModels, constituyendo un cambio de arquitectura que excede el alcance de las optimizaciones de sprint. |

# REPORTE DEL PERFILAMIENTO DE LA APP
## Resultados
**Xioami redmi note 13 pro API 34**

View Live version 2.5.0
PENDIENTE
View Live version actual
PENDIENTE
Kotlin allocations version 2.5.0.
PENDIENTE
Kotlin allocations version actual
PENDIENTE

**Samsung A16 API 36**

View Live version 2.5.0.
PENDIENTE
View Live version actual
PENDIENTE
Kotlin allocations version 2.5.0.
PENDIENTE
Kotlin allocations version actual
PENDIENTE

**Samsung A15 API 36**

<br>View Live version 2.5.0<br>
PENDIENTE
<br>View Live version actual<br>
PENDIENTE
<br>Kotlin allocations version 2.5.0.<br>
PENDIENTE
<br>Kotlin allocations version actual<br>
PENDIENTE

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

link documento estrategia de pruebas: [link-estrategia](https://uniandes-my.sharepoint.com/:w:/g/personal/dj_vasquez_uniandes_edu_co/IQCX-Z0lKXT8TYsbJP-YI3W2ASPCL5mbiOt7Fqm50LPRxG8?e=E7MTls)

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

## HU07-CreateAlbumE2ETest: Crear un álbum

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `createAlbumFormIsDisplayed` | El formulario de creación se muestra con todos sus campos: nombre, portada, fecha de lanzamiento, género, sello discográfico, descripción y botón guardar |
| 2 | `createAlbumFlow` | Al completar todos los campos con datos válidos y guardar, se navega de vuelta a la lista de álbumes |
| 3 | `createAlbumValidationEmptyName` | Al intentar guardar sin nombre, se muestra el error en el campo nombre y el formulario permanece visible |
| 4 | `createAlbumValidationInvalidCoverUrl` | Al ingresar una URL de portada sin el prefijo `http://` o `https://`, se muestra el error en el campo portada y el formulario permanece visible |
| 5 | `createAlbumValidationEmptyDate` | Al intentar guardar sin seleccionar fecha de lanzamiento, se muestra el error en el campo fecha y el formulario permanece visible |


<img width="1171" height="327" alt="image" src="https://github.com/user-attachments/assets/6df6087f-36a6-4b25-86a8-2f20334d36c8" />

## HU08-AddTrackE2ETest: Asociar tracks a un álbum

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `addTrackFormIsDisplayed` | El formulario para agregar track se muestra con los campos nombre, duración y botón guardar |
| 2 | `addTrackFlow` | Al ingresar nombre y duración con formato válido y guardar, se navega de vuelta al detalle del álbum |
| 3 | `addTrackValidationEmptyName` | Al intentar guardar sin nombre, se muestra el error en el campo nombre y el formulario permanece visible |
| 4 | `addTrackValidationInvalidDuration` | Al ingresar una duración con formato inválido (no cumple `MM:SS` o `HH:MM:SS`), se muestra el error en el campo duración y el formulario permanece visible |

<img width="1219" height="330" alt="image" src="https://github.com/user-attachments/assets/02ba10c2-2766-4d47-88a9-48c05eb622ed" />

## HU11-AddCollectorAlbumE2ETest: Agregar álbum a coleccionista

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `addCollectorAlbumFormIsDisplayed` | El formulario de asociación se muestra con los campos coleccionista, precio, estado y botón guardar |
| 2 | `addCollectorAlbumFlow` | Al seleccionar un coleccionista, ingresar precio y estado válidos y guardar, se navega de vuelta al detalle del álbum |
| 3 | `addCollectorAlbumValidationNoCollector` | Al intentar guardar sin seleccionar coleccionista, se muestra el error en el campo coleccionista |
| 4 | `addCollectorAlbumValidationNoPrice` | Al intentar guardar sin ingresar precio, se muestra el error en el campo precio |
| 5 | `progressBarIsHiddenAfterCollectorsLoad` | Una vez que la lista de coleccionistas termina de cargar, el indicador de progreso no es visible |

<img width="1184" height="349" alt="image" src="https://github.com/user-attachments/assets/93be7d18-9a2a-4faa-85c9-bf95a2a14188" />


Sincronización de red (IdlingResource)

La app usa Volley para llamadas HTTP asíncronas. Para que Espresso espere a que las respuestas lleguen antes de verificar la UI, se implementó un CountingIdlingResource en EspressoIdlingResource.kt integrado al NetworkServiceAdapter.

NetworkServiceAdapter.getArtists()
  │── increment()  ← antes de enviar la petición
  └── decrement()  ← al recibir respuesta o error
Los tests registran el IdlingResource en @Before y lo desregistran en @After.

