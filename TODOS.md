# TODOS

Pendientes del sitio MacroAr. Cualquier sesión (local, desde el celular o en la nube) arranca leyendo esto.
Última actualización: 2026-12-15.

## Diseño

### Fondo o contorno para las tarjetas de los gráficos (en pensamiento)

**What:** que el título y el gráfico de cada tarjeta no queden blanco sobre blanco.

**Why:** pedido de Mateo; hoy las tarjetas de `/datos` y de la home se ven planas.

**Context:** se probaron 12 opciones con capturas del sitio real: A fondo gris neutro, B fondo del color del indicador, C banda de color sólido en el título, D franja de color arriba, E tarjeta teñida con gráfico blanco, F contorno de color, G banda navy, H barra lateral de color, I título en pastilla + gráfico hundido, J degradé, K papel cuadriculado, L tarjeta oscura (necesita cambiar colores del gráfico en JS). La combinación H + I con panel gris se aplicó en local y se descartó el 2026-12-15: Mateo lo sigue pensando. Si se retoma: los estilos están en `style.css` (`.card`, `.card-header`, `.card-title`, `.card-meta`, `.chart-wrap`); en `/herramientas` el botón "CSV" va dentro del `<h2 class="card-title">` (`app.js`, `crearCard`) y la calculadora reusa `.chart-wrap`.

**Effort:** S
**Priority:** P3
**Depends on:** que Mateo elija un estilo

## Datos

### Base de datos macro compartida (va primero)

**What:** una base con las series más largas posibles, empalmando fuentes, sin sesgo y versionada, que sirva de respaldo de las series del sitio, de datos para el Agente MacroAr y de base para modelos de ML.

**Why:** hoy el sitio, el agente y los modelos bajan cada uno sus datos y se rompen por separado (inflación atrasada, PBI cortado, Merval borrado).

**Context:** el detalle está en el `TODOS.md` del repo del agente (privado). Medido el 2026-11-23: ~86.000 datos, ~2 MB en CSV. Primer paso: catálogo de fuentes por variable. Falta decidir dónde vive.

**Effort:** L
**Priority:** P1
**Depends on:** nada

### Revisar el empalme del Merval

**What:** el MSCI Merval (`data/msci-merval.json`) ya trae historia desde 2021-12-09 (1.204 datos al 2026-12-15): Yahoo volvió a dar el historial. `CLAUDE.md` todavía dice que "Yahoo solo da el último cierre" y que el MSCI y el S&P Merval no tienen "ningún día en común".

**Why:** ahora sí hay días en común (2021-12 a 2026-10), así que se puede evaluar si conviene empalmar o, al menos, corregir la nota.

**Context:** `data/merval.json` es el S&P Merval (congelado el 2026-10-16, `merval-historico`, discontinuado). Tienen escalas distintas: un empalme tendría que ser por variaciones.

**Effort:** S
**Priority:** P3
**Depends on:** nada

## Robots

### Confirmar el aviso de Telegram con una falla real

**What:** verificar que cuando un workflow falla llega el mensaje al bot.

**Why:** se configuró el 2026-11-18 (`.github/scripts/avisar-telegram.sh`), pero hasta ahora no hubo una falla para probarlo.

**Context:** si llega una falla y no aparece el mensaje, revisar los secrets `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID` del repo.

**Effort:** S
**Priority:** P3
**Depends on:** la primera falla real
