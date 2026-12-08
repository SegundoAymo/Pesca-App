# Bitácora

Qué hizo cada agente, una entrada por sesión o por pull request, **la más nueva arriba**. Se agrega, nunca se borra lo del otro.

Formato de cada entrada:

```
## AAAA-MM-DD — Agente (Claude / ChatGPT) — título corto
- Rama y pull request:
- Qué se hizo:
- Pruebas: `node --test` (resultado)
- Qué quedó pendiente o a medias:
- Para el próximo (lo que conviene saber antes de seguir):
```

---

## 2026-12-08 — Claude — Salidas: lugar y revisión del recorrido
- Rama y pull request: `ccr-b05cd55e-26yu7u` (ver PR a `main`).
- Qué se hizo: pedido del usuario: lugar de la salida (también sin pesca) y capturas que lo usan por defecto con opción de otro punto. Revisión del recorrido: corregido que las capturas de una salida pasada quedaban sueltas; vuelta a la salida después de guardar; "Editar salida" (fecha, horas, lugar, borrar mediciones de agua); "Terminar salida" y "Agregar otra captura" en el detalle; "Ver la salida" desde la captura. Versión v17.
- Pruebas: `node --test` (62 pasan) y recorrido en el navegador con ubicación simulada (7 pasos, sin errores).
- Qué quedó pendiente o a medias: un mapa con todas las salidas y capturas marcadas (no pedido).

## 2026-11-19 — Claude — Cantidades de peces en una anotación
- Rama y pull request: `ccr-b05cd55e-26yu7u` (ver PR a `main`).
- Qué se hizo: pedido del usuario: cargar varios peces chicos sin foto ni datos de cada uno. Campo `count` en la captura, contador − / + en el formulario, botones "+1" por especie en la salida en curso (`addOne`), "Ver lo anotado". Totales en peces en Inicio, lista, por especie, salida y Tus mejores días (`qty`, `fishCount` en `js/logic/outings.js`; `summarize` pondera por cantidad). Versión v16.
- Pruebas: `node --test` (61 pasan) y recorrido en el navegador (5 dientudos con el contador, +1 dos veces, totales 8 peces en 2 anotaciones).
- Qué quedó pendiente o a medias: nada de esto.

## 2026-11-19 — Claude — Salidas sin pesca y agua medida
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: salidas en curso o pasadas (con o sin pesca), captura rápida durante una salida, agua medida en la superficie, comparación por condición en "Tus mejores días", aviso en el Inicio. Nuevo `js/logic/outings.js`; datos `outings` v1 en el teléfono.
- Pruebas: `node --test` pasa (60). Recorrido con Playwright: empezar, agua, captura rápida, Inicio, terminar, salida pasada sin pesca, resumen.
- Para el próximo: las capturas sin salida (anteriores) cuentan como una salida con pesca por día en la comparación.

## 2026-11-19 — Claude — Condiciones de cada captura y "Tus mejores días"
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: en Mis capturas, "Cuándo" con Ahora / Otro día / Sin fecha; se guardan las condiciones de ese momento (luna, agua, temporada, momento del día, puntaje, y del pronóstico si lo hay: temperatura, viento, lluvia, presión); nueva pantalla "Tus mejores días" con barras por condición. Nuevos `js/logic/sun.js` y `js/logic/conditions.js`.
- Pruebas: `node --test` pasa (59). Recorrido con Playwright (tres capturas y el resumen).
- Pendiente: con muchas capturas, quizá comparar contra los días de salida sin pesca (hoy no se registran).
- Para el próximo: las capturas viejas guardaban `wind` como texto; la vista lo respeta.

