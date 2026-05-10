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

# -->  micro-optimizaciones realizadas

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
