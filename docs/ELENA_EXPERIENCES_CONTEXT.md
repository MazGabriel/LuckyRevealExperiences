# Elena — contexto de experiencias y handoff de implementación

> Documento compartido entre los chats de planificación y desarrollo de LuckyReveal. Su objetivo es que el chat de desarrollo pueda implementar la experiencia sin tener que reconstruir las decisiones conversadas.  
> **Este documento define contenido y requisitos funcionales/visuales de las experiencias; no prescribe la arquitectura ni sustituye el código.**

- Última actualización: 2026-12-22
- Experience ID de trabajo: `elena-preview`
- Estado: contenido provisional en preparación; no publicar como versión final todavía.
- Repositorio: `MazGabriel/LuckyRevealExperiences`

## 1. Separación de responsabilidades entre chats

### Este chat: producto y contenido de las experiencias
Se ocupa de:
- Decidir qué experiencias/regalos forman parte de la selección.
- Definir qué significa cada experiencia, qué se hace y qué incluye.
- Resolver diferencias o redundancias entre propuestas.
- Preparar nombres, subtítulos, títulos de revelación, descripciones y mensajes personales.
- Definir qué imágenes representan realmente cada experiencia.
- Mantener actualizados este documento y el documento de planificación.

No debería encargarse de cambios generales de look & feel, componentes de Compose ni arquitectura de carga de imágenes, salvo que haga falta aclarar un requisito.

### Chat de desarrollo visual
Se ocupa de:
- Implementar el look & feel, componentes, layouts y comportamiento visual en `LuckyReveal`.
- Incorporar soporte técnico para imágenes por experiencia, tanto en tarjetas como en el detalle/revelación.
- Resolver carga remota, estados de carga/error y fallback.
- Mantener compatibilidad con el contrato JSON y las plataformas soportadas.
- Probar visualmente en móvil y escritorio y ejecutar los tests/builds.
- No inventar contenido ni cambiar el significado de una experiencia. Si una decisión de producto falta, debe consultar este documento o preguntar.

El chat de desarrollo debe leer este archivo y `docs/ELENA_EXPERIENCES.md` antes de implementar. Si hay contradicciones, prevalecen las decisiones explícitas más recientes del chat de producto; actualizar ambos documentos cuando se tome una decisión.

## 2. Estado real de los repositorios y publicación

- `LuckyReveal` es la aplicación; `LuckyRevealExperiences` almacena el catálogo y los JSON de contenido.
- La aplicación obtiene el catálogo y las experiencias desde el repositorio de contenido remoto.
- Las imágenes se están organizando en este repositorio bajo `images/elena/`.
- La rama de assets actual es `content/elena-experience-images`; contiene cinco imágenes WebP y un archivo de notas.
- PR de assets: https://github.com/MazGabriel/LuckyRevealExperiences/pull/1
- La rama `content/elena-preview` contiene una versión anterior del JSON y catálogo de preview. No asumir que esa rama incluye los nuevos assets ni que está integrada con la rama de assets.
- La rama `content/elena-experience-definitions` parte de la rama de assets y contiene las decisiones de contenido documentadas en este archivo.
- El PR de assets está abierto en draft. Los archivos todavía no están publicados en `main`; no construir URLs de producción asumiendo que ya son accesibles desde raw.githubusercontent.com/main.
- No modificar `elena-winter` por esta tarea. `elena-preview` es una experiencia de trabajo/demostración independiente.

## 3. Selección actual de experiencias

La lista es provisional y no implica que todos los regalos estén comprados o reservados.