## 2026-11-18 — Claude — Montajes para tararira, anzuelos, reportar, capturas con galería y mapa
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: rana antienganche, spinnerbait y goma en cabeza jig (boceto aprobado), con grupos "Recomendados para tararira" / "Otros"; anzuelos con su forma (`js/drawings/hook.js`) en todos los dibujos de montajes y armados, con detalle ampliado; botón de reportar (issue de GitHub o copiar); Mis capturas con galería y ubicación actual o marcada en un mapa (OpenStreetMap, sin librerías); marcas de agarre en el dibujo del tope corredizo.
- Pruebas: `node --test` pasa (58). Recorrido con Playwright: mapa (arrastrar y elegir punto) y pantalla de reportar.
- Pendiente: tope corredizo rehecho en 3D con la imagen n6. El reporte por GitHub necesita que el usuario esté con su cuenta de GitHub.
- Para el próximo: `APP_VERSION` (`js/version.js`) va siempre igual a `VERSION` de `sw.js` (hay prueba).

## 2026-11-16 — Claude — Tope corredizo: cómo agarrarlo
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: pedido del usuario (se le desenrollaban las vueltas). Textos del tope corredizo reescritos según su imagen n6 y guías de "bobber stop knot", con el agarre en cada paso y la nota (dos topes con trenzado, no apretar de más). `js/data/knots.js` tocado solo en el tope.
- Pruebas: `node --test` pasa.
- Pendiente: rehacer el dibujo del tope (imagen n6, mostrando la pinza de los dedos) con el proceso de la spec; prueba en la mano del usuario. Sigue pendiente la aprobación del boceto de los 3 armados para tararira.

## 2026-11-16 — Claude — Montajes de señuelo de goma (Texas, Free rig, Drop shot, Wacky, Damiki)
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: investigación de los 5 montajes del video del usuario; boceto aprobado por el usuario; nueva situación "Señuelos de goma: montajes" en Nudos con 6 montajes (más Carolina), dibujos propios de cada uno y de sus variantes (`js/drawings/lure-rigs.js`), pasos, medidas, variantes, cuándo no conviene, peces y acero para tararira. Enlazados desde las fichas.
- Pruebas: `node --test` pasa (57).
- Pendiente: las fuentes solo se pudieron leer por resúmenes de búsqueda (los sitios están bloqueados en el entorno); verificarlas si se habilitan. No hay fuente de estos montajes con tararira.
- Para el próximo: plan en `docs/plan-montajes-goma.md`. `js/data/knots.js` se tocó para sumar la situación `gomas`.

## 2026-11-14 — Claude — Señuelo de goma al fondo (Texas y Carolina) y definiciones pendientes
- Rama y pull request: `ccr-b05cd55e-26yu7u`, pull request a `main`.
- Qué se hizo: el usuario preguntó si la app tenía cómo poner una plomada corrediza a un señuelo para que vaya al fondo: no estaba. Se agregaron los montajes Texas y Carolina copiados de Wilson p. 79 del PDF (sin inventar pesos ni largos), con dibujo propio (plomo bala y goma en anzuelo offset), en Nudos → Plomada, en la tararira y enlazados desde los señuelos. Además, por pedido del usuario, se definió lo pendiente: carnada principal del bagre (lombriz), medidas de la boya de tararira (sin la contradicción) y flecha del viento. Correcciones del revisor al render tubo (brillo continuo, parte de atrás clara) ya estaban en el PR #23.
- Pruebas: `node --test` pasa (56).
- Pendiente: validar las ilustraciones de peces y probar en el teléfono.
- Para el próximo: `js/data/knots.js` se tocó solo para sumar los dos armados a la situación Plomada.

