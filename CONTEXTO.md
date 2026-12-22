# CONTEXTO — Receater

**Última actualización:** 18 de octubre de 2026 (build `2026-10-21.1430`)

Este archivo explica Receater para quien no estuvo en las charlas donde se armó. Cada vez que se cambie algo de la app, se actualiza acá en el mismo commit.

---

## 1. Qué es y qué hace

Receater es una app web (PWA, un solo `index.html`) para anotar gastos, ingresos y ahorros en Argentina (pesos y dólares). La mascota es **Recy**, una trituradora de papel azul que "se come" los tickets. Está toda en castellano rioplatense, sin servidor propio: los datos quedan en el celu y, si el usuario quiere, en su propio Google Drive.

**Funciones actuales**
- **Movimientos**:
  - Cargar gastos e ingresos a mano, contándole a Recy con palabras o con foto del ticket (IA).
  - Gastos con productos del ticket (`items`), cada producto con su categoría.
  - Medios de pago: efectivo, débito, transferencia y tarjeta de crédito (con cuotas y cuotas ya pagadas).
  - Gastos divididos con otras personas ("me deben"), préstamos dados y recibidos.
  - Compra de dólares (con cotización) y pago de tarjetas en pesos y/o dólares.
  - "Lo de siempre": atajos con los gastos que se repiten (3 o más veces en 3 meses).
  - Recy sugiere la categoría según lo que se cargó antes con ese nombre. El usuario confirma.
- **Mes de cobro a cobro**: el período va de un cobro al siguiente (día fijo, último día hábil o sin día fijo), no del 1 al 30.
- **Resumen** ("El Diario de Recy"):
  - Torta por categoría y topes por categoría.
  - "Datos del mes" y "Qué días gastás más" (por día de la semana).
  - Tarjetas: lo que vence, el resumen del banco (subir PDF/foto, Recy lo lee) y "Cuotas que vienen" para los próximos 6 meses.
  - Gráfico de los últimos 6 meses.
  - Cierre del mes, inflación (INDEC) vs. sueldo e imagen del mes para compartir o descargar.
  - Secciones plegables.
- **Fijos**: gastos mensuales (manual, débito automático o con tarjeta, en $ o US$) con estado pagado, por pagar, vencido o en tarjeta. Torta "Fijos vs. sueldo".
- **Ahorros**:
  - Frascos en $ o US$, cada uno con color, meta y fecha objetivo.
  - Historial de movimientos y valor en pesos al dólar del día.
  - Frascos en pesos vs. inflación.
  - **"¿Cuánto puedo ahorrar?"**: sueldo − tarjeta que vence − fijos sin tarjeta − gastos varios del mes, más los próximos 3 meses, una meta mensual (en $ o US$), el botón "separar en un frasco" con el monto ya puesto y el simulador "¿y si…?".
- **Dólar siempre visible** arriba (blue y oficial; al tocarlo muestra todas las cotizaciones).
- **Avisos en el celu sin servidor**: vencimientos de tarjeta y fijos, día de cobro, préstamos y un recordatorio a las 21 si ese día no se cargó nada.
- **Guía de inicio (onboarding)**: explica la app y carga sueldo, cuándo cobra, gastos varios, fijos, tarjetas y Drive.
- **Exportar** a Excel y backup JSON. Importar backup.
- **Páginas legales**: `privacidad.html` y `terminos.html`.

## 2. Cómo se usa

- **Tabs** (un estante de madera arriba): **Movimientos**, **Resumen**, **Fijos** y **Ahorros**. Debajo hay un calendario rojo para cambiar de mes (en Ahorros: Total, mes o día).
- **Pizarra de Recy**: arriba de cada tab hay una pizarra con el número principal y renglones de colores. Recy está al lado con un globito de diálogo.
  - **Estados de Recy**: contento, preocupado o asustado según cómo vas. Al cargar un gasto hace la animación de "triturar" el ticket.
  - **Tamaño**: todas las pizarras miden lo mismo (toman la más alta vista, guardada en `receater.lcdH.*`).
- **Botón principal de cada tab**:
  - Movimientos y Resumen: **"Darle a Recy"** (un ticket), que abre la hoja de carga.
  - Fijos: "+ Nuevo gasto fijo" (un post-it).
  - Ahorros: "+ Nuevo frasco" (una tapa de frasco).
- **Hoja de carga**: pestañas **Gasto / Ingreso / Dólares / Pagué tarjeta**.
  - Arriba: "Lo de siempre" y "Contale a Recy" (texto + **Sacar foto** / **Subir imagen** del ticket).
  - Después: monto, categoría, medio de pago, fecha y hora, dividir, préstamo, frasco y nota.
  - Lo que completa la IA siempre se revisa antes de guardar. Nunca se guarda solo.
- **Resumen**: los botones "Preguntale a Recy" (chat con IA sobre tus gastos) y "¿Me lo puedo comprar?" (simula una compra en cuotas a futuro).
- **Ajustes** (engranaje): cuenta de Google, cuándo cobrás, Recy inteligente (key de Gemini), avisos y recordatorio, personas, categorías, topes, exportar/importar, guía de inicio, privacidad y términos.

## 3. Diseño (respetar)

- **REGLA DE TOMAS: privacidad y términos siempre al día.** Cada vez que un cambio toque qué datos se usan, a qué servicio se conecta la app o qué se calcula, evaluar si `privacidad.html` y `terminos.html` necesitan agregarlo y actualizarlos en el mismo commit. La app nunca manda datos del usuario a servicios de terceros (salvo Google Drive y Gemini con su propia key, ya declarados); a los servicios públicos solo se les piden datos.

- **REGLA DE TOMAS: todo lo nuevo va con la interfaz de la app.** Nunca una tarjeta blanca "normal", un formulario genérico o un diálogo del navegador. Antes de agregar algo, copiá el estilo de lo que ya existe en esa pestaña (libreta con espiral como el Historial, post-it, ticket, frasco, `miniDialog`). Ejemplo: "Plata que rinde" usa las mismas reglas que `#jarGrowthCard`.

- **Estética**: objetos físicos ilustrados, planos y cálidos.
  - Las tabs son un estante de madera con cosas apoyadas.
  - Las hojas son de libreta: Courier Prime, renglones y bordes punteados.
  - Fijos es un post-it amarillo. Los frascos son de vidrio con tapa de color.
  - Resumen es un diario ("El Diario de Recy").
  - Las pizarras son de marcador.
- **Fondos ilustrados por tab** (SVG generado en JS, función `SCENES`):
  - Movimientos: almacén de barrio.
  - Resumen: calle tipo Nueva York.
  - Fijos: cocina con heladera llena de facturas.
  - Ahorros: biblioteca de madera chocolate con frascos.
  - Todos van apagados (opacidad ~.55–.7) para no competir con la interfaz.
- **Tipografías** (Google Fonts):
  - Bricolage Grotesque (display) e Instrument Sans (texto).
  - Courier Prime (libreta), IBM Plex Mono / VT323 (pizarra) y Playfair Display / Source Serif 4 (diario).
- **Paleta base**:
  - Tinta `#1B2430`, acento azul `#2F5BEA`, verde dólar `#1E7A50`/`#1E8A5B`, peligro `#C9374B`.
  - Papel `#FBF8F1`, crema `#F7F2E8`/`#EADFCB`, madera `#D7AE7E`/`#B4844F`.
  - Coral `#EE8A73`, amarillo `#F4C24E`, verde `#76C29B`, celeste `#8DB4E6`.
  - Los ✓ siempre van en verde `#1E7A50`.
- **Íconos**: **sin emojis en ninguna parte.** Solo Font Awesome Free, estilo solid, como sprite SVG embebido (`<symbol id="i-...">`, helper `ico(name)`). Toman el color y el tamaño del texto donde están.
- **Modo oscuro**: existe, pero los fondos ilustrados se mantienen claros (paletas fijas por escena).
- **Responsive**: todo tiene que entrar sin desbordar en 320, 360, 390, 430, 768, 820, 1024, 1100, 1280 y 1440 px.
- **Versión de escritorio (≥1100 px)**: mismo contenido en dos columnas (el JS arma `.vcol-l`/`.vcol-r` en cada tab y `.pcol-a`/`.pcol-b` en el diario; en el celu son `display:contents`). Izquierda (queda fija al scrollear solo si entra entera en la pantalla, `fitLeftCol()`): pizarra de Recy y extras. Derecha: lista principal (movimientos, diario en 2 columnas, fijos, frascos). Arriba, una barra fija con logo, dólar y Ajustes. El botón principal (Darle a Recy / Nuevo fijo / Nuevo frasco) queda abajo, como en el celu (Tomas no lo quiere arriba). Ancho máx. 1240 px.
- **Textos**: cortos, claros, en voseo rioplatense, sin tono de IA.

