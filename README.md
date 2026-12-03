# NBA JAM Tracker

Base de datos automática de box scores NBA + web app para proyectar totales por partido (asistencias, puntos, 1er cuarto, 1a mitad, pérdidas, rebotes, triples…) contra la línea. Es la versión automática de la hoja `NBA_JAM.xlsx` (OFF / DEF / JAM / registro por juego).

## Cómo funciona

```
GitHub Actions (3 veces al día)  ──►  ESPN API  ──►  data/games.json + data/games.csv  (commit automático)
                                                              │
GitHub Pages (index.html) ◄───────────────────────────────────┘
        └── además consulta ESPN en vivo desde el navegador para los partidos del día
```

- **No hay que pegar nada**: el workflow `.github/workflows/update.yml` baja cada partido terminado y lo agrega a la base.
- **En vivo**: la pestaña *Partidos* lee el marcador de ESPN directo (se refresca cada 60 s si hay juegos en curso) y muestra el acumulado actual vs. la línea.

## Instalación (una sola vez, ~5 min)

1. Crea un repo nuevo en GitHub (público para usar Pages gratis), p. ej. `nba-jam`.
2. Sube todo el contenido de esta carpeta (incluida la carpeta oculta `.github`).
3. **Settings → Actions → General → Workflow permissions** → marca **Read and write permissions** → Save.
4. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main` / `/ (root)` → Save.
5. Tu app queda en `https://TU_USUARIO.github.io/nba-jam/`.

## Usuarios y nube (Firebase, ~10 min)

Varias personas pueden entrar con su cuenta de Google. **Solo entran los correos que el administrador aprueba**, y **cada usuario solo ve sus propios datos** (líneas, movimiento de línea, picks, cruces manuales). Las estadísticas (partidos, jugadores, ranking) son iguales para todos.

1. <https://console.firebase.google.com> → **Agregar proyecto** (p. ej. `nba-jam`; Google Analytics no hace falta).
2. **Compilación → Authentication → Comenzar → Google → Habilitar** → elige tu correo de soporte → Guardar.
3. **Authentication → Configuración → Dominios autorizados → Agregar dominio** → `TU_USUARIO.github.io`.
4. **Compilación → Firestore Database → Crear base de datos** → ubicación cercana (p. ej. `us-west2`) → *modo de producción*.
5. Abre `firestore.rules` de este repo, ya trae el correo de admin (`jon.mgonza@gmail.com`); pega todo en la pestaña **Reglas** de Firestore → **Publicar**.
6. **⚙ Configuración del proyecto → Tus apps → icono Web `</>`** → registra la app (sin Hosting) → copia el objeto `firebaseConfig`.
7. En `firebase-config.js`: pega ese objeto en `window.FIREBASE_CONFIG = { … }` y pon tu mismo correo en `window.APP_ADMINS`. Súbelo al repo.

**Cómo se usa**
- Cualquiera abre la app y toca **Entrar con Google**. Si no está aprobado ve "⏳ acceso pendiente" y su solicitud te llega.
- Tú (admin) ves el botón **Usuarios** con el número de solicitudes: **Aprobar / Rechazar**, agregar un correo directamente o **Quitar** a alguien.
- Al **Salir** se borra la copia local de ese navegador, para que el siguiente usuario no vea nada del anterior. Al volver a entrar, todo regresa desde la nube.
- Mientras alguien no está aprobado (o sin entrar), la app funciona igual pero lo que capture se queda solo en ese navegador.

Notas: el `apiKey` de Firebase no es secreto; la seguridad está en las reglas (paso 5), que valida el servidor: nadie puede leer datos de otro usuario, ni el admin. El plan gratuito (Spark) alcanza de sobra para un grupo.

## Cargar temporadas anteriores (recomendado)

Sirve para probar la app desde ya y para el **historial directo** entre equipos y el historial de jugadores contra un rival.
**Actions → Actualizar datos NBA → Run workflow**, una corrida por temporada (tipos: `2`):

| Temporada | desde | hasta |
|---|---|---|
| 2025-26 | `2025-10-21` | `2026-04-12` |
| 2024-25 | `2024-10-22` | `2025-04-13` |
| 2023-24 | `2023-10-24` | `2024-04-14` |

Cada una tarda ~10–15 min (≈1,230 partidos, con box score de jugadores). Córrelas una por una: espera a que termine (palomita verde) antes de lanzar la siguiente; si lanzas varias a la vez, GitHub cancela las que quedan en espera.
En la app, el selector *Temporada* cambia entre temporadas; el historial directo y "Contra" en jugadores usan todas.

