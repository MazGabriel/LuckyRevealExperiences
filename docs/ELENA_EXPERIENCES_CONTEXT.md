# Elena — contexto de experiencias y handoff de implementación

> Documento compartido entre planificación de producto/contenido y desarrollo de LuckyReveal. Define el contenido y los requisitos funcionales/visuales de las experiencias; no prescribe la arquitectura de la app.

- Última actualización: 2026-12-22
- Experience ID de trabajo: `elena-preview`
- Estado: contenido provisional en preparación; no publicar como versión final todavía.
- Repositorio: `MazGabriel/LuckyRevealExperiences`

## 1. Separación de responsabilidades

### Producto y contenido
- Decide qué experiencias forman parte de la selección y qué significa cada una.
- Define qué se hace, qué incluye y qué promesas pueden comunicarse.
- Mantiene nombres, textos, mensajes personales y asignaciones de imágenes.
- Actualiza este documento y el JSON de preview cuando cambian las decisiones.

### Desarrollo visual
- Implementa layouts, componentes y comportamiento visual en `LuckyReveal`.
- Incorpora carga remota de imágenes en miniaturas y detalle/revelación.
- Resuelve carga, error y fallback; mantiene compatibilidad con plataformas y JSON anteriores.
- No inventa experiencias ni modifica su significado. Ante una duda de producto, consulta este documento.

Si hay contradicciones, prevalecen las decisiones explícitas más recientes del chat de producto y se actualizan este documento y el JSON.

## 2. Repositorios, assets y publicación

- `LuckyReveal` es la aplicación.
- `LuckyRevealExperiences` almacena el catálogo, los JSON de contenido y las imágenes.
- Los cinco assets WebP están actualmente presentes en `main`, dentro de `images/elena/`.
- La aplicación resuelve las rutas de imagen relativas sobre la rama publicada `main`.
- `elena-preview` es una experiencia independiente de trabajo/demostración.
- No modificar `elena-winter` para esta tarea.
- El contenido de `elena-preview` sigue siendo provisional y requiere revisión antes de tratarlo como versión final.

## 3. Selección actual de experiencias

La selección vigente tiene **seis experiencias**. Hotel sorpresa fue eliminado y ya no forma parte del producto. Hay dos propuestas distintas que no deben confundirse:

1. **Perfume personalizado** — experiencia de perfumería guiada para crear una fragancia propia. La intención es compartir la experiencia; falta confirmar si ambos crearán un perfume o si el regalo es para Elena. Sábado a coordinar. Frase: «Esto empieza a oler bien».
2. **Esquí en Sierra Nevada** — escapada de fin de semana para esquiar juntos. Alojamiento, transporte, forfait y equipo pendientes.
3. **Una noche bajo las estrellas (cabaña / Night Star)** — una noche en una cabaña en un entorno con poca contaminación lumínica, para disfrutar del cielo estrellado y, si el alojamiento lo permite, una fogata. Es una experiencia de alojamiento y contemplación nocturna; su imagen es `star_night.webp`.
4. **Vuelo en globo** — experiencia para dos, ubicación/proveedor/fecha pendientes y sujeta a meteorología.
5. **Desconexión total (bosque)** — una experiencia distinta de la cabaña: naturaleza y bosque, bajar el ritmo, respirar aire puro y desconectar sin agenda ni actividades obligatorias. Su imagen es `forest.webp`.
6. **Pintura y algo rico** — pintar nuestros propios cuadros mientras disfrutamos de algo rico. Formato, lugar y materiales por definir.

### Decisiones y descartes
- **Noche de hotel sorpresa: eliminada.** No debe aparecer en el JSON, catálogo, textos ni futuras implementaciones de esta selección. No necesita imagen.
- **Cabaña / Night Star** y **Desconexión total / bosque** son dos experiencias diferentes y ambas se mantienen.
- Taller de cerámica: descartado; pintura + algo rico fue la alternativa elegida.
- Joyería, cocina, sesión de fotos, conducción deportiva, baile y espectáculo: ideas comentadas pero no elegidas. No agregarlas al JSON sin decisión explícita.
- No convertir ideas en reservas o compras confirmadas si todavía no lo están.
- No fusionar la cabaña bajo las estrellas con la desconexión del bosque: tienen conceptos e imágenes diferentes.