## 4. Datos

**Dónde se guarda**
- **localStorage**: clave `gastos.v1`, todo el objeto de datos.
- **Google Drive** (opcional, al "Entrar con Google"): archivo **`receater-data.json`** en la **raíz de "Mi unidad"** del usuario, sin carpeta. Si hay varios, se usa el más reciente. Se sincroniza comparando `updatedAt`.
- **Scope**: `https://www.googleapis.com/auth/drive.file`. La app solo ve los archivos que creó ella.
- **Client ID OAuth**: `691647478531-gcdud7lg66o2su8v3mbmmu7if96449st.apps.googleusercontent.com`.
  - Es el mismo proyecto de Google Cloud que se usó para Artdeas/Ideary.
  - No es secreto, pero solo funciona desde orígenes autorizados. Hoy está autorizado `https://receater.github.io`.
  - Para otra app con el mismo Client ID hay que agregar su origen en *APIs y servicios → Credenciales → Orígenes autorizados de JavaScript*.
- **Login**: Google Identity Services (token client). El token dura ~1 hora. Si vence, la app se bloquea con el cartel "Reconectar" hasta que el usuario toca (sin servidor no hay refresh token).

**Estructura del JSON** (datos de mentira; hay más campos opcionales)
```json
{
  "updatedAt": 1760670000000,
  "payRule": "lb",
  "expenses": [{
    "id": "a1b2c3", "type": "expense", "amount": 48250.5, "currency": "ARS",
    "category": "super", "date": "2026-10-15T18:42", "note": "Coto",
    "source": "ticket", "method": "debit", "cardId": null,
    "installments": 1, "paidInstallments": 0, "split": null, "loan": false, "jarId": null,
    "items": [
      { "name": "Leche La Serenísima 1L", "price": 1850, "category": "super" },
      { "name": "Pan lactal Bimbo", "price": 3200, "category": "super" },
      { "name": "Detergente Magistral", "price": 2900, "category": "casa" }
    ]
  }],
  "incomes": [{ "id": "i1", "type": "income", "amount": 1500000, "currency": "ARS", "category": "sueldo", "date": "2026-09-30T09:00", "note": "Sueldo" }],
  "fixed": [{ "id": "f1", "name": "Alquiler", "category": "casa", "currency": "ARS", "amount": 350000, "day": 10, "how": "manual", "start": "2026-01", "end": null, "history": [], "monthAmounts": {} }],
  "cards": [{ "id": "c1", "name": "Visa Galicia", "color": "#2F5BEA", "closeDay": 24, "rule": "due", "day": 5 }],
  "cardPayments": [{ "cardId": "c1", "date": "2026-10-05", "amount": 498061.47, "usd": 18.75 }],
  "jars": [{ "id": "j1", "name": "Viaje", "currency": "ARS", "goal": 5000000, "goalBy": "2027-06", "color": "#E08A2C" }],
  "jarMoves": [{ "id": "m1", "jarId": "j1", "date": "2026-10-01", "amount": 100000, "kind": "deposit", "note": "" }],
  "customCats": [], "budgets": { "super": 800000 }, "merchantCats": { "COTO": "super" },
  "dailyBudget": 400000, "saveGoal": 300000, "saveGoalCur": "ARS",
  "aiKey": "AIza…(key de Gemini del usuario)"
}
```
- **Fechas**: `date` va en hora local `YYYY-MM-DDTHH:mm`, sin zona horaria.
- **Gasto de súper**: `category: "super"`.
- **Productos del ticket**: van en `items` (`name`, `price` final y `category`). Solo existen si el gasto vino de un ticket o se cargaron a mano; si no, `items: []`.
- **Origen del gasto** (`source`): `manual`, `ticket` o `statement` (resumen de tarjeta).
- **Ingresos**: `type: "income"` y `category` puede ser `sueldo`, `extra`, `otro_ing` o `prestamo`.
- **Otros campos posibles**:
  - `cardStmt`, `payOverrides`, `people`, `settles`, `lastRate`, `closeSeen`, `budgetWarned`, `remindDaily`.
  - `lastMethod`, `lastCardId`, `lastJar`, `lastFixedDay`, `peopleOff`.
  - Los fijos también pueden tener `cardId` y `currency: "USD"`.

**Claves de localStorage** (además de `gastos.v1`)
- **Cuenta de Google y sincronización**:
  - `receater.gtoken`: token de Google y su vencimiento.
  - `receater.linked`: este navegador ya está vinculado a un Drive.
  - `receater.user`: nombre del usuario.
  - `receater.email`: email del usuario.
  - `receater.autoFail`: el navegador no deja reconectar sin un toque.
  - `receater.localAntesDeEntrar`: copia de lo local antes de entrar con Google.
- **IA y cotizaciones**:
  - `receater.gkey`: key de Gemini.
  - `receater.aiInviteOff`: el usuario ocultó la invitación a activar la IA.
  - `receater.quotes`: cache del dólar, 30 minutos.
  - `receater.infl`: cache de la inflación, 1 día.
  - `receater.fxCasa`: casa de cambio elegida para compras de dólares.
  - `receater.cpkCasa`: casa de cambio elegida para el pago de tarjeta.
- **Pantalla y preferencias**:
  - `receater.tab`: última tab abierta.
  - `receater.folds`: secciones plegadas del Resumen.
  - `receater.lcdH.s` / `.m` / `.l`: alto de las pizarras.
  - `receater.onb`: ya vio la guía de inicio.
  - `receater.bannerDismissed`: cerró el cartel de Google.
  - `receater.notify`: avisos prendidos.
- **Avisos**: se guardan en Cache Storage (`receater-alerts` / `alerts.json`) y los muestra `sw.js`.

## 5. IA

- **Modelo**: Google **Gemini**, con la key **del propio usuario** (gratis en Google AI Studio). Se llama directo desde el navegador, sin servidor. Usa `gemini-2.5-flash` con fallback a otros modelos flash.
- **Dónde está la key**: en `localStorage` como `receater.gkey` **y** dentro del JSON de Drive como `aiKey` (raíz del objeto). Así se sincroniza entre dispositivos. No se incluye en los backups exportados.
- **Para qué se usa**:
  - Entender un gasto contado con palabras.
  - Leer fotos de tickets.
  - Leer resúmenes de tarjeta (PDF o foto). Si la IA no está o falla, los PDF del banco con texto se leen sin IA.
  - "Preguntale a Recy" (preguntas sobre tus datos).
- **Qué devuelve la lectura de un ticket**: `tipo`, `monto` (total), `moneda`, `fecha`, `hora`, `nota` (nombre del comercio), `categoria`, `medio` e `items: [{ nombre, precio, categoria }]`.
  - **No devuelve cantidad**: "2 x Leche" queda como un producto con el precio de la línea.
  - Al guardar se transforma a `items: [{ name, price, category }]`.

## 6. Publicación

- **Repo**: `github.com/Receater/receater.github.io`, organización **Receater**, rama `main`. Se mudó de `receater/receater.github.io`; el remoto viejo redirige.
- **Hosting**: GitHub Pages desde `main` / raíz, en **https://receater.github.io/**. Publicar es hacer push a `main`: se actualiza en 1–2 minutos.
- **Archivos**:
  - `index.html`: toda la app.
  - `sw.js`: service worker, solo para notificaciones.
  - `manifest.webmanifest` e `icon.svg`.
  - `privacidad.html` y `terminos.html`.
  - `README.md`, `DEPLOY.md` y este `CONTEXTO.md`.
- **Versiones**: cada cambio sube `const BUILD = "AAAA-MM-DD.HHMM"` en `index.html`. La app compara su BUILD con el publicado y avisa "hay una versión nueva".
- **Autor de los commits**: Tomas `<tomaspcarballes@gmail.com>`.

## 7. Decisiones tomadas (no deshacer sin hablarlo)

- **Sin servidor**: todo corre en el navegador. Por eso:
  - El login de Drive vence cada hora.
  - Los avisos dependen del service worker.
  - Mercado Pago no se puede conectar en automático.