La temporada regular 2026-27 arranca el **20 de octubre de 2026**; a partir de ahí el workflow agrega los juegos solo.

## Pestañas

| Pestaña | Equivale a | Qué hace |
|---|---|---|
| Partidos | hoja **JAM** | Juegos del día (o cualquier fecha). Proyección = promedio de (a favor + en contra) de cada equipo = tu ATGA. Escribes la línea → OVER/UNDER, diferencia, % de juegos de cada equipo que pasaron esa línea y probabilidad aproximada. Botones para registrar tu pick. Para fechas pasadas, la proyección usa solo los juegos previos a esa fecha. |
| Equipos | hojas **OFF / DEF** | A favor, en contra, total, desviación, total en casa / de visita, TO y A/TO. Ordenable por columna. |
| (en la misma tarjeta) | — | **Momio**: dos casillas (OVER / UNDER) junto a la línea; acepta americano (-115, +105) o decimal (1.91). Con el momio la app calcula la probabilidad que necesitas para empatar, la compara con la del modelo y marca **VALOR OVER/UNDER** con el valor esperado (EV) por unidad, más la comisión de la casa. El pick guarda su momio y en *Mis picks* se calcula la ganancia en **unidades** y el **ROI**. |
| (en la misma tarjeta) | — | **Línea en vivo**: cada vez que cambias la línea se guarda en un historial con el momento del juego (Pre, 4:30 - 1Q…), lo que iba acumulado y la proyección en ese instante. Durante el partido la sugerencia usa la **proyección en vivo** = acumulado + lo esperado en los minutos restantes; el ritmo esperado mezcla el promedio de los equipos (pesa como 24 min) con el ritmo real del partido, así que conforme avanza el juego manda más lo que está pasando. Gráfica de línea vs. proyección y picks en vivo (guardan cuánto iba al momento del pick). |
| (en la misma tarjeta) | — | **Proyección ajustada por bajas** (control *Ajuste por bajas*): a la proyección base le resta lo que aportan los jugadores que no juegan (Out en el reporte de lesiones; ya iniciado, los DNP; en partidos terminados, los de la rotación que no jugaron). Aporte = lo que produjo en los juegos de la ventana del equipo ÷ juegos de la ventana, así que si ya llevaba tiempo fuera no se resta doble. Se descuenta solo la parte que el resto no recupera (25 / 50 / 75 %). La sugerencia y la proyección en vivo usan la ajustada; la base se muestra abajo. Para 1er cuarto / 1a mitad se usa la proporción de puntos del equipo en ese tramo. |
| (en la misma tarjeta) | — | **Tiempo y marcador por cuarto** (en vivo y final): cuarto, reloj, minutos jugados con barra de avance. **Racha y jugadas**: racha actual (p. ej. MIL 9-0 en 2:31), parcial de los últimos 5 minutos, mayor racha del partido, gráfica de la ventaja y últimas 8 jugadas; se refresca cada minuto mientras esté abierta. |
| (en la misma tarjeta) | — | **Plantilla nueva** (dentro del control *Ajuste plantilla y bajas*): con los rosters actuales, resta lo que aportaban los jugadores que ya no están y suma lo de los que llegaron (con sus números del equipo anterior, ponderado por cuánto jugaron), aplicando el mismo % de recuperación. Útil al inicio de temporada mientras se usan datos de la anterior. |
| (en la misma tarjeta) | — | **Historial directo**: cuántos enfrentamientos previos fueron OVER y UNDER contra tu línea, promedio y diferencia; **señal** de los últimos 4 (mayoría OVER/UNDER) y si **coincide** con la sugerencia del modelo. En *Seguimiento*, la tabla *Sugerencia + historial directo* mide el acierto de la sugerencia cuando el historial coincide, cuando es contrario y sin historial, y el acierto del historial solo. |
| (en la misma tarjeta) | — | **Alineaciones**: rotación de cada equipo con promedios (MIN, PTS, REB, AST, 3PM, últimos 5) y lesionados del día (Out / Day-To-Day). Antes del juego, titulares probables = los del último partido sin los "Out"; ya iniciado, la alineación real y lo que lleva cada jugador. Suma de promedios del parámetro de los disponibles vs. promedio del equipo (para ver el impacto de las bajas). |
| (en la misma tarjeta) | — | **Alerta de bajas importantes**: debajo de los equipos, en rojo los que están FUERA y en amarillo EN DUDA, si son de los 3 que más anotan del equipo o promedian 15+ pts o 28+ min (últimos 20 juegos); indica si es baja nueva o si ya llevaba partidos fuera (en ese caso la línea ya suele considerarla). **Reemplazo**: en los partidos del equipo sin él, quién subió minutos, sus puntos con y sin él, cuánto recuperan y cuánto anotó el equipo; si nunca ha faltado, el suplente más probable de su posición. |
| (en la misma tarjeta) | — | **Descanso** (control *Descanso*): etiqueta **B2B** / **1 día** junto al equipo y ajuste medido en la liga: cuánto cambia lo que produce y lo que permite un equipo según sus días de descanso, comparado con su propio promedio (todas las temporadas cargadas, solo juegos anteriores a la fecha). |
| (en la misma tarjeta) | — | **Modelo ritmo × eficiencia** (control *Modelo*): posesiones = FGA − OREB + TO + 0.44·FTA. Ritmo esperado = ritmo local × ritmo visita ÷ ritmo de la liga; cada equipo = ritmo esperado × (su eficiencia ofensiva × eficiencia defensiva del rival ÷ la de la liga). *Promedios* sigue siendo tu hoja JAM. |
| (en la misma tarjeta) | — | **Modelo Jugadores (alineación)** y **Mixto**: parte de la proyección del equipo (a favor y en contra del rival) y la mueve según la alineación. Cada jugador tiene un índice = lo que produce por minuto ÷ lo que produce su equipo por minuto en esos mismos juegos; con los minutos estimados de hoy (titulares y los 3 siguientes conservan los suyos, el resto se reparte hasta 240) sale el **índice de alineación** (1.00 = la de siempre). La proyección se mueve 30 % de esa diferencia frente a las alineaciones que el equipo usó en su ventana (tope +6 % / −8 %). *Mixto* = mitad promedios, mitad jugadores. En *Alineaciones* se ve MIN est. y la parte de cada jugador. |
| (en la misma tarjeta) | — | **Mercado** (parámetro Puntos): total y spread de DraftKings que publica ESPN, diferencia contra tu proyección y contra la línea de Playdoit que capturaste. |
| Jugadores | — | Promedios de todos los jugadores (respeta la ventana), ordenables. Al tocar uno: registro juego por juego, línea de prop (PTS, REB, AST, 3PM, P+R+A…) con % over en temporada y últimos 10, y filtro "Contra" un equipo con todas las temporadas cargadas. |
| Ranking | — | Top 10/15/25 por posición (bases y escoltas · aleros y alas-pívot · centros) según el puntaje elegido: **EFF** (fórmula oficial NBA: PTS+REB+AST+STL+BLK − tiros fallados − pérdidas), **Fantasy DFS** (PTS + 1.2·REB + 1.5·AST + 3·STL + 3·BLK − TO) o una estadística sola. Filtros de juegos y minutos mínimos; flecha ▲▼ si viene mejor o peor en sus últimos 5. Toca un jugador para abrir su registro. |
| Gráficas | — | **Promedio por semana** de hasta 3 equipos contra el promedio de la liga (total, a favor o en contra); **campana de Gauss** del equipo 1 (o de toda la liga) con promedio, ±1σ/±2σ y la zona OVER de la línea que escribas (% según la campana vs. % real); **real − línea por semana** de toda la liga (barras OVER/UNDER). |
| Gráficas → equipo partido a partido | — | Eliges un equipo y un modelo: línea azul = total real, gris = línea, naranja = proyección del modelo (puntos verdes/rojos = acertó/falló el lado). A la derecha, en **punteado**, el pronóstico de sus **próximos 5 partidos** (calendario de ESPN) con los datos de hoy. Los partidos de la **NBA Cup** salen con una columna dorada y 🏆 (también en la tabla de próximos), con su récord aparte en el texto. Abajo, el acierto del modelo con ese equipo **acumulado** y de los **últimos 5**, con tendencia (subiendo/bajando), y una ficha del **siguiente partido**. Cada uno de los próximos 5 lleva su **% de acierto estimado** (sobre el punto de la gráfica y en una tabla): promedio de cómo le ha ido al modelo con ese equipo, con el rival y, cuando ya sale la línea, con ventajas de ese tamaño; cada parte ajustada hacia el % general del modelo para no fiarse de rachas cortas. Verde ≥ 55 %, rojo < 52.4 %. |
| Gráficas → equipos en seguimiento | — | Agregas equipos con **+ Seguir** y una fecha (por omisión, hoy). Sólo cuentan los partidos **desde esa fecha**: gráfica del % acumulado partido 1, 2, 3… por equipo, y tabla con el récord **antes de seguirlo** (la racha que viste) contra **desde que lo sigo** (la prueba honesta), unidades, últimos 8 y una lectura (primera lectura a los 15 partidos, confirmación a los 30). Se guarda en el dispositivo. |
| Gráficas → 80/20 | — | **Pareto de ganancias**: unidades ganadas/perdidas por equipo, ventaja, lado (OVER/UNDER), descanso, consenso o favorito, para el modelo elegido; marca en color los grupos que hacen el 80 % de la ganancia. **Pareto de jugadores**: % de puntos de cada jugador del equipo con acumulado, cuántos hacen el 80 %, y **dependencia del top 3** por equipo (resaltados los que dependen más que el promedio). |
| Gráficas → proyección vs. real | — | Cada partido como punto (proyección del modelo vs. total real), verde si acertó el lado y rojo si falló; diagonal "real = proyección", franja de ±1 desviación, correlación, error promedio y sesgo, y lista de **fallas grandes** (más del doble de la desviación). |
| Gráficas → regresión lineal | — | Recta de regresión punteada (real = a + b × proyección, con R²) y, para apostar, cuánto de cada punto de ventaja se cumple y el sesgo. Se recalcula sola. **Sólo sugerencia:** desde 200 partidos con línea, la tarjeta muestra "💡 Sugerencia de la regresión: esperado X → lado y ventaja", pero **no cambia el modelo ni la recomendación de apostar**. Se recalcula cada vez que abres Gráficas. |
| Gráficas → mapa de calor | — | Equipo × semana con el promedio de **total real − línea** (o **real − proyección** del modelo elegido); verde = arriba, rojo = abajo, más intenso = más lejos. Columna de temporada con promedio y conteo O-U; ordenado de más OVER a más UNDER. |
| Registro por juego | **Sheet4** | Cada equipo con G1…Gn, AVG, MEDIA, G/O, G/U, % over contra una línea. Celdas en verde/rojo. |
| Partido → Alineaciones (en vivo) | — | Mientras se juega, columnas **MIN, PTS, REB, AST y 3PM** de cada jugador en ese partido (de ESPN), con la suma del equipo; se actualiza cada minuto. En verde los datos donde el jugador ya alcanzó su promedio. Al terminar el partido sigue mostrando el box score (“Hoy (final)”) hasta que el recolector lo guarde (“Ese juego”). |
| Equipos → tabla de posiciones | — | Este y Oeste con ganados, perdidos, %, juegos detrás del líder (JD), récord de local, de visita y contra su conferencia, últimos 10, racha (G/P) y diferencia de puntos por partido; marca 1–6 (playoffs) y 7–10 (play-in). Desempate simple (porcentaje y diferencia), no el oficial. En la tabla de estadísticas se agregan las columnas **G-P** y **Lugar** (ordenables). |
| Mis picks | columna **Pick** | Se califican solos (ganado/perdido/push) y comparan tu récord vs. lo que sugería el modelo. **Monto por pick** ($) → ganancia en pesos, ROI, apostado y en juego. ✏️ edita lado, línea, momio y monto (recalcula el valor esperado). Exporta CSV o respaldo JSON. |
| Competencia | — | Tabla entre los usuarios aprobados: picks calificados, récord, **% de acierto** (orden principal), unidades, monto apostado y ganancia en pesos; mínimo de picks para entrar al ranking; filtro por periodo y parámetro. Los picks de cada quien se revelan al empezar su partido y desde ahí ya no se pueden editar ni borrar en la competencia (lo hacen cumplir las reglas de Firestore). Si alguien publica un pick después de que terminó el partido, sale marcado **⚠ tarde** y no cuenta. |
| (en la misma tarjeta) | — | **Historial directo**: cuántos enfrentamientos previos fueron OVER y UNDER contra tu línea, promedio y diferencia vs. la línea. **Modelo "Historial directo"**: proyección = promedio de los últimos 4 enfrentamientos entre los dos equipos (sin ajustes); se califica en Seguimiento y Enfrentamientos como los demás modelos. |
| Enfrentamientos | — | Temporada elegida, por enfrentamiento o por equipo: juegos, línea promedio (tu última línea antes del partido o la de DraftKings), resultado promedio, real − línea (tendencia OVER/UNDER), conteo Over/Under, proyección y error promedio, y % de acierto del modelo elegido (Ritmo, Promedios, Mixto o Jugadores). Toca un renglón para ver sus partidos. Al elegir un **equipo**: *Titulares vs. banca* — partidos de la temporada con resultado (G/P), marcador, línea y total, mejor jugador del equipo, **MVP del partido** (mayor EFF de los dos equipos), PTS/REB/AST de titulares y de la banca, minutos de la banca y su mejor jugador; tocando un partido se abre el **box score completo** de los dos equipos; tabla de jugadores (titular / de cambio, promedios, puntos saliendo de la banca, puntos por 36 min); y tendencia: total y Over/Under cuando la banca anota más o menos que lo normal. |
| Seguimiento → *Acierto según la ventaja y % del bank* | — | Partidos agrupados por cuántos puntos se separó el modelo de la línea (0–1, 1–2 … 8+): récord, acierto, unidades, ROI, probabilidad estimada (jalada a 50% con pocos datos) y **% del bank** con Kelly fraccionado (¼ por defecto, máx. 3%) y monto en pesos según tu bank. Tabla acumulada "solo con ventaja de X o más". El monto sugerido también sale en la tarjeta al poner línea y momio. |
| Seguimiento → *Combinaciones de modelos* | — | **Consenso**: acierto cuando los 4 modelos dicen OVER, cuando dicen UNDER, los 4 de acuerdo, los 5 con Historial, 3 de 4 y divididos 2-2 (con Ritmo como referencia), más la lista de partidos con los 4 de acuerdo. Acierto, unidades y ROI cuando varias señales (Ritmo, Promedios, Mixto, Jugadores, Historial directo) recomiendan el mismo lado; solos, pares, tríos o todas. Opción **en contra** (apostar al lado opuesto), **Contar desde** una fecha para probar ideas solo con partidos nuevos, y buscador. Matriz de qué tanto coinciden entre sí. |
| Seguimiento → *Cada modelo con tus líneas y momios* | — | Califica la recomendación de cada modelo (Promedios, Ritmo, Jugadores, Mixto) en **cada partido terminado, aunque no hayas hecho pick**: línea = la que capturaste o, en Puntos, la de DraftKings; momio = el capturado, el de DraftKings o −110. Proyección = foto al capturar tu línea, o **foto automática** que la app guarda antes de cada partido cuando la abres ese día, o recalculada con datos previos. Récord, % de acierto, unidades, ROI; filtros por momento, fuente de la línea, solo con valor / con margen y por modelo (detalle partido por partido). |
| Seguimiento | — | Con tu configuración actual, cada partido terminado contra la proyección que había antes de jugarse: error medio, % dentro de ±5 %, acierto del lado (con tu línea capturada o la del mercado), sesgo y gráfica de error por semana. Tabla de **qué equipos se apegan más a la proyección** (error y sesgo del equipo y del total, % arriba de la proyección) y lista partido por partido. Filtro por periodo y por equipo. |
| Partidos de la Emirates NBA Cup | — | La tarjeta muestra un aviso dorado 🏆 cuando el partido es de la Copa (fase de grupos: noches de Copa entre equipos del mismo grupo; eliminatorias por la nota de ESPN), si cuenta o no en la tabla (la final no cuenta) y cómo han salido esta temporada los partidos de Copa contra la línea. Antes del partido agrega una **Sugerencia Copa**, más prudente que la normal: en eliminatorias, no apostar o monto mínimo; en fase de grupos, no apostar si el modelo va contra la tendencia de la Copa (con 15+ partidos y ≥1 pt de diferencia) o si la ventaja es menor a 4 pts; si no, apostar a la mitad del monto normal. En Seguimiento, filtro **Tipo de partido: Todos / Sólo NBA Cup / Sin NBA Cup** para medir cada modelo aparte; el mismo filtro está arriba en **Gráficas** y aplica a todas sus gráficas (la regresión guardada para las tarjetas siempre usa todos los partidos; la temporada pasada no tiene partidos de Copa marcados). Las fechas y grupos están en la constante `CUP` del index (actualizarla cada temporada). |
| Seguimiento → acierto por semana | — | Tabla semana por semana (lunes a domingo) con el % y récord de cada modelo y de **tus picks reales**, con los mismos filtros de arriba; verde = arriba de 52.4 %, rojo = abajo; ▲/▼ marcan la mejor y la peor semana de cada columna (mínimo 3 picks decididos) y abajo cuántas semanas quedaron arriba de 52.4 %. |
| Sin conexión a ESPN | — | Si ESPN no responde, la app prueba un segundo servidor de ESPN; si tampoco, dice el **motivo** debajo de la fecha. En fechas anteriores muestra los resultados que ya guardó el recolector. Un partido con datos raros en ESPN se omite sin tumbar los demás. |
| Mis picks → calificación rápida | — | Si un pick de días anteriores sigue sin resultado porque el recolector de GitHub aún no corre (sus horarios a veces se retrasan horas), la app consulta el marcador final de ese día directo a ESPN y lo califica; cuando el recolector guarda el partido, se usa el dato guardado. |
| Mis picks → acierto por semana | — | Récord, %, unidades y ganancia en $ de cada semana, con etiquetas **Mejor** y **Peor** (mínimo 3 picks decididos) y la semana en curso marcada. |
| Prueba del modelo | — | Recorre la temporada elegida partido por partido usando solo juegos previos y compara con el real: error medio, sesgo, % dentro de ±5 %, cobertura del rango 80 % y, en puntos, acierto contra la línea del mercado. Compara 16 configuraciones (modelo × ventana × descanso) y deja aplicar la mejor con un botón. |
| Datos / Excel | — | Descarga CSV y código de Power Query para jalar la base a Excel con *Actualizar todo*. |

