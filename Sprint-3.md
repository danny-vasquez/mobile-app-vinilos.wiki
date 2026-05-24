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

# REPORTE DEL PERFILAMIENTO DE LA APP v2.5.0
## Resultados
**Xioami redmi note 13 pro API 34**

View Live version 2.0.0

<img width="921" height="816" alt="image" src="https://github.com/user-attachments/assets/e75f7e1a-994e-4667-a2fe-e5d49938e5bb" />

View Live version actual

<img width="921" height="446" alt="image" src="https://github.com/user-attachments/assets/59337538-b751-423e-862c-fa11cb113d7a" />

Kotlin allocations version 2.0.0.

<img width="921" height="436" alt="image" src="https://github.com/user-attachments/assets/d30a5e97-52e8-4248-90af-2c2a72ef2de8" />

Kotlin allocations version actual

<img width="921" height="463" alt="image" src="https://github.com/user-attachments/assets/4fe9f6f8-2580-4c00-80f6-ef5516c27fae" />

**Samsung A16 API 36**

View Live version 2.0.0.

<img width="921" height="457" alt="image" src="https://github.com/user-attachments/assets/aa338c26-5eb2-48c9-894a-f4d85412b11d" />

View Live version actual

<img width="921" height="423" alt="image" src="https://github.com/user-attachments/assets/f0a733d5-8b21-4f3c-9913-ee66373ba987" />

Kotlin allocations version 2.0.0.

<img width="921" height="393" alt="image" src="https://github.com/user-attachments/assets/d1d8b758-f075-49d2-8021-a2bec8ca65ac" />

Kotlin allocations version actual

<img width="921" height="466" alt="image" src="https://github.com/user-attachments/assets/5f4bdf9c-2226-488d-bdea-a6d2114bfdf2" />


# Análisis de perfilación y microoptimizaciones de la aplicación Android  
## Comparación entre versión 2.0 y versión actual

---

# Contexto general

Se realizó una nueva sesión de perfilamiento comparando:

- **Versión 2.0**
- **Versión actual optimizada**

Las pruebas fueron ejecutadas en dos dispositivos:

- **Xiaomi Redmi Note 13 Pro — API 34**
- **Samsung A16 — API 36**
- **Samsung A15 —  API 36**
Utilizando las herramientas de Android Studio Profiler:

- Live View Telemetry
- Kotlin/Java Allocations
- Memory Profiler
- CPU Profiler

El objetivo principal fue evaluar:

- Evolución del rendimiento.
- Consumo de memoria.
- Estabilidad del heap.
- Gestión de allocations.
- Comportamiento del Garbage Collector.
- Impacto de las optimizaciones implementadas.

---

## 1. Análisis general del comportamiento

### 1.1 Estabilidad de la aplicación

En ambas APIs se observa que la versión actual presenta una ejecución más estable comparada con la versión 2.0.

Los principales indicadores observados fueron:

- Menor crecimiento progresivo de memoria.
- Reducción de fluctuaciones abruptas.
- Mejor comportamiento del heap.
- Menor presión del Garbage Collector.
- Mayor estabilidad del `RenderThread`.

La aplicación mantiene capacidad de respuesta durante toda la sesión de prueba, sin bloqueos críticos del hilo principal (`MainActivity`).

---

## 2. Análisis de perfilamiento — API 34  
### Xiaomi Redmi Note 13 Pro

---

### 2.1 Live View Telemetry

## Versión 2.0

En la versión 2.0 se observa:

- Incremento constante del heap.
- Picos frecuentes de CPU.
- Mayor actividad del `RenderThread`.
- Uso elevado de memoria gráfica (`Graphics`) y memoria nativa (`Native`).
- Variaciones abruptas durante navegación y renderizado.

La memoria total alcanza valores elevados, indicando una mayor presión sobre el heap de la aplicación.

---

## Versión actual

La versión actual presenta:

- Curvas de memoria más uniformes.
- Menor crecimiento acumulativo.
- Estabilización progresiva del heap.
- Menor variación entre eventos de navegación.
- Reducción visible de picos en CPU.

También se observa:

- Liberación de memoria más eficiente.
- Menor permanencia de objetos temporales.
- Mejor comportamiento del Garbage Collector.

---

### 2.2 Kotlin/Java Allocations

