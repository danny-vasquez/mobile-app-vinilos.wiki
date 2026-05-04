# --> HUs a desarrollar

| ID   | Historia de Usuario                     |
|------|----------------------------------------|
| HU03 |  Consultar listado de artistas          |
| HU04 | Consultar información detallada de un artista |
| HU09 | Comentar un álbum |

# --> Diseño arquitectónico

**Diagrama de paquetes:**
<img width="1142" height="819" alt="image" src="https://github.com/user-attachments/assets/1532a2f7-0665-4d0b-8090-a8815d5ffed4" />


**Diagrama de componentes:**

<img width="1187" height="835" alt="Diagrama_de_componentes" src="https://github.com/user-attachments/assets/ca9fd86f-dda6-4c9f-a1f8-986132d97377" />



**Diagrama de clases:**

<img width="923" height="842" alt="Diagrama_de_clases" src="https://github.com/user-attachments/assets/1f013104-a66d-463d-9767-973dd10637bc" />

# --> reflexión de la estimación de la iteración 1

**gráfica de velocidad de la iteración 1**

# -->  micro-optimizaciones realizadas

# -->  reporte del perfilamiento de la app

# --> Estrategia de Pruebas

link documento estrategia de pruebas: [link-estrategia](https://uniandes-my.sharepoint.com/:w:/r/personal/al_ospinar1_uniandes_edu_co/Documents/MISO/segundo%20semestre/MISW4203-%20MOVILES/estrategia-pruebas%20SPRINT%202.docx?d=wea0adfd7b2204df4b7fb5db0082d259c&csf=1&web=1&e=fQ3DWs)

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

**NavigationE2ETest — Navegación**

| # | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | `albumListIsFirstScreen` | La lista de álbumes es la pantalla inicial |
| 2 | `navigateFromListToDetailAndBack` | Se puede navegar de la lista al detalle y regresar |
| 3 | `navigateToSecondAlbumDetail` | Se puede navegar al detalle del segundo álbum |
<img width="1233" height="418" alt="image" src="https://github.com/user-attachments/assets/452229d2-cb86-49b0-bd19-c8bc60e8efc3" />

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