**Inicio de temporada:** mientras un equipo (o jugador) lleve menos de 20 juegos en la temporada elegida, la app completa con sus últimos juegos de la temporada anterior (en la tarjeta se ve, p. ej., GP 3+17).

**Ajuste de inicio de temporada** (control *Inicio de temporada*, apagado por defecto: en 2026-27 los partidos han terminado más bajos y sin ajuste los modelos aciertan más): mientras la proyección use juegos de la temporada anterior, se le suma lo que el primer mes de esa temporada se produjo por encima de su promedio (en 2025-26, +1.4 puntos por equipo), en proporción a cuántos de esos juegos usa; llega a 0 cuando los equipos tienen 20 juegos.

**Comparación en cada tarjeta:** Ritmo y Promedios lado a lado (Ritmo × eficiencia es el modelo por defecto), con la diferencia y si quedan del mismo lado de la línea con margen (✓ los dos / parejo / ⚠ no coinciden). En *Seguimiento*, la tabla *Ritmo vs. Promedios* dice cuál va atinando más y cómo les va cuando coinciden.

Controles globales: parámetro, temporada, ventana (toda / últimos 20 / 10 / 5), split local-visita, modelo (Mixto por defecto; con Mixto o Jugadores las bajas y los cambios de plantilla ya van incluidos), descanso, promedio o mediana.