## Versión 2.0

La versión 2.0 muestra:

- Alta cantidad de allocations.
- Creación frecuente de:
  - `Object[]`
  - `String`
  - `byte[]`
- Mayor número de objetos temporales retenidos.

Esto sugiere:

- Uso intensivo de estructuras temporales.
- Posibles recomposiciones innecesarias.
- Procesamiento redundante de datos.
- Conversión frecuente de strings.

---

## Versión actual

En la versión actual se evidencia:

- Menor presión de allocations.
- Mayor equilibrio entre allocations y deallocations.
- Mejor reutilización del heap.
- Reducción de objetos retenidos.

Además:

- El heap se estabiliza más rápidamente.
- Las curvas presentan menos ruido.
- Se reduce la fragmentación aparente de memoria.

---

## 3. Análisis de perfilamiento — API 36  
## Samsung A16

---

### 3.1 Live View Telemetry

## Versión 2.0

En API 36 la versión 2.0 mantiene:

- Picos periódicos de CPU.
- Actividad elevada del `RenderThread`.
- Variabilidad considerable del heap.
- Uso importante de memoria gráfica.

Aunque Android 15/API 36 mejora el manejo interno de memoria, aún se observa presión moderada del heap.

---

## Versión actual

La versión actual muestra una mejora considerable:

- Curvas más estables.
- Heap más uniforme.
- Menor oscilación de memoria nativa.
- Menor crecimiento sostenido.
- Liberación de memoria más agresiva y eficiente.

El comportamiento general es más consistente durante toda la ejecución.

---

### 3.2 Kotlin/Java Allocations

## Versión 2.0

Se observa:

- Alta creación de objetos temporales.
- Variabilidad importante del heap.
- Incremento progresivo de allocations durante navegación.

Las estructuras más frecuentes continúan siendo:

- `Object[]`
- `String`
- `byte[]`

---

## Versión actual

En la versión actual:

- Las allocations se mantienen más controladas.
- El heap se estabiliza rápidamente después de eventos de interacción.
- Existe una mejor compensación entre allocations y limpieza de memoria.

Esto reduce:

- Frecuencia del Garbage Collector.
- Riesgo de pausas de renderizado.
- Presión sobre memoria nativa.

---

## 4. Hallazgos técnicos relevantes

---

### 4.1 RenderThread como principal consumidor

En ambas APIs se identifica una actividad importante del:

- `RenderThread`

Esto indica que el principal costo de la aplicación sigue estando relacionado con:

- Renderizado de UI.
- Dibujado de componentes.
- Actualización de vistas.
- Recomposición de interfaces.

Aunque la versión actual mejora este comportamiento, aún existen oportunidades de optimización.

---

### 4.2 Consumo gráfico elevado

La memoria `Graphics` representa una parte importante del heap en ambas versiones.

Esto puede estar relacionado con:

- Imágenes de alta resolución.
- Overdraw.
- Componentes visuales complejos.
- Renderizados frecuentes.
- Recursos no reciclados correctamente.

---

### 4.3 Alta presencia de Strings y Object[]

Las allocations frecuentes de estas estructuras sugieren:

- Construcción reiterativa de listas.
- Conversión constante de datos.
- Operaciones repetitivas de transformación.
- Posibles recomposiciones innecesarias.


---

## 5. Comparación global entre versiones

| Métrica | Versión 2.0 | Versión actual |
|---|---|---|
| Estabilidad del heap | Media | Alta |
| Picos de CPU | Frecuentes | Más controlados |
| Allocations | Elevadas | Moderadas |
| Liberación de memoria | Irregular | Más eficiente |
| RenderThread | Alta actividad | Más estable |
| Heap gráfico | Variable | Más uniforme |
| Presión del GC | Moderada/Alta | Moderada |
| Fluidez esperada | Media | Mejorada |

---

## 6. Conclusión general

La versión actual de la aplicación presenta mejoras significativas respecto a la versión 2.0 en ambos dispositivos evaluados.

Las optimizaciones implementadas lograron:

- Mejor estabilidad del heap.
- Menor crecimiento acumulativo de memoria.
- Reducción de presión sobre el Garbage Collector.
- Menor variabilidad del CPU.
- Mejor comportamiento de allocations/deallocations.
- Mayor estabilidad del renderizado UI.