- **Drive con `drive.file`**: lo más privado posible. El creador nunca ve datos de nadie.
- **La IA nunca guarda sola**: completa el formulario y el usuario revisa.
- **Key de Gemini propia del usuario**: costo cero para el proyecto y privacidad.
- **Con Drive vinculado y token vencido, la app se bloquea hasta reconectar**: para no perder sincronización. Excepción: sin internet deja seguir.
- **El mes va de cobro a cobro.** Las cuotas y la tarjeta cuentan el día que se pagan, no el de la compra.
- **"Pagué tarjeta" existe en dos lugares a propósito**: en la hoja de carga y en cada tarjeta del Resumen. El usuario lo quiere así.
- **"Gastos varios del mes"**: es el total de un mes entero (no lo de un día). Si no se carga, se calcula con el promedio sin tarjeta ni fijos.
- **Diseño**:
  - Sin emojis, solo íconos Font Awesome solid. Checks en verde.
  - Fondos ilustrados apagados.
  - Las pizarras miden lo mismo en todas las tabs.
  - En touch no hay auto-focus.
- **Guía de inicio**: con "Atrás" y "Saltear" en cada paso. "No tengo día fijo" va como opción separada.

## 7a. Dónde está tu plata (cuentas)

- Botón "¿Dónde está tu plata?" debajo de la pizarra de Movimientos (la pizarra no cambia). Abre la libreta `#accSheet` con cada cuenta, su saldo estimado, lo que rinde por día y en el mes, y el total.
- `data.accounts`: `{ id, prov, name, color, main, tna (null = automática), anchor:{amount, date} }`. `ACC_PROVS` lista billeteras, bancos digitales, bancos y efectivo de Argentina (con color).
- Al cargar un gasto, los chips de pago son: Efectivo, una por cuenta ("Débito Galicia", "Mercado Pago"…) y las tarjetas. No se pregunta de nuevo de dónde salió la plata. Se guarda `accountId`. Ingresos: "¿Dónde entró?" (por defecto la principal). Tarjetas de crédito: `card.payFrom` (de qué cuenta se pagan; por defecto la principal). Gastos viejos sin cuenta: débito/transferencia → principal, efectivo → efectivo.
- Saldo: desde el último "¿Cuánto tenés hoy?" (`anchor`) se suman ingresos y se restan gastos y cuotas de tarjeta el día que se pagan; si la cuenta rinde, se suma el interés de cada día (compuesto diario, solo con saldo positivo).
- Tasa automática cuando hay dato público: fondos de las billeteras (ArgentinaDatos FCI, por nombre: Mercado Fondo, Ualá, Delta Pesos para Personal Pay, Cocos Ahorro, Prex) y `/v1/finanzas/rendimientos` (Lemon, Belo, Ripio, Fiwind, Letsbit; APY → TNA). Naranja X, Brubank y otras cuentas remuneradas no tienen dato público: la tasa se pone a mano. Bancos: caja de ahorro sin interés salvo que se ponga a mano. Los nombres de fondo de cada billetera no están confirmados; si no aparece, cae a manual.
- **Lápiz en la pizarra** (Movimientos, mes actual, cuando dice "Te queda"): `openFixLeft()` pregunta cuánto te queda de verdad (con atajo "Usar lo de mis cuentas") y carga la diferencia como gasto/ingreso sin anotar (`adjust: true`, sin cuenta: no pregunta de dónde salió ni toca las cuentas; tiene que funcionar aunque el usuario no cargue cuentas). El lápiz va al final del renglón del monto, del mismo color que el número. Si la suma de las cuentas no coincide con "Te queda", la pizarra lo avisa.
- **Lápiz en la pizarra de Ahorros** (vista total): `openFixJars()` corrige todos los frascos juntos con movimientos `kind:"adjust"`. Fijos y Resumen no llevan lápiz.
- Botón "volver arriba" (`#goTop`, estilo libreta; en compu pegado a la esquina inferior derecha de la ventana, a 24 px; en celu arriba de "Darle a Recy") aparece al bajar más de 700 px; se oculta con hojas o diálogos abiertos.
- "Te da para $X por día" lleva un ícono de info (`explainPerDay`) que muestra la cuenta: cobrado − gastado (sin hoy) − fijos pendientes − a devolver, dividido los días hasta el próximo cobro. Las líneas de `setBoardLines` aceptan `{ t, info }`.
- Los gastos/ingresos `adjust` no mueven los saldos de las cuentas (solo hacen cerrar la pizarra con la realidad).
- En la libreta: "Pasé plata de una cuenta a otra" (`data.accMoves`: `{ id, from, to, amount, date }`; ej: cajero = banco → efectivo; no es gasto) y "Actualizar saldos" (todas las cuentas juntas; vacío = no cambia). Si el saldo real no coincide con el calculado, `reconcileDiffs` ofrece cargar la diferencia como "Gasto sin anotar" (categoría otros) o "Ingreso sin anotar" (`adjust: true`, con su `accountId`, el día de hoy; no se descuenta dos veces porque el ancla es de hoy), así cierra también la pizarra.
- Solo pesos por ahora (los dólares siguen en los frascos).

## 7i. Recorrido por la app y escuelita opcional (notas de Tome)

- **Recorrido (walkthrough)** en vez de pantallas de texto: velo gris con un "agujero" que hace foco en una parte real de la app y un globito con una explicación corta; Siguiente / Atrás / Saltear recorrido. Pasos en `TOUR` (pizarra, Darle a Recy, las 4 pestañas, el mes, ¿Dónde está tu plata?, Aprender, Ajustes); cambia de pestaña solo. Arranca al terminar la guía de inicio y desde Ajustes → "Recorrido por la app". Se sacó de la guía el paso de texto "Cómo funciona".
- **Escuelita en escritorio:** los temas van en 2 columnas y a la izquierda hay un índice "Temas" con el progreso de cada uno (clic = va al tema). En el celu ese índice no aparece.
- **Estados vacíos** ("Recy tiene hambre", "Todavía no tenés frascos"…): hoja de libreta con espiral y Recy con hambre.
- **Escuelita como extra opcional:** la pizarra dice "Extra opcional" y el progreso es por tema ("0 de 6 temas", no "0 de 27 lecciones"), con "No hace falta para usar la app". Los capítulos se llaman "Tema N"; la tarjeta "Para hoy" pasó a "Si tenés 2 minutos".

## 7h. Idioma (español / inglés)

- `LANG` sale de `localStorage["receater.lang"]`; si no hay, del idioma del navegador (es* → español, el resto → inglés). Se cambia en Ajustes ("Idioma / Language") y en el primer paso de la guía de inicio; al cambiar, recarga.
- La app sigue escrita en español. En inglés, una capa al final del script traduce lo que aparece en pantalla con un `MutationObserver`: diccionario exacto `I18N_DICT` (texto ES⇥EN por renglón) y patrones `I18N_EN_P` para frases con números (los grupos capturados también se traducen si están en el diccionario); meses y días se traducen solos.
- **Regla al agregar textos nuevos:** sumar su traducción a `I18N_DICT` (o un patrón). Lo que no está, queda en español.
- No traducido todavía: lecciones de la escuelita (en inglés se avisa), `terminos.html` y `privacidad.html`, mensajes de la IA. Los montos siguen con formato argentino ($ 1.500,00).

## 7g. Corregir lo que te debe una persona

- En la hoja de una persona (cuánto te debe / le debés), cada renglón tiene un lápiz (`pbEdit`): en gastos divididos, préstamos que hiciste (cambia también el monto del gasto) y préstamos que te hicieron (cambia el ingreso) se corrige ahí mismo la parte de esa persona (no puede pasar el total del gasto, salvo en préstamos); en pagos que anotaste ("Te dio"/"Le diste") se corrige el monto; lo demás (lo pagó otra persona, te prestó, fijo compartido) abre el gasto, ingreso o fijo donde se cargó.

## 7f. Importar resumen de Mercado Pago (PDF)

- Botón en la libreta "¿Dónde está tu plata?": "Importar resumen de Mercado Pago (PDF)". Se lee en el dispositivo con pdf.js (`mpParse`): cada renglón se arma alrededor del "ID de la operación" (la descripción puede ir en 2 líneas). La parte "Resumen de tenencias en dólares" se saltea.
- `mpClassify`: "Rendimientos" → un solo ingreso por mes; "Ingreso de dinero" → pase banco → MP (`accMoves`); "Transferencia enviada/recibida" a vos mismo (nombre del titular del resumen) → pase entre cuentas; a otros → gasto / ingreso; "Pago …" / "Pago con QR …" → gasto con categoría sugerida (aprendida o por palabras); "Débito por deuda Créditos…" → Intereses. Lo ya cargado (mismo día y monto, o mismo `mpId`) viene destildado.
- Pantalla de revisión (`#mpSheet`): tildar/destildar y cambiar categoría; al sumar se guardan con `source:"mp"`, `mpId` y la cuenta Mercado Pago (se crea si no existe). Pendiente: resumen de Galicia y otros bancos.