## 4. Imágenes disponibles y asignación

Los archivos presentes en `main` son:

| Experiencia | Archivo | Uso |
|---|---|---|
| Perfume personalizado | `images/elena/perfume.webp` | Imagen de la experiencia de perfumería |
| Esquí en Sierra Nevada | `images/elena/ski.webp` | Imagen de esquí |
| Vuelo en globo | `images/elena/globe.webp` | Imagen de vuelo en globo |
| Cabaña / Night Star | `images/elena/star_night.webp` | Cabaña, fogata y cielo estrellado |
| Desconexión total / bosque | `images/elena/forest.webp` | Naturaleza y bosque |
| Pintura y algo rico | — | No hay imagen final elegida |

`images/elena/LEEME-imagenes.txt` conserva las notas de selección de assets.

### Criterio de uso
- Cada experiencia debe mostrar su propia imagen, tanto en miniatura como en detalle/revelación.
- Night Star siempre corresponde a la cabaña y el cielo estrellado (`star_night.webp`).
- Desconexión total siempre corresponde al bosque (`forest.webp`).
- No usar la imagen del bosque para Night Star ni viceversa.
- Pintura queda sin imagen hasta que exista una selección aprobada.
- No existe una experiencia de hotel en la selección actual y no hay que buscarle ni asignarle una imagen.

## 5. Requisitos técnicos de imágenes

El contrato de contenido admite un campo opcional `image` con una ruta relativa del repositorio, por ejemplo `images/elena/perfume.webp`.

La implementación en LuckyReveal debe:
1. Propagar el campo opcional desde JSON/DTO al modelo de dominio.
2. Resolver la ruta relativa sobre la rama publicada del repositorio de contenidos.
3. Mostrar la imagen en miniatura y en el detalle/revelación.
4. Mantener compatibilidad: JSON sin `image` debe seguir funcionando con fallback local.
5. Manejar carga, error y fallback sin bloquear la interacción.
6. Probar URL, CORS y renderizado real en Wasm/browser y Android.
7. Restringir rutas admitidas; no aceptar URLs arbitrarias ni traversal.
8. Evitar cargar imágenes innecesariamente grandes en las miniaturas.

La PR técnica de soporte debe actualizar la documentación de la app con el contrato final y validar builds/tests antes de integrarse.

## 6. Contrato de contenido

Cada tarjeta contiene:
- `id`: entero estable y único dentro de la experiencia.
- `type`: tipo admitido por la app (`perfume`, `travel`, `adventure`, `relax`, etc.).
- `title`, `subtitle`, `revealTitle`, `revealDescription`.
- `location`, `date`, `includes`, `personalMessage`.
- `image`: ruta relativa opcional a una imagen WebP del repositorio.

Los campos de detalle pueden indicar «por definir» o «a coordinar» si aún no hay confirmación. No prometer servicios que no estén confirmados.

## 7. Decisiones de producto pendientes

- Perfume: confirmar si la experiencia es para Elena o si ambos crearán uno.
- Cabaña / Night Star: elegir alojamiento y confirmar si ofrece fogata; no prometerla hasta saberlo.
- Desconexión total: definir alojamiento o formato concreto de la experiencia de bosque.
- Pintura: definir formato/lugar y seleccionar o subir una imagen representativa.
- Revisar qué incluye realmente cada experiencia antes de publicar como contenido final.

## 8. Handoff para desarrollo

1. Leer este documento y `experiences/elena-preview.json`.
2. Mantener las seis experiencias actuales y sus asignaciones de imágenes.
3. No reintroducir la noche de hotel.
4. Mantener Night Star (cabaña/estrellas) separada de Desconexión total (bosque).
5. Implementar soporte opcional de imagen en miniatura y detalle con fallback.
6. Ejecutar tests/builds y probar el renderizado real en navegador.
7. No mergear ni publicar contenido final sin aprobación del usuario.

## 9. Regla de coordinación

Desarrollo puede tomar decisiones técnicas razonables y avanzar sin pedir permiso por cada detalle de implementación. No debe añadir/eliminar experiencias, cambiar promesas o publicar/mergear ramas sin aprobación. Si falta una decisión de producto, dejarla pendiente y avanzar con lo que sí está definido.