No se identificaron fugas críticas de memoria ni bloqueos importantes del hilo principal, lo cual indica una arquitectura más madura y estable.

Sin embargo, aún existen oportunidades importantes de microoptimización relacionadas principalmente con:

- Renderizado UI.
- Uso de memoria gráfica.
- Recomposición innecesaria.
- Allocations temporales.
- Reutilización de objetos.

Las futuras mejoras deberían enfocarse en:

1. Reducir trabajo del `RenderThread`.
2. Optimizar imágenes y recursos visuales.
3. Minimizar allocations temporales.
4. Mejorar estabilidad del heap durante sesiones prolongadas.
5. Optimizar recomposición y renderizado de interfaces.


En términos generales, la evolución entre la versión 2.0 y la versión actual es positiva y demuestra una mejora clara en eficiencia, estabilidad y administración de recursos en ambas APIs evaluadas.

---

# ANÁLISIS DE ACCESIBILIDAD
## 1. Verificación con Android Lint

Como primer paso del análisis de accesibilidad, se ejecutó **Android Lint** sobre el proyecto para detectar advertencias relacionadas con accesibilidad en los archivos de layout y código fuente.

### Resultado

No se encontraron advertencias de accesibilidad en el análisis de Lint.

Android Lint revisa de forma estática aspectos como:

- Ausencia de atributos `contentDescription` en elementos de imagen (`ImageView`, `ImageButton`).
- Campos de texto sin etiquetas asociadas.
- Elementos interactivos sin descripción accesible.
- Uso incorrecto de tamaños de texto fijos que impidan el escalado con las preferencias del usuario.

El resultado limpio confirma que los layouts existentes cumplen con las verificaciones estáticas básicas de accesibilidad que ofrece la herramienta.

---

## 2. Análisis con App de Prueba de Accesibilidad de Google

Se utilizó la **App de Prueba de Accesibilidad de Google (Accessibility Scanner)** ejecutada sobre un dispositivo físico Android. La herramienta evalúa en tiempo de ejecución aspectos como relaciones de contraste entre texto/íconos y sus fondos, tamaño de áreas táctiles, descripciones de contenido para lectores de pantalla (TalkBack) y agrupación lógica de elementos interactivos.

### 2.1 Pantalla analizada: Crear Álbum (`fragment_create_album.xml`)

**Issue 1: Contraste bajo en íconos de dropdown (ratio 1.19, mínimo requerido 3.0)**

`tilGenre` y `tilRecordLabel` no tenían `app:endIconTint` explícito; Material3 aplicaba un tint oscuro sobre el fondo oscuro de la app.

Corrección aplicada: se agregó `app:endIconTint="@color/artist_on_surface_variant"` a ambos dropdowns.

---

**Issue 2: Contraste bajo en hint inline de campos de texto (ratio 1.19, mínimo requerido 4.5)**

`android:textColorHint` no estaba definido explícitamente en los `TextInputEditText`. El hint inline heredaba un color oscuro del sistema en lugar del hint flotante, que sí estaba controlado por `app:hintTextColor`.

Corrección aplicada: se agregó `android:textColorHint="@color/artist_on_surface_variant"` a los 6 campos del formulario.

---

**Issue 3: Descripciones idénticas en dropdowns**

Los campos de Género y Sello generaban el mismo texto en TalkBack: "Mostrar menú desplegable", sin distinción entre ambos.

Corrección aplicada: se agregó `app:endIconContentDescription` único a cada dropdown usando los strings `@string/content_desc_select_genre` y `@string/content_desc_select_record_label`.

---

**Issue 4: ViewGroup de altura fija con texto ajustable**

La Toolbar tenía `layout_height="56dp"` fijo, lo que causaba texto cortado cuando el usuario configuraba tamaños de fuente grandes mediante las opciones de accesibilidad del sistema.

Corrección aplicada: se cambió a `layout_height="wrap_content"` con `android:minHeight="56dp"`.

---

### 2.2 Pantalla analizada: Lista de Artistas (`fragment_artists.xml`)

**Issue 1: Contraste bajo en ícono vinyl (ratio 2.66, mínimo requerido 3.0)**

El ícono usaba `app:tint="@color/md_theme_primary"` (`#6750A4`) sobre el fondo `#1C1B1F`.