1. **Crea tu propio perfume** — tarjeta definida. Elena realiza la experiencia; el usuario puede acompañarla si el proveedor lo permite. Lugar previsto: **SUMA** (pendiente de respuesta). Fecha: **a definir entre ambos**. Duración orientativa: **aproximadamente una hora**, pendiente de confirmar. Incluye: **taller guiado para crear tu propio perfume**. No añadir descripción independiente en la tarjeta. «Esto empieza a oler bien» queda como frase alternativa/conceptual. Pendiente operativo: respuesta de SUMA, precio, disponibilidad y confirmar acompañante.
2. **Fin de semana de esquí** — tarjeta definida. Fecha: **a definir entre nosotros** (probablemente febrero, sin fijar todavía). Destino: **Sierra Nevada, Granada**. Duración: **1 o 2 noches**, por decidir. Incluye: **escapada para esquiar y disfrutar de la nieve**. No añadir un campo de alojamiento a la tarjeta: no es un dato universal y se decidirá en la logística. Pendiente de organización: alojamiento (Granada o Sierra Nevada), transporte/subida, uno o dos días de esquí, forfait, equipo y presupuesto.
3. **Noche bajo las estrellas** — experiencia nocturna centrada en disfrutar del cielo estrellado. La imagen `star_night.webp` es candidata; falta definir formato, lugar, fecha y qué incluye. No asumir todavía que implica dormir al aire libre, en burbuja u otro alojamiento.
4. **Escapada al bosque / cabaña** — una noche de desconexión en la naturaleza, sin agenda ni actividades obligatorias. La imagen `forest.webp` es candidata; falta definir alojamiento, ubicación, fecha y qué incluye.
5. **Vuelo en globo** — experiencia para dos, ubicación/proveedor/fecha pendientes y sujeta a meteorología.
6. **Pintura y algo rico** — pintar nuestros propios cuadros mientras disfrutamos de algo rico. Formato, lugar y materiales por definir.

### Decisiones y descartes
- Taller de cerámica: descartado.
- Pintura + algo rico: alternativa elegida en lugar de cerámica.
- Joyería, cocina, sesión de fotos, conducción deportiva, baile y espectáculo: ideas comentadas pero no elegidas. No agregarlas al JSON como regalos sin decisión explícita.
- No convertir ideas en reservas o compras confirmadas si todavía no lo están.
- **Hotel sorpresa queda descartado/eliminado de la selección**; no volver a incorporarlo como experiencia independiente.
- Mantener diferenciadas la experiencia de noche bajo las estrellas (`star_night.webp`) y la escapada al bosque/cabaña (`forest.webp`): son dos propuestas distintas, todavía pendientes de concretar.

## 4. Imágenes disponibles

Archivos actualmente presentes en la rama `content/elena-experience-images`:

| Experiencia | Archivo | Estado |
|---|---|---|
| Perfume | `images/elena/perfume.webp` | Disponible |
| Esquí | `images/elena/ski.webp` | Disponible |
| Globo | `images/elena/globe.webp` | Disponible |
| Cabaña / naturaleza | `images/elena/forest.webp` | Disponible |
| Noche estrellada / alojamiento | `images/elena/star_night.webp` | Disponible |
| Pintura + algo rico | — | Falta decidir/subir imagen |

También existe `images/elena/LEEME-imagenes.txt` con notas sobre los recursos. Se puede conservar como documentación del repositorio.

### Criterio de uso
- La imagen de cada experiencia debe ser específica y reconocible; no usar un icono genérico si ya existe una imagen representativa.
- Reutilizar la misma imagen de una experiencia en los lugares donde se representa esa experiencia, manteniendo el tratamiento visual consistente.
- Se esperan al menos dos contextos de presentación: miniatura/representación en la tarjeta y visual principal al abrir/revelar la recompensa. El diseño exacto y los recortes los decide el chat de desarrollo.
- Las imágenes no deben confundirse con fondos decorativos globales ni con imágenes de otras experiencias.
- La imagen de pintura queda pendiente; no reutilizar otra imagen como si fuera de pintura.
- No hay todavía imágenes separadas para hotel sorpresa y glamping que se hayan aprobado de forma definitiva. Las imágenes `forest.webp` y `star_night.webp` son candidatas para naturaleza/cabaña, pero la asignación final debe respetar el concepto elegido.

## 5. Requisitos para el soporte técnico de imágenes

El JSON actual solo define campos de contenido como `id`, `type`, `title`, `subtitle`, `revealTitle`, `revealDescription`, `location`, `date`, `includes` y `personalMessage`. **No asumir que ya existe un campo `image` o `imageUrl`.**