## 7e. Categorías editables

- Todas las categorías se pueden editar (nombre y color), también las que vienen con la app: "Editar categorías" en la carga de un gasto, o "Editar esta categoría" en la hoja de un fijo. Las de la app guardan el cambio en `data.catEdits` `{ id: { name, color } }` (no se borran); las propias (`data.customCats`) se pueden borrar (sus gastos y fijos pasan a Otros).
- Al guardar un fijo, todos los pagos ya cargados de ese fijo (`fixedId`) toman la categoría del fijo.

## 7d. Datos para pagar un fijo

- Cada fijo puede guardar `payTo` (link de pago, alias o CBU/CVU) y `payWho` (a nombre de quién, ej: Mamá). Se carga en la hoja del fijo ("Datos para pagarlo").
- En el calendario de fijos pendientes y al abrir un fijo en la pestaña Fijos aparece un renglón con "Abrir link ›" (si empieza con http/www o tiene una barra) o "Copiar" (alias/CBU). Ojo: los alias llevan puntos, por eso no se toman como link.

## 7c. La escuelita de Recy

- Es **otra sección**, separada de los gastos. El botón "Aprender" (gorro) de la barra de arriba, a la izquierda del dólar, entra al **modo escuelita** (`enterLearn`): se ocultan las pestañas, el mes y "Darle a Recy", y se muestra `#viewLearn` con su propio fondo (escena `learn`: un estudio con biblioteca, ventana, cuadro con gráfico, escritorio). El botón pasa a "Volver a mis gastos"; tocar el logo también vuelve (`exitLearn`). `render()` no hace nada mientras `learnOn`.
- Dashboard: pizarra con Recy y el progreso, tarjeta "Para hoy" (próxima lección) y capítulos como libretas con espiral (mismo estilo que el Historial). En compu, dos columnas como el resto.
- Lección: dentro de la página (no en una hoja): texto, dibujito (`LEARN_FIG`: tres partes del sueldo con tus fijos, frascos del colchón, deuda pagando el mínimo, triángulo, crecimiento al 30% TNA, una empresa vs. muchas), "Lo que te llevás", "En tu caso" con link a la parte de la app (`learnGo`: dash, list, fixed, accounts), preguntita y "Leída · siguiente".
- Contenido en `LEARN` (JS). Progreso en `data.learned` `{ idLeccion: "YYYY-MM-DD" }`.
- Hechos los 6 capítulos (27 lecciones): 1 Ordenar la plata · 2 Gastar menos sin sufrir (arranca con "Darte gustos también es parte del plan": tono sano, sin culpa) · 3 Inflación y tasas · 4 Dónde poner la plata · 5 Acciones desde cero (broker/ALyC/CNV, cómo comprar, diversificar, miedo, estafas) · 6 Impuestos (dólar tarjeta y percepciones, monotributo, Ganancias y Bienes Personales; siempre aclarando que las reglas cambian y a chequear en ARCA). El aviso de "no es recomendación" va en rojo con ícono de alerta, al pie del índice y en cada lección de los capítulos 4 y 5.
- Siempre educación, nunca "comprá esto"; aviso al pie y sección en `terminos.html`. Pensado para alguien que no sabe nada.

## 7b. Plata que rinde

- Libreta "Plata que rinde" (mismo estilo que el Historial) en Ahorros (después de los frascos; en escritorio, columna derecha). Guarda `data.yields`: `{ id, kind:"fund"|"rate", name, amount, start, fund, units, vcp0, usd, tna, cur }`.
- **Fondo común**: se elige de la lista de ArgentinaDatos (`/v1/finanzas/fci/{mercadoDinero,rentaFija}/{ultimo,penultimo}`, sin key). Se guardan las cuotapartes (`units = monto / vcp`); el valor es `units × vcp` del día, lo de hoy sale de la diferencia con el valor anterior y la TNA se estima con esos dos valores. Cache diaria en `receater.fci`.
- **Cuenta con tasa** (Naranja X, etc.): TNA a mano, interés compuesto diario desde `start`.
- "¿Cuánto tenés hoy?" reinicia el cálculo con el monto real de la app. Es estimación; no se suma a gastos ni ingresos todavía.
- Falta confirmar en el navegador real que ArgentinaDatos responda (CORS); si falla, se ofrece "Cuenta con tasa".

### 7j. Header de escritorio, ayuda y configuración más liviana
- En escritorio (≥1100px) el header es fijo y de ancho completo, con las pestañas adentro (un IIFE las mueve según `matchMedia`). En celu queda igual.
- Botón de ayuda (?) en el header (`openHelp`): Recorrido, Configurar la app, Aprender.
- Flujo de primera vez: bienvenida → recorrido (`startTour`) → al terminar, `offerSetup` pregunta "¿Configuramos la app juntos?" (localStorage `receater.setup`).
- Header de escritorio pegado al techo (top 0): logo a la izquierda, pestañas centradas (absolutas), botones a la derecha; igual en Aprender. Entre 1100 y 1299px "Aprender" queda sólo con ícono.
- REGLA: nada con cara de default. `.set-row` son filas punteadas tipo libreta con ícono; radios y checks propios (tilde verde); inputs de diálogos y del frasco subrayados como libreta; el frasco usa Courier.
- Configuración (`openSetup`): 4 preguntas con contador, todo salteable; los fijos no piden monto y la tarjeta sólo pide nombre (día 10 por defecto).

### 7k. Modo oscuro
- Ajustes → Tema: Automático / Claro / Oscuro (localStorage `receater.theme`). Un script en el `<head>` pone `data-theme` en `<html>` antes de pintar.
- El CSS oscuro se GENERA: `python3 tools/gen-dark.py` lee todo el CSS y escribe entre `/*DARK-START*/` y `/*DARK-END*/` la versión oscura de cada regla con colores (OKLab: papel → oscuro, tinta → clara, botones negros → gris levantado, madera y colores vivos quedan, texto blanco queda). CORRER DESPUÉS DE TOCAR ESTILOS.
- Modo claro = como se veía antes (fondo ilustrado sobre fondo oscuro, svg al 70%). No aclarar el modo claro.
- Tema: diálogo con filas Automático/Claro/Oscuro y tilde verde (`.theme-dlg`).
- Ajustes a mano van después de `/*DARK-END*/` (fondos ilustrados con brightness, outline del header).
- Links de pago (`.pay-to a`) no se ponen violetas al visitarlos.

### 7l. Ahorros como estantería
- `.jar-shelf`: estantería de cubos; la madera es el fondo de la grilla (el gap son las paredes) y cada frasco (`.jar-slot`) es un cubo. 2 columnas en celu, 3 en tablet, auto en escritorio.
- El líquido es el progreso; una plaquita abajo (`.js-label`, tapa apenas la base del frasco) muestra nombre, saldo, ≈ pesos, % de la meta y lo que entró en el mes. Click → `openJarDetail`.
- `fillShelf` completa la última fila con lugares vacíos para que el estante quede parejo (se recalcula al cambiar el tamaño).

### 7m. Cuentas: saldos que no se pierden
- Cada movimiento guarda `at` (hora de carga; lo viejo quedó en 0). El "tengo $X" (`anchor`) también guarda `at`.
- Del día del "tengo $X" solo se suma lo cargado DESPUÉS de decirlo (antes se ignoraba todo ese día, y lo que cargabas más tarde ese mismo día no bajaba el saldo).
- Al actualizar saldos, pasar plata o editar una cuenta se re-dibuja todo (pizarra incluida).
- Si todas las cuentas tienen saldo, la pizarra usa la plata real: "Te queda" = cuentas − fijos por pagar − tarjeta que vence ANTES del día de cobro (si vence el mismo día que cobrás, se paga con el sueldo nuevo y no se resta) − lo que tenés que devolver. Primera línea: "En tus cuentas $X". El lápiz abre "actualizar saldos". El "por día" sale de ese número.
- Si alguna cuenta dice ¿?, todo sigue como antes (cobraste − gastaste).
- Drive: si cambiás algo mientras se está subiendo, se vuelve a subir al terminar (antes ese cambio quedaba sin subir).
- Header en celu: el logo no se tapa; "Aprender" solo ícono ≤600px, botones de 40px ≤420px, cotización oculta ≤375px.