Corrección aplicada: se cambió a `@color/md_theme_primary_container` (`#EADDFF`), alcanzando un ratio de contraste de aproximadamente 12:1.

---

**Issue 2: Contraste bajo en texto "VINILOS" (ratio 2.66, mínimo requerido 4.5)**

`android:textColor="@color/md_theme_primary"` (`#6750A4`) sobre fondo oscuro no superaba el umbral WCAG AA para texto.

Corrección aplicada: se cambió a `@color/md_theme_primary_container` (`#EADDFF`).

---

### 2.3 Corrección adicional preventiva: Lista de Álbumes (`fragment_albums.xml`)

El encabezado "VINILOS" en la pantalla de álbumes presentaba el mismo patrón de contraste insuficiente (ícono vinyl + texto con `@color/md_theme_primary`). Si bien el scanner no lo reportó explícitamente en esta pantalla, se aplicó la misma corrección de forma preventiva.

---

### 2.4 Issue descartado: Barra de navegación inferior (ratio 1.01)

El scanner detectó colores `#2F2B38`/`#2F2C39` en la barra de navegación inferior. Estos valores no corresponden a los colores definidos en la app (`bottom_nav_colors.xml` define el estado inactivo como `#9E9E9E` sobre `#2B2930`, con un ratio de aproximadamente 5.8:1 que supera el umbral WCAG AA). Los colores detectados son un artefacto del overlay de elevación de superficie de Material3 en dark mode, fuera del control de la aplicación. El propio scanner indicó que este caso requería revisión manual y no fue corregido.

---

### 2.5 Strings de accesibilidad añadidas a `strings.xml`

| Clave | Valor |
|---|---|
| `content_desc_select_genre` | "Seleccionar género" |
| `content_desc_select_record_label` | "Seleccionar sello discográfico" |
| `content_desc_app_logo` | "Logo de Vinilos" |

---

### 2.6 Archivos modificados

| Archivo | Cambios realizados |
|---|---|
| `fragment_create_album.xml` | Contraste de íconos dropdown, contraste de hints, content descriptions únicas, altura de Toolbar |
| `fragment_artists.xml` | Contraste de ícono vinyl y texto del encabezado |
| `fragment_albums.xml` | Contraste de ícono vinyl y texto del encabezado (corrección preventiva) |
| `strings.xml` | Tres nuevos strings de accesibilidad |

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

---

# Pruebas Unitarias — HU07, HU08, HU11

## HU07 — CreateAlbumViewModelTest: Crear un álbum

| # | Prueba |
|---|---|
| 1 | `initial state is Idle` |
| 2 | `createAlbum with valid data transitions to Success` |
| 3 | `createAlbum with empty name results in Error on name field` |
| 4 | `createAlbum with blank name results in Error` |
| 5 | `createAlbum with empty cover results in Error on cover field` |
| 6 | `createAlbum with invalid cover URL not starting with http results in Error` |
| 7 | `createAlbum with plain string as cover URL results in Error` |
| 8 | `createAlbum with https cover URL is accepted` |
| 9 | `createAlbum with empty releaseDate results in Error on releaseDate field` |
| 10 | `createAlbum with empty description results in Error on description field` |
| 11 | `createAlbum with empty genre results in Error on genre field` |
| 12 | `createAlbum with empty recordLabel results in Error on recordLabel field` |
| 13 | `createAlbum API error transitions to Error state without field` |
| 14 | `resetState transitions back to Idle` |

---

## HU08 — AddTrackViewModelTest: Asociar tracks a un álbum

| # | Prueba |
|---|---|
| 1 | `initial state is Idle` |
| 2 | `addTrack with valid name and MM_SS duration transitions to Success` |
| 3 | `addTrack with valid HH_MM_SS duration transitions to Success` |
| 4 | `addTrack with empty name results in Error on name field` |
| 5 | `addTrack with blank name results in Error on name field` |
| 6 | `addTrack with empty duration results in Error on duration field` |
| 7 | `addTrack with alphabetic duration results in Error on duration field` |
| 8 | `addTrack with dash-separated duration results in Error on duration field` |
| 9 | `addTrack with missing seconds part results in Error on duration field` |
| 10 | `addTrack API error transitions to Error state without field` |
| 11 | `resetState transitions back to Idle` |