El chat de desarrollo debe:
1. Inspeccionar el modelo, DTO, serialización, repositorio y loader de contenido antes de elegir el nombre/tipo del nuevo campo.
2. Proponer un contrato de imagen remoto estable y compatible con el catálogo/JSON. Preferir una ruta relativa del repositorio de contenido o una URL remota explícita; evitar duplicar URLs absolutas si la base puede resolverse centralmente.
3. Mantener compatibilidad hacia atrás: JSON antiguos sin imagen deben seguir cargando y mostrar un fallback apropiado.
4. Resolver las imágenes desde la rama publicada que consume la app. Durante desarrollo, usar una rama/preview accesible sin afirmar que el contenido ya está publicado.
5. Implementar estados de carga, error y fallback sin bloquear el uso de la tarjeta ni el detalle.
6. Probar URL, CORS y renderizado real en Wasm/browser; no dar por hecho que un recurso visible en GitHub se carga automáticamente en la app.
7. No añadir dependencias de imágenes sin revisar primero las existentes y las restricciones multiplataforma.
8. Evitar que las tarjetas pequeñas carguen imágenes enormes si el rendimiento lo requiere; puede haber variantes optimizadas en el futuro, pero no es requisito inventar ahora varios archivos.

La decisión del contrato técnico debe documentarse en el repositorio de la app y reflejarse aquí una vez implementada.

## 6. Contrato de contenido actual

El JSON de preview usa una lista de objetos con:
- `id`: entero estable y único dentro de la experiencia.
- `type`: tipo admitido por la app (actualmente se usan `perfume`, `travel`, `adventure`, `relax`).
- `title`: nombre corto de la tarjeta.
- `subtitle`: frase secundaria.
- `revealTitle`: título al descubrir.
- `revealDescription`: explicación de la experiencia.
- `location`, `date`, `includes`, `personalMessage`: campos de detalle; pueden indicar «por definir» o «a coordinar» si aún no hay confirmación.

No cambiar los nombres de campos ni los tipos existentes sin revisar el contrato de la app y sus tests. Si se agrega un campo opcional para imagen, mantener compatibilidad con experiencias antiguas.

## 7. Próximas decisiones de producto

Pendientes que debe resolver este chat antes de dar el contenido por final:
- Perfume: confirmar respuesta, precio y disponibilidad de SUMA; confirmar acompañante y duración exacta. La definición de contenido de la tarjeta está lista.
- Noche bajo las estrellas: definir formato, ubicación y qué incluye.
- Escapada al bosque/cabaña: definir alojamiento, ubicación y qué incluye.
- Pintura: definir formato y seleccionar/subir imagen representativa.
- Para cada experiencia: decidir si se mantiene, qué incluye realmente y qué detalles se pueden prometer.
- Revisar textos para que sean cálidos y personales sin prometer servicios no confirmados.

## 8. Qué hacer primero en el chat de desarrollo

1. Leer este documento y el JSON de `elena-preview`.
2. Revisar la implementación actual de `Surprise`, DTO, `SurpriseImage`, `SurpriseTile`, `SurpriseContent` y la carga remota.
3. Diseñar e implementar el soporte opcional de imagen por experiencia, con fallback para contenido existente.
4. Conectar las cinco imágenes disponibles a sus experiencias cuando el contrato esté listo; dejar pintura sin imagen hasta que se decida.
5. Mostrar las imágenes en tarjeta y detalle con jerarquía/crop apropiados.
6. Ejecutar build/tests y probar la app en navegador. No mergear ni publicar contenido hasta que el usuario lo apruebe.

## 9. Regla de coordinación

El chat de desarrollo puede tomar decisiones técnicas razonables y avanzar sin pedir permiso por cada detalle de implementación. No debe tomar decisiones sobre el contenido de los regalos, descartar/añadir experiencias, cambiar sus promesas ni publicar/mergear ramas sin la aprobación correspondiente. Si necesita una decisión de producto, dejarla como pendiente y seguir con lo que sí está definido.