## Archivos de datos

- `data/games.json`: un registro por partido `{id, date, season, type, h:{t, pts, q:[Q1..], ast, to, reb, oreb, dreb, stl, blk, pf, fgm, fga, tpm, tpa, ftm, fta, fbp, pip}, a:{…}}`
- `data/games.csv`: 2 filas por partido (una por equipo) con sufijos `_f` (a favor), `_c` (en contra), `_tot` (total del partido).
- `data/slate.json`: calendario de hoy y mañana con lesionados (respaldo si ESPN no responde en el navegador).
- `data/players/<temporada>.json`: una fila por jugador por partido `[game_id, athlete_id, equipo, titular, MIN, PTS, REB, AST, STL, BLK, TO, 3PM, 3PA, FGM, FGA, FTM, FTA, OREB, DREB, PF, +/-]` (~2 MB por temporada).
- `data/athletes.json`: catálogo `id → [nombre, nombre corto, posición, número]`.

## Correr local

```bash
node scripts/update.mjs                        # incremental
node scripts/update.mjs 2026-10-20 2026-11-05  # rango
SEASON_TYPES=2,5,3 node scripts/update.mjs ... # incluir play-in y playoffs
npx serve .                                    # abrir la app en http://localhost:3000
```

## Notas

- Fuente: API pública no oficial de ESPN (`site.api.espn.com`). No requiere llave, pero ESPN podría cambiarla sin aviso; si algo deja de llegar, revisa el log del workflow en *Actions*.
- Los picks, líneas e historial de líneas se guardan en el navegador y, con Firebase, en la cuenta de cada usuario (sincronizados entre sus dispositivos). *Exportar respaldo* sigue disponible.
- Asistencias, puntos, rebotes, triples, 1er cuarto y 1a mitad tienen proyección en vivo; pérdidas, robos, bloqueos y tiros libres no vienen en el marcador en vivo de ESPN, así que ahí se usa la proyección previa.
- ESPN no publica la alineación titular antes del partido; los "titulares probables" son una estimación.