---

## HU11 — AddCollectorAlbumViewModelTest: Agregar álbum a coleccionista

| # | Prueba |
|---|---|
| 1 | `initial state is LoadingCollectors` |
| 2 | `after collectors load state transitions to Ready with the collector list` |
| 3 | `load collectors error transitions to Error state` |
| 4 | `addAlbumToCollector with valid data transitions to Success` |
| 5 | `addAlbumToCollector with decimal price is accepted` |
| 6 | `addAlbumToCollector with collectorId minus one results in Error on collector field` |
| 7 | `addAlbumToCollector with collectorId zero results in Error on collector field` |
| 8 | `addAlbumToCollector with empty price results in Error on price field` |
| 9 | `addAlbumToCollector with blank price results in Error on price field` |
| 10 | `addAlbumToCollector with alphabetic price results in Error on price field` |
| 11 | `addAlbumToCollector with empty status results in Error on status field` |
| 12 | `addAlbumToCollector with blank status results in Error on status field` |
| 13 | `addAlbumToCollector API error transitions to Error state without field` |
---
# Pruebas Exploratorias Automatizadas con Monkey

## Objetivo

Se realizaron pruebas exploratorias automatizadas utilizando la herramienta Monkey de Android con el objetivo de evaluar la estabilidad, robustez y tolerancia a fallos de la aplicación móvil `Vinilos` frente a eventos aleatorios generados automáticamente.

---

# Configuración de la prueba

## Herramienta utilizada

- Android Debug Bridge (ADB)
- Monkey Tool
- Visual Studio Code
- Dispositivo Android físico/emulador

---

# Comando ejecutado

```powershell
adb shell monkey -p com.uniandes.appmoviles.vinilos `
--throttle 250 `
--pct-touch 40 `
--pct-motion 25 `
--pct-nav 15 `
--pct-appswitch 10 `
--pct-anyevent 10 `
--ignore-crashes `
--ignore-timeouts `
--ignore-security-exceptions `
-v -v 3000 > monkey_test_results.txt
```

---

# Justificación de configuración

| Parámetro | Descripción |
|---|---|
| `--throttle 250` | Introduce una pausa de 250 ms entre eventos para simular interacciones más realistas |
| `--pct-touch 40` | Prioriza eventos táctiles similares al uso cotidiano |
| `--pct-motion 25` | Simula desplazamientos y gestos |
| `--pct-nav 15` | Evalúa navegación entre pantallas |
| `--pct-appswitch 10` | Simula cambios entre aplicaciones |
| `--pct-anyevent 10` | Genera eventos impredecibles para pruebas de estrés |
| `3000 eventos` | Permite una cobertura amplia de comportamiento |
| `--ignore-crashes` | Continúa la prueba incluso si ocurren errores |

---

# Resultados obtenidos

| Métrica | Resultado |
|---|---|
| Eventos configurados | 3000 |
| Tipo de prueba | Exploratoria aleatoria |
| Aplicación evaluada | Vinilos |
| Crashes detectados | No evidenciados en el log analizado |
| ANR detectados | No evidenciados |
| Cierre inesperado | No observado |
| Navegación | Estable |
| Cambios de contexto | Correctamente manejados |

---

# Análisis de resultados

Durante la ejecución de la prueba Monkey se observó que la aplicación respondió adecuadamente a múltiples tipos de eventos aleatorios, incluyendo navegación, interacciones táctiles, cambios de contexto y eventos del sistema.

El log generado muestra la ejecución continua de eventos sin evidencia de excepciones críticas, cierres inesperados ni errores de tipo ANR (*Application Not Responding*). Esto evidencia que la aplicación posee un comportamiento estable frente a escenarios de uso impredecibles.

Adicionalmente, se verificó que la aplicación fue capaz de recuperar correctamente el foco después de cambios de contexto y reinicios de actividad provocados por eventos aleatorios del sistema.

---

# Evidencias relevantes

## Inicio correcto de la prueba

```text
Monkey: seed=1779451619071 count=3000
AllowPackage: com.uniandes.appmoviles.vinilos
```

## Ejecución de eventos

```text
// Sending event #100
// Sending event #500
// Sending event #1000
```

## Reinicio controlado de actividades