## 2026-11-13 — Claude — Rediseño completo de la app (plan, debate e implementación)
- Rama y pull request: `ccr-b05cd55e-26yu7u` (la rama que asigna el entorno de esta sesión, en vez de `claude/…`), [PR #23](https://github.com/SegundoAymo/Pesca-App/pull/23).
- Qué se hizo: pedido del usuario de una app práctica, visual y fácil de navegar. Diagnóstico con capturas de todas las pantallas; debate con cuatro miradas independientes (pescador de Navarro, investigación de otras apps, navegación/UX, dirección de arte) y dos críticas del plan (abogado del diablo y revisión técnica). Todo quedó en `docs/plan-rediseno-2026-11.md` y en la spec ("Rediseño de noviembre 2026"). Programado: botón Inicio y enlaces entre secciones con historial propio (Volver vuelve a donde estabas); Inicio con una línea viva por botón; catálogo tipo Pokédex con 11 ilustraciones nuevas (`js/drawings/fish.js`); ficha única por especie con datos visuales (`facts` en `species.js`: meses, momentos del día, carnadas, dónde, señuelos por zona); íconos de datos (`js/drawings/glyphs.js`); Calendario con panel del día pegado abajo, palabras y "¿Por qué?"; Clima desde "Ahora", con presión, viento en palabras y flecha hacia donde sopla; Nudos con cuatro etiquetas y pictogramas, miniaturas, preguntas que eligen el nudo y zoom de cada paso; render "tubo" de los nudos en 3D (contorno + brillo, sin tocar geometría); armados en pantalla propia, con agua en los de boya, nudos enlazados y "Sumar a la checklist"; checklist agrupada (dato v2 con migración); Mis capturas (todo opcional, fotos en IndexedDB, copia de seguridad).
- Pruebas: `node --test` pasa (56). Nuevas en `test/redesign.test.js`; `test/knots-drawing.test.js` acepta los colores de contorno derivados de la paleta (sin aflojar los controles de geometría). Recorrido funcional con Playwright (migración de la checklist, sumar desde un armado, zoom, Volver tras un ciclo, ruta vieja, guardar captura, Inicio). Revisión del render nuevo con `revisor-nudos` (6 nudos): mejor que el plano, sin problemas graves; se corrigieron los dos medios (brillo cortado en los cruces y parte de atrás de las vueltas oscura). Quedan leves: rombo de la punta sin contorno, leyenda plana.
- Qué quedó pendiente o a medias: que el usuario valide las ilustraciones de peces y pruebe la app en el teléfono (sol, GPS, capturas con foto, sin conexión). Dos contradicciones de datos para el usuario (carnada principal del bagre; "1,5 m entre tope y carnada" contra "emerillón 30–40 cm debajo del tope"). Pregunta abierta: flecha del viento.
- Para el próximo: los nudos que se rehagan salen solos con el render tubo (3D). Si se cambia una ficha de especie, actualizar también su `facts`. Las palabras del puntaje, de la presión y del viento viven en `js/logic/labels.js`. `VERSION` del Service Worker en `v9`.

## 2026-10-08 — ChatGPT — Ajustar muestras según feedback
- Rama y pull request: `chatgpt/ajustar-muestras-pesca`, [PR #20](https://github.com/SegundoAymo/Pesca-App/pull/20).
- Qué se hizo: se registraron primero las nuevas decisiones de diseño; se enlazaron Inicio, Calendario, Clima, tutorial y Checklist a vistas de la app actual; se simplificó el detalle de especie, se agruparon capturas por especie y se conservaron etiquetas breves para elegir nudos. La galería quedó en 12 pantallas y se actualizó README y aprendizajes.
- Pruebas: no ejecutadas localmente; cambios de diseño y documentación. El workflow publica con pruebas automáticas.
- Qué quedó pendiente o a medias: confirmar la galería tras el despliegue de Pages.
- Para el próximo: promedios no respaldados y máximos ausentes no se muestran; los detalles de fuentes quedan en la documentación, no en la interfaz.

## 2026-10-08 — ChatGPT — Publicar prototipo visual sin reemplazar la app
- Rama y pull request: `chatgpt/publicar-muestra-pantallas`, [PR #19](https://github.com/SegundoAymo/Pesca-App/pull/19).
- Qué se hizo: se configuró GitHub Pages para copiar el prototipo a `/muestras/`, conservando la app y su entrada en la raíz.
- Pruebas: no ejecutadas localmente; el workflow de publicación ya ejecuta `node --test` antes del despliegue.
- Qué quedó pendiente o a medias: confirmar el despliegue de Pages tras integrar el PR.
- Para el próximo: usar la ruta `/muestras/` para abrir el prototipo; la app sigue en la raíz.

## 2026-10-08 — ChatGPT — Muestras navegables de pantallas
- Rama y pull request: `chatgpt/muestras-pantallas-pesca`, PR #18.
- Qué se hizo: prototipo HTML navegable con 14 pantallas/estados, navegación principal, catálogo de cuatro especies prioritarias, registro opcional de capturas, estados vacíos, clima de demostración y créditos de imágenes. Incluye datos con alcance explícito y ejemplos ficticios marcados.
- Pruebas: no ejecutadas; artefacto de diseño sin cambios de código de la app.
- Qué quedó pendiente o a medias: validar el recorrido y la comprensión con pescadores; el prototipo es una referencia, no una implementación.
- Para el próximo: usar junto con `docs/plan-diseno-pantallas.md`; reemplazar los datos de demostración solo con fuentes y alcance corroborados.

## 2026-10-08 — ChatGPT — Planificar pantallas y navegación
- Rama y pull request: `chatgpt/plan-muestras-pantallas`, [PR #17](https://github.com/SegundoAymo/Pesca-App/pull/17).
- Qué se hizo: antes de dibujar se definieron propósito, cuatro destinos principales, recorrido, 14 pantallas/estados, uso separado de datos reales y ficticios, créditos de imágenes, privacidad y criterios de revisión. El plan quedó escrito en `docs/plan-diseno-pantallas.md`.
- Pruebas: no ejecutadas; cambio documental, sin cambios de código.
- Qué quedó pendiente o a medias: producir muestras navegables basadas en este plan.
- Para el próximo: consultar el plan publicado antes de hacer la primera muestra; no mostrar las cifras generales como medidas de Navarro.

## 2026-10-08 — ChatGPT — Relevamiento de especies prioritarias
- Rama y pull request: `chatgpt/relevamiento-especies-prioritarias`, [PR #16](https://github.com/SegundoAymo/Pesca-App/pull/16).
- Qué se hizo: se documentó la evidencia de presencia local/regional, taxonomía, tamaños disponibles y límites de los datos para tararira, carpa, bagre sapo y pejerrey. Se propuso cómo presentar medias y máximos sin atribuir cifras de cuenca u otras lagunas a Navarro; se indexó el informe y sus fuentes.
- Pruebas: no ejecutadas; cambio documental, sin cambios de código.
- Qué quedó pendiente o a medias: no hay medias locales confiables; falta una nueva etapa sobre carnadas/técnicas, normativa vigente y prueba visual con pescadores.
- Para el próximo: mantener “bagre” separado de “bagre amarillo”; revisar los nombres científicos (*Hoplias argentinensis* / *H. malabaricus*, *Rhamdia quelen* / *R. sapo*) y rotular con claridad los datos regionales.

## 2026-10-08 — ChatGPT — Registro de Pesca Argentina como fuente
- Rama y pull request: `chatgpt/indice-pesca-argentina`, [PR #15](https://github.com/SegundoAymo/Pesca-App/pull/15).
- Qué se hizo: se comprobó acceso al índice general y a fichas de Pejerrey, Carpa y Tararira; se añadió el portal al índice de fuentes con su alcance y límites. Contiene fichas enlazadas para más de 40 especies con información descriptiva, distribución/localidades, medidas, modalidades, carnadas y temporadas.
- Pruebas: no ejecutadas; cambio documental, sin cambios de código.
- Qué quedó pendiente o a medias: verificar cada dato que se use con fuentes científicas u oficiales y fuentes pertinentes a Navarro.
- Para el próximo: tratar el sitio como referencia exploratoria/editorial; en especial, no usar sus datos generales como cifras locales ni como normativa vigente sin corroboración.



## 2026-10-08 — ChatGPT — Pokédex y registro opcional de capturas
- Rama y pull request: `chatgpt/pokedex-registro-capturas`, [PR #14](https://github.com/SegundoAymo/Pesca-App/pull/14).
- Qué se hizo: se anotó en la spec el catálogo de peces visual y lúdico tipo Pokédex, la preferencia por largo/peso medios y máximos con fuente y alcance, y el registro personal con foto, ubicación, especie, largo y peso opcionales. El plan quedó dividido en tareas de investigación, privacidad y prueba de uso.
- Pruebas: no ejecutadas; cambio solo documental, sin cambios de código.
- Qué quedó pendiente o a medias: investigar medidas confiables por especie y preparar bocetos para validar antes de programar.
- Para el próximo: diferenciar máximo científico, récord y máximo observado; no mezclar registros personales con estadísticas de especie; todos los campos de captura deben seguir siendo opcionales.

## 2026-10-07 — ChatGPT — Replanteo de la investigación desde el uso y lo visual
- Rama y pull request: `chatgpt/reencuadrar-contenido-pesca`, [PR #13](https://github.com/SegundoAymo/Pesca-App/pull/13).
- Qué se hizo: se reemplazó el plan extenso de especies y señuelos por pasos pequeños orientados a decisiones del pescador: qué especie intentar, qué elegir del kit, cómo armarlo y qué condición mirar. Se definieron prioridades locales, vista rápida de hasta 35 palabras, detalle ampliado, iconos rotulados, diagramas, permisos de imagen y prueba exploratoria de comprensión. Sin cambios de código ni nuevas recomendaciones.
- Pruebas: `node --test` pendiente de GitHub Actions.
- Qué quedó pendiente o a medias: realizar la investigación y validar la muestra visual con pescadores locales.
- Para el próximo: comenzar por la pantalla y decisiones actuales; no implementar contenido nuevo hasta una decisión posterior del usuario. El límite de 35 palabras es una hipótesis de diseño que debe validarse.

## 2026-10-07 — ChatGPT — Plan de investigación y verificación de contenidos
- Rama y pull request: `chatgpt/plan-investigacion-pesca`, [PR #12](https://github.com/SegundoAymo/Pesca-App/pull/12).
- Qué se hizo: se agregó `docs/plan-investigacion-pesca.md` con alcance, tareas pequeñas, criterios de cierre y controles de fuentes para especies, señuelos, condiciones y futura referencia de diseño. Se enlazó desde `README.md`. No se modificó código ni contenido de la app.
- Pruebas: `node --test` pasa en GitHub Actions (run 26).
- Qué quedó pendiente o a medias: ejecutar la investigación siguiendo las tareas del plan; el plan no agrega información nueva a la app.
- Para el próximo: antes de empezar, leer `AGENTS.md`, el tablero y este plan. Mantener el alcance local y dejar las tareas abiertas hasta cumplir sus criterios.

## 2026-10-07 — Claude — Coordinación con ChatGPT
- Rama y pull request: `claude/tender-carson-p5xf7z`.
- Qué se hizo: `AGENTS.md` con las reglas comunes (Claude lo lee desde `CLAUDE.md`); carpeta `docs/equipo/` con tablero, bitácora, aprendizajes y herramientas; índice de fuentes `docs/fuentes/README.md` con carpetas `entrada/` e `imagenes/`; plantilla de pull request. El repo pasa a ser la fuente de verdad (ChatGPT no puede abrir los artifacts de claude.ai).
- Pruebas: `node --test` pasa.
- Pendiente: nada de esta tarea. Los nudos siguen en el orden del tablero.
- Para el próximo: leer `AGENTS.md` primero.

## 2026-10-04 a 2026-10-07 — Claude — Historia anterior (resumen)
- Pull requests 1 a 10, unidos a `main`.
- App programada con las 6 pantallas, puntaje con pruebas y publicación en GitHub Pages.
- Nudos rehechos en 3D y revisados: Lazo perfecto, Carrete, Palomar, Clinch mejorado, Uni, Snell, Cirujano, Doble uni, Lazo de cirujano, Brazolada y Sangre. Lista `REDRAWN` y "Dibujo nuevo" en la app.
- Correcciones del usuario del 7/10 anotadas en `docs/plan-nudos.md`, sin tocar los dibujos.
- Detalle completo: `git log`.