### 7n. Un solo "Te queda" y textos (revisión oct 2026)
- `teQuedaReal(y,m)`: cuentas − fijos sin pagar − tarjeta que vence antes de cobrar − a devolver. Lo usan la pizarra de Movimientos, la fila "Te queda" del Resumen y la explicación del "por día". Si alguna cuenta no tiene saldo → null y se usa cobraste − gastaste.
- Fijos: "Te queda libre" pasó a "Sueldo después de fijos" (mide otra cosa).
- Resumen: comparación con el mes anterior solo si ese mes tiene datos; si no, nada. Categoría nueva → "Nuevo: no tenías en X".
- Resumen, tarjetas: en el mes actual, arriba "Próximo pago: $X el 30 oct" (aunque caiga en el mes siguiente). "Ver las N compras del resumen".
- Cuentas: "Rinde por día ≈ $X" + "Este mes te rindió ≈ $Y".
- Ajustes manuales se llaman "Ajuste de saldo" (se migran los viejos al cargar).
- Préstamo ya devuelto: muestra lo que prestaste, no "$ 0 de $ X".
- Cartel de Google más compacto; al tocar "Ahora no" avisa que se puede entrar desde Ajustes. Idioma: cualquier idioma del navegador en español → español.

### 7o. Resumen con ahorro aparte, filtros y colores
- Resumen: el ahorro va primero, con rayas en la torta y su fila "Ahorraste" (fondo rayado + aclaración), y abajo el encabezado "Gastos".
- Movimientos: chips para filtrar por categoría (con total y cantidad) y total del día al lado de cada fecha (pesos, sin tarjeta ni compra de dólares). Estado en `listCat`.
- Categorías: los colores que ya usa otra categoría tienen un puntito ("Ya la usa X"); se pueden elegir igual. Para una nueva, Recy propone uno libre (`freeColor`: el tono más lejos de los usados).
- Frascos: el nombre en la plaquita usa hasta dos renglones.

### 7p. Novedades (patch notes) — REGLA
- `NEWS` en index.html: lista de versiones (v, fecha, título e ítems en es y en). Se abre desde el botón de ayuda (?) → Novedades, y desde Ajustes → Novedades.
- Si hay una versión que no viste, el (?) tiene un puntito rojo (`receater.newsSeen`). La primera vez que alguien abre la app no se le marca.
- **REGLA: cada actualización que cambia algo que el usuario ve suma su entrada arriba de todo en `NEWS` (versión nueva, o sumar a la del día), en español y en inglés, con textos cortos de usuario, no técnicos.**

### 7q. Herramientas nuevas (oct 2026)
- Comparación con el mes anterior (`prevExpensesFair`): en el mes actual se corta el anterior en la misma cantidad de días ("a esta altura"). En categorías del Resumen y debajo del total de cada tarjeta. Sin datos del mes anterior, nada.
- "Lo que viene" (`upcomingList`/`openUpcoming`): botón en Movimientos debajo de "¿Dónde está tu plata?". Fijos sin pagar + pagos de tarjeta hasta el cobro (lo que vence el día de cobro dice "se paga con el sueldo nuevo"). Ticket con total.
- Cierre de mes (`openMonthClose`): ticket con cómo te fue + "Separar plata para los frascos" (abre ¿Cuánto puedo ahorrar?). Aparece solo una vez al abrir la app en un período nuevo (hasta 15 días), y desde el aviso del Resumen.
- Topes: botón "Que Recy los proponga" (promedio de hasta 3 meses completos; si no hay, lo del mes llevado al mes entero; redondea a $5.000; no pisa topes puestos).
- Categorías propias: "Juntar con otra categoría…" mueve gastos, ítems, fijos, topes y comercios aprendidos, y borra la vieja.
- Fijos: libreta "Suscripciones" (categoría suscripciones), por mes y por año, dólares al dólar de hoy.
- Ajustes → Copia de seguridad: bajar .json (sin la clave de IA) o cargar uno (reemplaza todo, con confirmación).

### 7r. Volver a hoy
- Mirando un período que no es el actual, debajo del rango aparece "Volver a <mes>" (y "Este mes todavía no empezó" si es futuro). Un mes futuro se ve casi vacío (solo pagos de tarjeta, "Cargá tu sueldo", fijos sin pagar) y se confundía con que se había borrado todo.
- En Configurar la app, cambiar la regla de cobro cuando ya hay datos pide confirmación.

### 7s. Prolijidad (1.7)
- Movimientos: buscador (`.search-bar`) arriba de los filtros (`#listFilter`, fuera de `#days`); en compu ambos van en la columna derecha. Filtros en varias líneas, máximo 6 + "+N más".
- "Lo que viene" se sacó como botón: los pagos de tarjeta que vencen ANTES del día de cobro se suman a la tablilla de fijos ("lo que todavía te falta pagar"). Lo que vence el día de cobro es del mes siguiente.
- Torta del Resumen: el ahorro con rayitas radiales (como un reloj), no diagonales.
- Frascos: cubo de alto fijo, frasco del mismo tamaño, plaquita de alto fijo apoyada en el estante (tapa apenas la base), siempre con nombre, saldo (≈ pesos), barra y texto.
- Dólar hoy: pizarra de casa de cambio (`.fx-board`, excluida del generador oscuro), brecha blue/oficial, calculadora y "Cargar compra de dólares".
- Fijos en compu: torta y suscripciones lado a lado, tickets en 2 columnas.
- Escuelita en compu (≥1100px): un tema por vez a la derecha (`learnTopic`, por defecto el primero con lecciones sin leer), elegido desde el índice "Temas"; lecciones en 2 columnas. En el celu siguen todos los temas.
- "Guardar el mes como imagen": misma torta (ahorro con rayitas), Gastaste / Ahorraste / Te queda, 5 categorías con comparación o % del sueldo. Cambios del Resumen → reflejarlos también acá.

### 7t. Cierre de tarjeta
- `cardCloseInfo(card)`: próximo cierre del resumen (`stmtClose`) y cuándo se paga lo que compres después (`cardSchedule` de una compra ficticia del día siguiente).
- Pizarra de Movimientos: "Hoy cierra X" / "Mañana cierra X" arriba, con ⓘ que explica desde cuándo va al resumen siguiente y cuándo se paga.
- Aviso al celu el día del cierre a las 9:15 ("Hoy cierra X · Lo que compres desde mañana lo pagás el …").

### 7u. 1.8
- Filtros de Movimientos: una sola fila con flechas ‹ › (`#listFilterW`, `lfArrows`).
- Compu: `placeMonthNav()` mueve el calendario del mes arriba de la pizarra (columna izquierda de la vista activa), más compacto (`.mn-side`). En el celu vuelve a su lugar.
- Ahorro en la torta (Resumen e imagen del mes): puntitos blancos, no rayas (las rayas parecían divisiones de categorías).
- Fijos: grupos "Por pagar" / "En tarjeta · X" (uno por tarjeta, sin repetir la tarjeta en cada ticket) / "Ya pagados", con total. Terapia parcial: "Te falta 1 sesión · pagaste $X", monto que falta "de $total". Suscripciones en `#subsBox`, debajo de la pizarra (columna izquierda en compu). Compu: torta a la izquierda y lista a la derecha.
- Detalle de frasco (`#jdSheet`): altura fija (88vh, máx 820px), scrollea adentro.
- Aviso de la escuelita en amarillo (warning), no rojo. Dólar hoy en verde, el select con chevron.
- REGLA: todo cambio del Resumen se refleja en "Guardar el mes como imagen" (`shareMonthImage`).

### 7v. 1.9
- `setTab` vuelve arriba (scrollTo 0) al cambiar de pestaña.
- Hojas: arrastrar la barrita para cerrar usa pointer events (dedo y mouse).
- Calendario: debajo de la franja roja, el día de hoy grande + día de la semana (`.mn-today`), caret más grande.
- Compu: header minimalista (blanco translúcido con blur, botones sin caja, pestañas al 80%). Columna derecha arranca a la altura del calendario.
- Escuelita en compu: fila de arriba con pizarra · temas · "si tenés 2 minutos"; abajo el tema elegido a lo ancho (lecciones en 3 columnas).
- Detalle del frasco: el brillo del vidrio sigue en la cabecera.
- Filtros: caja de libreta, flechas con degradé.