```text
Allowing start of Intent
cmp=com.uniandes.appmoviles.vinilos/.MainActivity
```

---

# Observaciones adicionales

Durante la prueba se detectaron intentos de interacción con aplicaciones externas del sistema, como Chrome y Gmail. Sin embargo, estos eventos fueron correctamente rechazados por Android debido a la restricción aplicada mediante el parámetro `-p`, el cual limita la ejecución únicamente al paquete de la aplicación evaluada.

Este comportamiento es esperado y no representa un fallo de la aplicación.

---

# Conclusión

Las pruebas exploratorias realizadas mediante Monkey permitieron validar la estabilidad general de la aplicación frente a interacciones aleatorias y eventos no controlados.

Los resultados obtenidos indican que la aplicación mantiene un comportamiento estable y tolerante ante distintos escenarios de uso, sin presentar fallos críticos durante la ejecución de la prueba automatizada.

Estas pruebas contribuyen a aumentar la confiabilidad del sistema y permiten identificar tempranamente posibles vulnerabilidades relacionadas con navegación, manejo de estados y control de excepciones.

---

# Anexos

- Archivo completo de resultados: 
[monkey_test_results.txt](https://github.com/user-attachments/files/28088326/monkey_test_results.txt)


# Análisis de resultados – Firebase Test Lab (Pixel 5 API 30)

# Resultados generales de ejecución
<img width="1463" height="658" alt="image" src="https://github.com/user-attachments/assets/7d5c107c-e2ae-421c-9847-5b4a48ebec09" />

## Dispositivo evaluado

| Característica | Valor |
|---|---|
| Dispositivo | Google Pixel 5 |
| API Android | 30 |
| Versión Android | Android 11 |
| Orientación | Portrait |
| Región | en_US |
| Tipo de prueba | Robo Test |

---

# Análisis de exploración Robo

La prueba Robo ejecutada sobre el dispositivo Google Pixel 5 permitió realizar una exploración automática extensa de la aplicación `Vinilos`, recorriendo múltiples actividades, pantallas y componentes internos de la aplicación.

El grafo de navegación generado por Firebase evidencia una cobertura amplia de funcionalidades, incluyendo:

- navegación entre artistas,
- exploración de álbumes,
- interacción con formularios,
- selección de fechas,
- navegación entre fragmentos,
- visualización de detalles,
- exploración de listas y componentes dinámicos.

La herramienta logró recorrer correctamente distintos flujos funcionales sin presentar bloqueos críticos ni interrupciones de ejecución.

<img width="363" height="1600" alt="image" src="https://github.com/user-attachments/assets/3ed431c8-0f7a-4871-9ae1-a2ecbb233fff" />

---

# Cobertura funcional observada

## Funcionalidades exploradas automáticamente

| Funcionalidad | Resultado |
|---|---|
| Navegación entre pantallas | Correcta |
| Exploración de artistas | Correcta |
| Exploración de álbumes | Correcta |
| Formularios | Correctos |
| Interacción con calendarios | Correcta |
| Carga de vistas dinámicas | Correcta |
| Navegación entre fragmentos | Estable |
| Renderizado visual | Correcto |

---

# Análisis de rendimiento

## Tiempo de inicio

<img width="840" height="823" alt="image" src="https://github.com/user-attachments/assets/39a88f5c-978e-426a-af1a-6c0596a30861" />

| Métrica | Resultado |
|---|---|
| Tiempo de visualización inicial | 695 ms |

El tiempo de inicio observado indica un arranque rápido y adecuado de la aplicación dentro del dispositivo evaluado.

---

# Uso de CPU

Durante la ejecución de la prueba se observaron variaciones normales en el uso de CPU derivadas de:

- navegación automática,
- renderizado de vistas,
- carga de componentes,
- transición entre actividades.

No se identificaron picos excesivos ni patrones que sugieran bloqueos o sobrecarga crítica del sistema.

---

# Uso de memoria

El consumo de memoria presentó un crecimiento progresivo controlado durante la exploración automática, asociado al cargue dinámico de vistas y actividades.

No se evidenciaron:

- fugas de memoria visibles,
- cierres inesperados,
- degradación severa del rendimiento,
- ni reinicios de la aplicación.

Esto indica un manejo adecuado de recursos durante la ejecución.

---

# Uso de red

La actividad de red observada fue mínima y estable durante la prueba, sin generar impactos negativos sobre el rendimiento general de la aplicación.

---

# Línea de tiempo de eventos

Firebase registró automáticamente distintas acciones realizadas durante la prueba Robo, incluyendo:

| Tiempo | Acción detectada |
|---|---|
| 0:14 | Inicio de actividad principal |
| 0:16 | Interacción con botón FAB |
| 0:20 | Interacción con artistsFragment |
| 0:23 | Interacción con albumsFragment |
| 0:25 | Selección de “Sello discográfico” |
| 0:27 | Selección de “Discos Fuentes” |

Esto demuestra que la herramienta logró recorrer exitosamente componentes funcionales importantes de la aplicación.

---

# Análisis de accesibilidad

<img width="832" height="192" alt="image" src="https://github.com/user-attachments/assets/c3508281-0a7c-49b4-8f6f-862225ddf395" />

Firebase Test Lab identificó un total de 27 observaciones relacionadas con accesibilidad y usabilidad.

## Estrategia

El análisis de accesibilidad se abordó en dos etapas complementarias: una verificación estática mediante Android Lint y una evaluación dinámica en tiempo de ejecución mediante la App de Prueba de Accesibilidad de Google. Esta combinación permite cubrir tanto los problemas detectables antes de ejecutar la app como aquellos que solo se manifiestan al renderizar la interfaz sobre un dispositivo real.

---

## 1. Verificación estática — Android Lint

Android Lint analiza el código fuente y los archivos de layout sin necesidad de ejecutar la aplicación. En materia de accesibilidad, detecta problemas como ausencia de `contentDescription` en imágenes, campos de texto sin etiquetas asociadas, elementos interactivos sin descripción para lectores de pantalla, y uso de tamaños de texto fijos que impidan el escalado según las preferencias del usuario.

Se ejecutó la inspección completa del proyecto desde Android Studio.

<img width="934" height="710" alt="lint" src="https://github.com/user-attachments/assets/b18359be-e455-4504-a433-07f6619f7d4b" />

*El panel muestra 809 ítems distribuidos entre categorías como Android Lint: Correctness, Internationalization, Performance, Kotlin y XML, entre otras. La categoría Android Lint: Accessibility no aparece en los resultados.*

**Resultado:** no se encontraron advertencias de accesibilidad. Esto indica que los layouts del proyecto cumplen con las verificaciones estáticas básicas que ofrece la herramienta.

---

## 2. Evaluación dinámica — App de Prueba de Accesibilidad de Google

La App de Prueba de Accesibilidad de Google (Accessibility Scanner) evalúa la interfaz en tiempo de ejecución sobre un dispositivo físico Android. A diferencia de Lint, esta herramienta puede medir relaciones de contraste reales entre componentes renderizados, detectar áreas táctiles insuficientes y verificar que los elementos sean correctamente anunciados por TalkBack. Los elementos con problemas se resaltan en pantalla con un recuadro naranja.

Se analizaron dos pantallas: la lista de artistas y el formulario de creación de álbum.

### Pantalla: Lista de Artistas

<img width="1080" height="2400" alt="screen2" src="https://github.com/user-attachments/assets/73f20d8e-ccf4-4479-bee8-d29e9b1317de" />

*El scanner resalta el encabezado "VINILOS" (ícono vinyl + texto) y un elemento de la barra de navegación inferior. Los recuadros naranjas indican componentes con ratio de contraste por debajo del mínimo establecido por WCAG.*

El análisis reveló que el encabezado principal de la pantalla no superaba los umbrales de contraste requeridos: el ícono vinyl obtuvo un ratio de 2.66 (mínimo 3.0 para elementos gráficos) y el texto "VINILOS" también de 2.66 (mínimo 4.5 para texto). Ambos usaban el color primario `#6750A4` sobre el fondo oscuro `#1C1B1F` de la app.

El scanner también marcó un elemento de la barra de navegación inferior con un ratio de 1.01. Sin embargo, los colores detectados no corresponden a los definidos en el código: `bottom_nav_colors.xml` establece un ratio de aproximadamente 5.8:1 para el estado inactivo, que supera WCAG AA. El valor detectado es un artefacto del overlay de elevación de superficie de Material3 en dark mode, fuera del control de la aplicación. El propio scanner indicó revisión manual para este caso.

### Pantalla: Crear Álbum

<img width="1080" height="2400" alt="screen1" src="https://github.com/user-attachments/assets/4921c54d-84c4-41a5-8509-3c521a9d0eea" />

*El scanner resalta múltiples campos del formulario: los campos de texto "Nombre del álbum" y "URL de portada", y los íconos de los dropdowns "Género" y "Sello discográfico". Todos presentaban ratio de contraste insuficiente en hints e íconos de expansión.*

Esta pantalla concentró la mayor cantidad de observaciones. Los hints inline de los seis campos de texto y los íconos de flecha de ambos dropdowns presentaban un ratio de contraste de 1.19, muy por debajo de los mínimos requeridos (4.5 para texto, 3.0 para elementos gráficos). Adicionalmente, los dos dropdowns generaban descripciones idénticas para TalkBack ("Mostrar menú desplegable"), impidiendo que usuarios de lectores de pantalla los distinguieran entre sí. Por último, la Toolbar tenía una altura fija de 56dp que no se adaptaba a tamaños de fuente grandes configurados desde las opciones de accesibilidad del sistema.

---

## Distribución de hallazgos

| Tipo | Cantidad |
|---|---|
| Advertencias | 1 |
| Problemas menores | 15 |
| Sugerencias | 11 |

---

# Problemas identificados

## 1. Tamaño de objetivos táctiles

Se detectó una advertencia relacionada con el tamaño de algunos elementos táctiles.

<img width="460" height="596" alt="image" src="https://github.com/user-attachments/assets/9b905a0a-60b5-44f8-b14e-d31ef5691f65" />

### Interpretación

Algunos botones o componentes interactivos podrían presentar dimensiones reducidas, dificultando su interacción para ciertos usuarios.

### Recomendación

Incrementar el área táctil mínima de botones e íconos según las recomendaciones de accesibilidad de Android.

---

## 2. Contraste visual

Se identificaron 13 problemas menores asociados al contraste visual.

<img width="466" height="754" alt="image" src="https://github.com/user-attachments/assets/73749249-c45f-477b-8c77-8516f2506ddb" />

### Interpretación

Algunos elementos de texto o componentes podrían presentar diferencias de contraste insuficientes respecto al fondo.

### Recomendación

Mejorar la relación de contraste entre colores para facilitar la lectura y accesibilidad visual.

---

## 3. Etiquetas de contenido

Se identificaron componentes con etiquetas de contenido incompletas o ausentes.

<img width="442" height="579" alt="image" src="https://github.com/user-attachments/assets/abd66267-8a45-42b6-ba4d-23435a3d47f2" />


### Interpretación

Esto puede afectar el uso de lectores de pantalla y herramientas de accesibilidad.

### Recomendación

Agregar atributos `contentDescription` a elementos interactivos relevantes.

---

## 4. Implementación

Firebase reportó observaciones menores relacionadas con implementación de accesibilidad.

<img width="445" height="581" alt="image" src="https://github.com/user-attachments/assets/e0f05a80-a97e-4452-a5f5-ed476189ad05" />

### Interpretación

Corresponden principalmente a oportunidades de mejora y no afectan críticamente el funcionamiento general de la aplicación.

---

# Estabilidad general

Durante la ejecución de la prueba Robo en el dispositivo Pixel 5:

- No se detectaron crashes.
- No se detectaron errores ANR.
- No se evidenciaron cierres inesperados.
- La navegación permaneció estable.
- La aplicación mantuvo respuesta adecuada durante toda la exploración automática.

---

# Conclusión

La prueba Robo ejecutada mediante Firebase Test Lab sobre el dispositivo Google Pixel 5 API 30 permitió validar exitosamente la estabilidad, navegación y comportamiento general de la aplicación `Vinilos`.

Los resultados evidencian un comportamiento funcional adecuado bajo exploración automatizada, así como un rendimiento estable en términos de CPU, memoria y tiempos de respuesta.

Adicionalmente, Firebase permitió identificar oportunidades de mejora relacionadas principalmente con accesibilidad visual y tamaño de elementos táctiles, contribuyendo al fortalecimiento de la calidad general de la aplicación.