### 7w. 1.9.1
- Bug: el `focusin` de las hojas hacía scrollIntoView al foco automático del monto → "Darle a Recy" abría corrido. Ahora solo en touch y solo si el campo quedó tapado. Hojas con `overflow-x:clip`. Se sacó la animación ticketIn (rompía el scroll).
- Header de compu: cajón de madera entero con todo adentro (botones crema, pestañas más grandes en un hueco hundido).
- Escuelita en compu: temas como cuadernitos de colores (grilla 3x2); el tema elegido abajo como cuaderno abierto con espiral al medio.

### 7x. Color principal violeta (Recy nuevo)
- Recy nuevo (diseño de Tomas): cuerpo #8478DC, tapa/patas #6355C7, tinta #21194A. Acento de la app = #6355C7 (antes #2F5BEA); en oscuro #A79DF0.
- Recy (recySVG, icon.svg) todavía no se cambió: Tomas manda los frames.

### 7y. Sin textos cortados
- REGLA: ningún texto, placeholder ni botón se corta con "…". Lo largo baja de renglón (tickets `.sub`, fijos `.st`, historiales). Placeholders cortos. Textareas de Recy con 3 renglones. Detector: scratchpad `cut.py` (placeholders que no entran, elementos con overflow).
- Plaquita del frasco más alta (94px): nombre en 2 renglones, ≈ pesos abajo.
- Fotos y texto a Recy: `fast` (gemini-2.5-flash sin "pensar") e imagen máx 1280px.
- Hojas con scrollbar finita sin flechas.

### 7z. 1.11
- Hojas partidas (`.sheet-split`): `buildSheetHeads` mete el contenido en `.sheet-body`, que es lo único que scrollea; `sheet.scrollTop` está redirigido al cuerpo. No aplica a frascos ni al post-it.
- Darle a Recy (`reorderAdd`): monto arriba; Recy compacto (Contale / Sacar foto / Subir, el texto se abre al tocar); "¿Quién pagó?" (`#whoField`, `syncWho`) maneja las casillas otherOn/splitOn/lendOn (ocultas); fecha, hora y nota en `<details class="more-det">`. Fondo con renglones de ticket.
- Plaquitas de frasco compactas (52px): nombre (se achica para entrar, `fitJarNames`), plata y barra con %. Lo demás en el detalle.
- Categorías e ingresos conservan el azul viejo (#2F5BEA); el violeta es solo el color de la app. Botón "Darle a Recy" con el ícono violeta.

### 7aa. 1.11.1
- Darle a Recy: "¿Quién pagó?" va antes de la categoría (con sus campos justo abajo); las 4 opciones se ven siempre en un gasto. Categorías plegadas: las 8 más usadas + "Ver todas (N)" (`catsAll`).
- Plaquita: nombre en hasta 2 renglones (alto fijo, todas iguales), % siempre ("0%" vacío, "—" sin meta) con ancho fijo.

### 7ab. Resumen de tarjeta: preguntar categoría
- Fase "ask" de `renderStmt`: buscador de categorías, todas las categorías; tocar marca y "Siguiente ›/Listo ›" (sticky abajo) confirma, incluida la que propuso Recy. `#stSheet` y `#sheet` con altura fija (92dvh).
- `catSave`: si el nombre ya existe y se estaba creando desde otro flujo (`catAfter`) o desde Darle a Recy, se elige la existente.

### 7ac. Pagos de deudas visibles
- "X me pagó todo" / "Anotá una parte": además de saldar, guarda en `data.settles` un registro `{log:true, closed:true, all, dir, amount, date, at}`. Se ve en Movimientos (`renderSettleLog`, sello SALDADO / A CUENTA) y suma/resta en la cuenta principal (`accFlows`), así "Te queda" y el por día se actualizan. No es gasto ni ingreso.
- Botón "X me pagó todo" ahora es primario (parece botón).

### 7ad. Repetidos y total del resumen
- "No, son distintos" / "Son dos pagos distintos" guarda el par en `data.notDups` (`dupKey`, `notDup`) y `findRepeats` no lo vuelve a sugerir.
- Tarjeta con total del resumen cargado (`data.cardStmt`): "Te llega" muestra ese total. Abajo "Según el resumen: X" + faltan anotar / ya cargaste todo / "en la app sumás $Y de más" (repetido, fijo en otro resumen o compra del próximo).

### 7ae. Deudas en cuotas (1.12)
- `plan = {n, day, start:"YYYY-MM"}` en: préstamo recibido (income prestamo `.plan`; `dueDate` = última cuota), "Pagó otro" (`paidBy.plan`), "Le presté" (`split.plan`). UI con casilla "en cuotas" (`planUIinit`/`planRead`/`planFill`, prefijos bor/oth/len).
- `planRefs`/`planCuotas`: pagos normales cubren desde la primera cuota; adelantos (`adv` en devoluciones, `advAmt` en paidBy/split) desde la última. `planDueIn` se suma a `toRepay` (resta del Te queda). Tablilla "lo que te falta pagar" muestra "Cuota k de n". Avisos el día antes.
- Hoja de la persona: próxima cuota y botón "Adelantar" (queda también como ticket en Movimientos).
- "Pagó otro": las cuotas van a la vista ("¿En cuántas cuotas se lo devolvés?", 1 = de una; con 2+ aparece el día).
- Último día antes de cobrar: la pizarra dice "Último día antes de cobrar: hoy te quedan $X".

- Bug arreglado en `accStatus`: el loop de días comparaba con la hora (d a las 12:00 > ahora) y lo del día no contaba antes del mediodía. Ahora compara por fecha (iso).

## 8. Pendientes e ideas

- **Revisión de interfaz (21/10):** chequeo automático de textos que se salen y elementos que se pisan en todas las pestañas, hojas y diálogos, a 320/390/820/1280 px, en español e inglés. Arreglado: botones partidos (`.seg` ahora hace salto de línea), fijo ya pagado mostraba monto negativo (ahora "pagado ✓"), y en celus de ≤360 px las pestañas, el calendario de fijos y "Cuentas con amigos". Repetir el chequeo cada vez que se agregue interfaz.


- **Escuelita, próximos pasos**: glosario tocable y "No entendí, explicámelo de otra forma" / preguntar con Gemini. Revisar cada tanto los datos de impuestos (cambian).
- **Recy dibujado por Tomas (lo hace él)**: guía y plantilla en `recy/` (`recy-guia.png`, `recy-plantilla-1024.png`). 10 emociones + 8 animaciones = 50 PNG de 1024×1024 transparentes, patitas en y=872, centrado en x=512. Diseño nuevo de Tomas: Recy con lentes, boca con borde violeta oscuro (paleta violeta); sin brazo a la vista (solo lo saca en saludo, festejo y señalar); el papelito no es parte de Recy: va solo en Comer 1-3 y además suelto como `recy_papel.png` (y `recy_tiritas.png`). Tutorial completo en el doc "Cómo animar a Recy en Procreate" (claude.ai). Cuando Tomas pase los PNG: achicarlos, armar tiras (sprites WebP) por animación y reemplazar `recySVG()`.
- **Separar `index.html` en archivos** (propuesto, a confirmar con Tomas): CSS y JS en archivos aparte con `?v=BUILD` para el caché.

- **Pulir la versión de escritorio**: la primera versión en columnas ya está; falta ajustar detalles con el uso.
- **Importar movimientos del banco** (Galicia y otros): Mercado Pago ya está; falta un resumen de ejemplo de cada banco.
- **Reconexión de Drive sin cartel**: necesita un servidor mínimo para el refresh token (por ejemplo, un Cloudflare Worker). Postergado.
- **Cuenta compartida**: descartada por ahora.
- **Asistente de IA para aprender y ahorrar**: chat con Gemini (key del usuario) para pedir consejos con los datos propios del usuario, más una sección educativa sobre inversiones (acciones, CEDEARs, FCI, plazo fijo, bonos) explicadas sin tecnicismos: riesgo, horizonte, diversificación. Siempre como educación, no como recomendación de compra. A definir con Tomas.
- **Probar en iPhone/iPad**: campos de fecha, que no se mueva la pantalla al abrir hojas, avisos, compartir la imagen del mes y la reconexión con Google desde la guía.
- **Google Cloud (lo hace Tomas)**: cargar los links de privacidad y términos y el mail de soporte en la pantalla de consentimiento, y agregar el dominio de Despensa como origen autorizado.
- **Verificación de la app en Google**: para sacar el aviso de "app no verificada". Requiere cargar privacidad y términos en la pantalla de consentimiento.

## 9. Conexiones con otras apps

- **Despensa** (nombre provisorio, inventario de casa: heladera, freezer, alacena, limpieza y baño; qué falta y qué vence; recetas con IA) se conecta a Receater **solo en modo lectura**:
  - Lee `receater-data.json` del Drive del usuario y toma los `items` de los gastos de ticket (sobre todo `category: "super"`) para ofrecer sumarlos al inventario.
  - Usa la misma key de Gemini (`aiKey` del JSON) para no pedirla de nuevo.
  - Usa **el mismo Client ID de Google** que Receater (con `drive.file` solo así puede ver ese archivo). Lo único necesario es agregar el dominio de Despensa como origen autorizado en Google Cloud.
  - **Despensa nunca escribe en `receater-data.json`.** Receater no cambia nada por esta conexión.
- **Ecosistema a futuro**: Receater, Ideary y Despensa unidas por un hub común. Cada repo tiene su `CONTEXTO.md` para darle contexto a los chats de cada app y del hub.

## 7af. Header en compu sin pisarse (2026-10-30)
- Los botones de la derecha van en `.brand-right`. En ≥1100px `.brand` es grid `minmax(max-content,1fr) minmax(0,680px) minmax(max-content,1fr)`: las pestañas se achican en vez de pisar Aprender/dólar.
- `.fab` en compu centrado sobre la columna derecha (`left:calc(50% + 231px)`), no tapa la izquierda.
- `.hello` hace salto de línea en vez de "…".

## 7ag. Calendario y resumen de tarjeta vs banco (2026-10-30)
- `navTitle(y,m)`: si el mes va de cobro a cobro, el título del calendario son las fechas ("30 oct – 29 nov"); abajo "Tu mes de noviembre · empieza cuando cobrás" (abre Cuándo cobrás). Hoy: "30 de octubre, viernes".
- Movimientos: con `data.cardStmt[key]` y sin pago, el grupo de tarjeta muestra el total del banco ("según tu resumen"). `stmtGap` muestra banco vs anotado y, si anotaste de más, cada fijo virtual con "Viene en el próximo" / "Ya está con otro nombre" (con Deshacer).
- `data.fixStmt["fixedId|YYYY-MM"] = {v:"next"|"in", card, pay}`: "next" corre el vencimiento del fijo un mes (`virtualFixed`, `moved`), "in" no lo cuenta ese mes.
- Importar resumen: una devolución por el mismo monto y moneda cancela una compra del resumen (no se carga ninguna) o borra un gasto ya cargado de esa tarjeta (checkbox tildado).

- Pago de tarjeta con dólares: si pesos pagados ≈ total del resumen (o compras en pesos) − percepciones RG 5617, esas percepciones se borran solas y Recy avisa.
- Grupo de tarjeta pagado: muestra el pago (pesos + dólares), no la suma de lo anotado.
- `cardDueARS(end)`: tarjetas sin pagar que vencen desde hoy hasta antes del cobro (usa el total del resumen si está). Lo usan la pizarra y teQuedaReal; la pizarra muestra "Tarjetas por pagar".
- `accFlows`: las tarjetas salen de la cuenta por el pago cargado (pesos + usdArs, con su `at`); sin pago, solo lo vencido antes de hoy se toma como pagado.
- `openCardPayFill(card,key)`: botón Pagar en la lista Por pagar y "Pagué la tarjeta" en el grupo de Movimientos, con el resumen ya puesto.
- Preguntale a Recy: timeout 30s y 2 modelos, aviso "Sigo haciendo cuentas" a los 12s; el contexto suma PLATA LIBRE HOY (teQuedaReal) y DÓLAR HOY.
- `micSetup(btn, textarea, after)`: botón Hablar (MediaRecorder → Gemini transcribe, máx 60s). En Preguntale a Recy (pregunta sola al terminar) y en la barra de Darle a Recy (abre el texto).
- Hablar: usa SpeechRecognition del navegador (es-AR, escribe en vivo); si no hay, graba y transcribe con Gemini (flash-lite, 20s). Botón: Hablar → "Tocá para terminar" → (Gemini) "Pasando a texto…".
- Gemini: 2.5 dado de baja (oct 2026). `AI_MODELS` = 3.5-flash, flash-latest, 3.5-flash-lite, 3.1-flash-lite, flash-lite-latest, 2.5-flash; `AI_LITE` para audio. Recuerda el último que anduvo (`receater.aiModel`). En 3.x usa thinkingLevel "minimal" y si da 400 reintenta sin. Errores van a console.warn.
- Comparaciones del mes en curso: `prevExpensesFair` incluye entero el pago de tarjeta del período anterior si este período ya tiene uno; pizarra y diario dicen "a esta altura"; tarjetas: "que el resumen de X". Categorías en $0 no se muestran.
- `usdPlan()`: cuántos dólares comprar = sueldo − fijos − gasto variable promedio (hasta 3 períodos; con tarjeta, sin fijos/ahorro/préstamos/dólares), tope plata libre, 10% colchón, y opción recortando 30% las 2 categorías más grandes. Va al contexto de Preguntale a Recy.
- Hablar (v3): siempre graba con MediaRecorder; en Chrome/Edge además dictado en vivo (en iPhone no). Si el dictado no entendió nada, el audio va a Gemini (AI_LITE).
- Logo: Alfa Slab One, un solo color.
- Recy chat: `#askSheet.chat-panel` (panel derecho en compu, pantalla completa en celu), botón `#askFab` (cara de Recy) en todas las pestañas. askGo pide a Gemini accion "responder" o "anotar"; anotar → `askAnotar(texto)` abre Darle a Recy y corre tellSmart para revisar y guardar. Lleva historial corto (askHist).
- Pizarra Resumen: la comparación con el mes anterior solo con el mes terminado.
- Comprar dólares (nuevo, con frascos USD): `#fxSplit` reparte entre frascos (fxAlloc), muestra cuánto falta a cada uno, botones Llenarlo/Poner/Todo acá; lo no asignado va al frasco común (jarId null). Guarda una compra por frasco con `fxGroup`. "Sin frasco" ahora se llama "Frasco común" y en Ahorros se ve como tarjeta.
- Frascos: "Pasar a otro frasco" (jmKind "move") crea dos jarMoves move-out/move-in con `link` (se borran juntos). Frasco común = `commonJar(cur)` con id "__common__" (jarMoves con `cur`); en Ahorros tiene botón "Pasar a un frasco". Los traspasos no cuentan en net/out.
- Ingreso nuevo: Aguinaldo.
- Pago de tarjeta: elegís la cuenta (`cpkAcc`, default card.payFrom o la principal); se guarda en `pay.accountId` y accFlows la usa. Si la tarjeta no tenía payFrom, queda la elegida.
- fixInstance: pagos de un fijo en otra moneda se convierten (fixUsdRate); si cubren 85%+ cuenta pagado entero.
- `placeFab()`: en compu fija --fab-x al centro de .vcol-r de la pestaña (en Fijos, sobre #fixedList > .list). Corre en render y resize.
- `render` envuelto: guarda scrollY y lo restaura (no salta al abrir un ítem); setTab marca render.reset para ir arriba.
- Hoja de una persona: cada gasto muestra qué fue (nota o productos), categoría, fecha, total y su parte; con productos, "Ver N productos". openPersonBal sin moneda elige sola.
- Ojito (privacidad): `data.privacy = {on, all}`. `applyPrivacy()` cambia montos por "$ ••••" en la pizarra de Movimientos, cuentas, Ahorros, sueldo y calendario (MutationObserver + render). Con all=false (default) se ven igual "Te da para … por día" y "Te deben". Ajuste en Ajustes.

## 7ah. Tests, centavos y "¿De dónde sale?" (2026-11-04)
- **Antes de cada push: `python3 tests/run.py`** (Playwright, hora congelada en 2026-10-30 11:00, datos inventados en tests/fixture.json que reproducen errores pasados). Si falla, no se publica. Sumar un caso cada vez que aparece un error de cuentas.
- Totales grandes sin centavos: `roundCentsIn` sobre `CENTS_SEL` (pizarras, calendario, total de cuentas, frasco común), corre con el MutationObserver de applyPrivacy.
- "¿De dónde sale?" (`#leftWhy`, `explainLeft`) al lado de Te queda: cuentas, fijos sin pagar y tarjetas que vencen antes de cobrar.
- Versión de prueba (staging): Tomas la deja para más adelante.
- Recy con las caras de Tomas: `recy/faces/recy_<cara>.webp` (512px, lienzo entero) y `ava_<cara>.webp` (recorte del cuerpo para chat y botón). `RECY_FACES` mapea los moods de la app (happy, full→satisfied, worried, hungry, …). `recySVG` mete la imagen en el mismo viewBox y deja el papelito y las tiritas del SVG para la animación de comer. Faltan las animaciones (frames) que Tomas ya tiene dibujadas.
- Íconos: icon-192/512.png, icon-maskable-512.png, apple-touch-icon.png (fondo crema #F5E8C8), favicon-32/64.png (Recy sin fondo), hechos con la cara Feliz. icon.svg queda viejo, sin usar.
- `spendChart(exps, title, color)`: en compu (≥1100px), al buscar o filtrar categoría, barras por mes (últimos 12, pesos) con promedio.
- Recy por defecto: Feliz. Satisfecho solo justo después de comer (recyFlash), con todos los fijos pagados o las lecciones terminadas.
- "Pagó otro" en cuotas (`paidBy.plan`): entries() lo reparte en las fechas de cada cuota (sin tarjeta). La pizarra separa "Debés" (lo de ahora) de "En cuotas $X · la próxima $Y el …".
- Cuadro de suscripciones (renderFixed): las de USD usan el tipo real del último débito en pesos (con impuestos) y las compartidas restan lo que ponen otros (`shares`); línea `.sp-sub` explica cada una.
- Al pagar un fijo con otro monto: "Este mes vino así" guarda `f.monthAmounts[key]` (solo ese mes). Al editar, el resto excluye el propio gasto.
- Reparto: la fila de ahorro invierte colores (más = verde) y dice "Ahorraste $X más/menos".
- Auditoría de colores/textos de comparación: tarjetas e imagen compartida dicen "a esta altura" en el mes en curso.
- Ojito en cada pizarra (renderStage agrega `.priv-eye`, menos Aprender); PRIV_SEL cubre todas las `.recy-stage`, #donutBox, tarjetas del Resumen y #viewFixed.
- Imagen para compartir: `fitF` achica textos que no entran; la comparación de cada categoría va en su propia línea debajo de la barra.
- "Por día": spentToday excluye compras con tarjeta que vencen desde el próximo cobro (untilD) y cuenta tu parte (eff). Cuentas con amigos: deuda paidBy en cuotas que no empezó dice "Le vas a pagar a X".
- Pizarra: "Hoy te quedan" se sigue mostrando; las compras con tarjeta del mes que viene van en una línea aparte "Hoy con tarjeta: $X, se paga el mes que viene".
- Ojito cerrado: en las pizarras las líneas `.mk` con plata se ocultan (hidden) salvo las de `data.privacy.keep` (perday, today, owed, accounts, spent; default perday+today). Ajustes: un switch `.priv-keep` por cada una. Se sacaron de la pizarra "En cuotas…" y "Hoy con tarjeta…".
- "Hoy te quedan" se muestra siempre (no solo si gastaste hoy).
- Ojito cerrado: `.priv-on .board .lcd-meta` más alto para que el globito no tape líneas; #accOpenSub se oculta salvo keep "accounts".
- Ojo: KEEP_RE/PRIV_KEEP matchean texto, así que llevan también el inglés (la UI se traduce). Si agregás líneas, sumá ambos idiomas.
- Ticket por foto: imagen a 1100 px, timeout 20 s por modelo (budget 60 s) y texto de progreso en tellBusySub.
- aiNorm: acomoda respuestas de Gemini (lista, objeto anidado, números como texto) antes de aiApply. Foto de ticket a 1400 px.
- Ticket: si Gemini responde vacío, reintenta con modelos no-lite y sin thinking mínimo; si sigue vacío muestra error "empty".
- Cuentas con personas: chips #pbAccs (pbAcc, default principal); settles log y préstamos extra guardan accountId; accFlows lo usa. loanRepay desde un settle marca viaSettle para no contar dos veces.
- Movimiento "Le pagaste a X" (settle log): al tocarlo abre un diálogo para cambiar la cuenta (accountId); muestra la cuenta en el subtítulo.
- Settle log editable: monto (x.orig guarda el original; la diferencia va a un settle abierto x.adjId "Corrección del monto") y cuenta.
- Personas: switch #pbOld "Ya estaba pagado de antes" → settle log con accountId "__none__" (accFlows lo ignora). applyPersonPay ordena paidBy en cuotas por la próxima cuota.
- **Claude ↔ Receater (buzón)**: tras sync, `claudeBridge.start(api)` crea en Drive "Receater/for-claude" con README (CLAUDE_README, versión CLAUDE_README_V), Google Doc "receater-inbox (Claude writes here)" y "receater-claude-log.md". Cada 2 min exporta el doc a texto, toma bloques <<<RECEATER {json} RECEATER>>>, lo vacía y guarda en data.claudeInbox. `showInbox()` muestra cada propuesta con checkboxes; `claudeApply(a)` aplica (saldar_persona, agregar/editar/borrar gasto/ingreso, fijo_monto, saldo_cuenta, tasa_cuenta, cuenta_pago_persona). Resultado ✓/✗ en el log. pbRecord(amt, {note, acc, date, quiet}) reutilizable.
- spentToday excluye devoluciones/préstamos/cuotas a personas (repaysId, viaSettle, paidBy, loan).
- Ajustes → "Cambios de Claude" (#claudeBtn): claudeBridge.check(true) y muestra qué pasó (sin Drive, error, nada).
- Buzón: limpia comillas tipográficas/espacios raros antes de JSON.parse y deja en el log los bloques que no pudo leer (texto crudo).
- monthExpenses excluye repaysId/viaSettle (devolver préstamos no es gasto). entries(): pago de tarjeta adelantado sin compras ese día que coincide (±2%) con el próximo resumen impago → esas compras pasan a la fecha del pago (x.early).
- Ajustes: íconos (.hico) inyectados por JS en cada fila; grupo "Claude" arriba con #claudeBtn y badge. Aviso flotante #claudePill cuando hay propuestas. Buzón: marcador nuevo <<<RCT … RCT>>> (README v2; acepta RECEATER también) para que versiones viejas abiertas no lo vacíen; guarda las propuestas antes de vaciar el doc.
- Buzón: acciones fijo_fin y agregar_fijo (README v3).
- Pagar un fijo con otro monto: por defecto "Vino otro monto" (fixDiffMode month) = queda pagado y actualiza history desde ese mes. "Pago parcial" es la otra opción. Se sacó "Cambió el precio".
- Buzón: acciones comprar_dolares (gasto "ahorro" por frasco con fx {usd, rate} y fxGroup) y transferencia (data.accMoves). README v4.
- Buzón: acción agregar_cuenta (efectivo → prov "cash", tna 0, anchor con saldo). README v5.
- fixedPendingARS: fijos en USD debitados en pesos usan el costo real del último débito (fixRealRate, con impuestos) si es mayor al dólar de hoy.
- Buzón: pagar_fijo (en partes, cada una con medio/cuenta). README v6.
- Buzón: agregar_gasto acepta dividir_con (split.people). README v7.
- Tickets: prompt pide cantidad, precio_unitario, total de línea, descuento y recargos; aiNorm reparte el descuento proporcional entre ítems y suma recargos como ítem.
- Buzón: agregar_gasto "ya_en_saldo" → at:1, así no se resta de un saldo ya informado (README v8).
- POR DÍA (definición de Tomas, no tocar): (cuentas − fijos por pagar − a devolver) / días que faltan para cobrar (hoy incluido). No se suma lo gastado hoy. Lo que te deben no cuenta. Línea "Hoy gastaste $X" informativa.
- Vuelve "Hoy te quedan / te pasaste": (lo que tenías a la mañana ÷ días) − lo gastado hoy. "Te da para" sigue siendo el simple.
- Buzón: frasco_saldo (ajuste del frasco a un saldo real, meta opcional). README v9.
- Cuentas con `total` (gift card/prepaga): la fila muestra "Usaste $X de $Y". Buzón agregar_cuenta acepta "total". README v11.
- data.reserveUSD {ars}: "Apartado para dólares", se resta de Te queda; comprar_dolares lo consume. Cuentas con a.apart (gift card) no suman en accTotal; la pizarra muestra "X: te quedan $Y". Buzón: apartar_dolares, cuenta_aparte (README v12).
- Buzón agregar_gasto acepta "cuotas" (README v13).
- spentToday excluye ahorro (jarId/categoría ahorro) y ajustes de saldo.
