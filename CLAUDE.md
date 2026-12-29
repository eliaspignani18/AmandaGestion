# AmandaGestion

Sistema interno de gestión de **Amanda Gráficos** (productos personalizados: stickers,
vinilos, UV, tarjetas, Party Box, banners, etc.). Lo usamos Eli y Sofía para administrar
producción, costos y cobros. Desplegado en `gestion.amandagraficos.store`.

> No es la web pública (esa es `amandagraficos.store`, solo para clientes). Esto es la
> herramienta interna.

---

## Stack técnico

- **Frontend:** un único archivo `index.html` con HTML/CSS/JS plano. **Sin frameworks**,
  sin build step.
- **Backend / datos:** Supabase (cliente `sb`). Seguridad por RLS.
- **Login:** compartido entre Eli y Sofi (no hay usuarios separados).
- **Idioma:** todo en español rioplatense (UI, comentarios, mensajes).

---

## Reglas de arquitectura (NO romper)

1. **Todo en un solo `index.html`.** No partir en módulos ni meter un bundler.
2. **Cero frameworks y cero build.** Si hace falta una librería, traerla por CDN y
   justificarlo.
3. **Solo la `anon key` pública de Supabase en el front.** Nunca la `service_role`.
   La seguridad se apoya en RLS.
4. **Antes de tocar el esquema de Supabase (tablas/columnas), avisar y proponer el
   cambio.** No crear ni borrar columnas sin confirmar.
5. **Cambios chicos y verificables.** Editar lo justo y explicar qué se tocó.

---

## Tablas en Supabase

- `pedidos` — la principal (ver campos abajo).
- `clientes` — id, nombre, whatsapp, tipo ('particular', etc.). Si se carga un pedido sin
  cliente vinculado, se crea uno automáticamente.
- `gastos` — gastos del negocio (monto, fecha, pagado_por, puede vincularse a `stock`).
- `stock` — insumos (nombre, etc.).
- `muestras` — muestras a medida mandadas a negocios para conseguir clientes (negocio, rubro, contacto,
  que_se_mando, fecha_envio, estado 'enviada'|'respondio'|'compro'|'no', cliente_id, notas). Vista "Muestras
  a medida" dentro de Clientes; se carga aparte (`loadMuestras`), no en `loadAll`.
- `envios_plotter` — registro de envíos al plotter. **Un envío = una lámina** (`archivo`, `material`, `ancho_cm`, `largo_cm`,
  `orden_plotter`). `envioCuenta` calcula m² (Pampa redondea para arriba a 0,05) y precio esperado; `envioDiferencia` avisa si cobran de más.
- `tarifa_config` — config única (id = 1): `valor_hora`, `margen` (margen objetivo en %),
  `materiales` (objeto con precio por m² según tipo de material), `metas_mensuales`
  (jsonb, meta de ganancia neta de cada mes = cobrado − gastos: `{"2026-12": 328000, ...}`; leer con `metaDeMes(clave)`:
  si el mes no tiene, vale la última anterior) y `meta_mensual` (la vieja meta única, solo de respaldo).

---

## Campos de la tabla `pedidos`

Datos del cliente / pedido:
- `id`
- `cliente_nombre`, `cliente_whatsapp`, `cliente_id`
- `descripcion` — obligatoria
- `estado` — una de las 8 etapas (ver abajo)
- `precio_cliente` — lo que se le cobra al cliente
- `cobrado` (boolean) y `cobrado_por` (Eli/Sofi)
- `sena` — seña recibida. Lo cobrado = precio si `cobrado`, si no la seña (`cobradoDe`); lo que debe = precio − seña
  (`debeDe`). Se usa en Dashboard, Estadísticas y meta. El balance Eli/Sofi sigue contando solo pedidos cobrados.
- `notas`
- `fecha_entrega` — fecha límite para entregar (opcional). En la lista se ve en rojo si venció y en naranja si faltan 2 días o menos; en el inicio aparece en "Entregas próximas" (vence en 3 días o menos). También ordena "Qué hago ahora".
- `estado_cambiado_at` — cuándo cambió el estado por última vez (lo completa el front en `cambiarEstado` y en `savePedido` si es nuevo o cambió el estado). Se usa para la alerta "sin movimiento" (`diasSinMovimiento`, campanita al lado del cliente): no entregado y (a) estado quieto 5 días o más, o (b) entrega en 3 días o menos (o vencida) y estado quieto 3 días o más. Si es null, se toma la fecha de carga.
- `fijado` (boolean) — chinche de "Qué hago ahora": lo deja primero. Si la columna no existe, la chinche no se muestra.
- `cargado_por` — Eli o Sofi (quién lo cargó)
- `origen`, `tipo_producto`
- `medidas` (jsonb) — desglose por tamaño: `[{d: qué es, c: cantidad, w: ancho cm, h: alto cm}]`. Solo con varias medidas (o una con nombre); ahí `cantidad` = total y `ancho_cm`/`alto_cm` quedan null. Leer siempre con `medidasDe(p)` / `areaPedido(p)`.
- `trabajos` (jsonb) — cuando el pedido tiene más de un trabajo (ej. papel en casa + vinilo en Pampa) o se imprime en casa por hoja: `[{plotter, tipo, material, largo, hojas, listo, enviado, entregado, medidas}]`. Null = un solo trabajo en las columnas de siempre. Con varios, `plotter_usado` = todos unidos con " + ", `cantidad` = total y `material_tipo`/`largo_lamina_cm`/`medidas` quedan null. Leer SIEMPRE con `trabajosDe(p)`. La Cola muestra cada trabajo en su plotter; El estado de cada uno sale de `trabEstado(tr)` (pendiente / enviado / listo / entregado; se guarda en las marcas `enviado`, `listo`, `entregado`, y entregado implica listo): cualquiera que no sea pendiente sale de la cola.
- `largo_lamina_cm` — largo en el rollo de 1 m. Si está, el costo del material sale de ahí (`materialM2(trabajo)`); si no, de las medidas. El DTF de Once Again es por metro lineal de un rollo de 58 cm (`anchoRollo`).
- **Duplicar pedido** (`duplicarPedido`): botón en la lista y en el formulario de edición. Copia todo menos fechas, estado (vuelve a
  `recibido`), cobro, seña, costo extra, nota de cierre y estado de los trabajos. Si se agrega un campo propio de cada pedido, limpiarlo ahí.
- `presupuesto` (jsonb) — ítems del "Presupuesto para el cliente": `[{c: cantidad, d: qué es, p: precio, r: regalo}]`. Arma el mensaje de WhatsApp (presupuesto / entrega) en el formulario del pedido; el Cotizador lo llena con "Pasar al pedido". Solo se manda si hay ítems (no falla si la columna no existe).

Datos para costo y producción:
- `cantidad`, `ancho_cm`, `alto_cm`
- `plotter_usado` — texto (qué plotter se usó), NO es un costo
- `material_tipo` — tipo de material (se cruza con `tarifa_config.materiales`)
- `minutos_diseno`, `minutos_corte` — tiempos de trabajo
- `costo_materiales` — costo de materiales (manual o autocalculado)
- `costo_mo` — costo de mano de obra (autocalculado, ver abajo)
- `costo_extra` — gasto de más al hacerlo (desperdicio, reimpresión) y `nota_cierre` — qué pasó.
  Se cargan en el **cierre del pedido** (cartel que aparece al pasar a Entregado, `abrirCierrePedido`),
  que también corrige minutos y materiales reales. La ganancia en Estadísticas resta `costo_extra`.
  "Pasar al pedido" del Cotizador completa `costo_materiales` con el costo estimado si está vacío.

---

## Estados del pipeline (campo `estado`) — son 8

1. `recibido` — Recibido
2. `diseno` — En diseño
3. `plotter` — Plotter (enviado al plotter)
4. `retirar` — Listo para retirar
5. `preparacion` — En preparación
6. `cortar` — Falta cortar
7. `listo` — Listo para entregar
8. `entregado` — Entregado

(La lista está definida en la constante `ESTADOS`, con su color cada una.)

---

## Costos y margen (¡OJO, esto cambió respecto a la idea original!)

El costo de un pedido **NO es un solo campo**. Se compone de:

- **Materiales** (`costo_materiales`): se puede cargar a mano, o el sistema lo calcula
  solo como `m² de material × precio por m²` del tipo de material (`materialM2(trabajo)`: largo en el rollo si está,
  si no la suma de las medidas) y la tabla `tarifa_config.materiales`.
  Los materiales que empiezan con `Casa · ` son impresos en casa: su precio es **por hoja A4** (papel + tinta) y se
  multiplica por `hojas`. Con varios trabajos se suman (`costoTrabajo`, `costoPedido`).
- **Mano de obra** (`costo_mo`): se autocalcula como
  `((minutos_diseno + minutos_corte) / 60) × valor_hora`, con el `valor_hora` de
  `tarifa_config`.

Cálculos en la pantalla de tarifas:
- `ganancia = precio_cliente − costo_materiales − costo_mo`
- `costo_total = costo_materiales + costo_mo`
- `precio_sugerido = costo_total × (1 + margen / 100)`  (margen objetivo de la config)

**Importante:** hoy la ganancia **SÍ incluye la mano de obra**. (Esto contradice una nota
vieja que decía que no se contaba; el código sí la cuenta.) No cambiar este criterio sin
que Eli lo pida explícitamente.

Los cotizadores (vinilos, UV, tarjetas) muestran ganancia en pesos. La ganancia se ve en
pesos y el margen objetivo en %.

---

## Tablero (dashboard)

**Qué hago ahora** (`renderPrioridades`, al lado del Calendario; en el celu, arriba): pedidos por hacer + tareas sueltas, una sola lista para Eli y Sofi. Orden: fijado,
fecha (si va al plotter, la de mandar), sin fecha al final; a igual fecha, señado y después más días quieto. `prioPaso(p)` dice qué falta.
Los listos van aparte.

Métricas principales:
- **Activos** — pedidos con `estado` distinto de `entregado`.
- **A cobrar** — suma de `precio_cliente` de los pedidos con `cobrado = false`.
- **Cobrado** — suma de `precio_cliente` de los pedidos con `cobrado = true`.
- **Saldo** — `cobrado − total de gastos` (verde si positivo, rojo si negativo).

Otras: trabajos entregados, unidades de stickers, m² producidos, y un **balance por
persona** (Eli / Sofi) que cruza cobros y gastos de cada uno.

---

## Cotizadores

Hay herramientas de cotización para: vinilos (V), vinilos UV, y tarjetas. Calculan área,
costo, venta y ganancia por pieza, con un margen objetivo configurable.

---

## Flujo de trabajo

- **Prueba local:** se trabaja y se prueba localmente en VS Code antes de subir nada.
- **Despliegue:** cuando está OK, `git push` → sube a GitHub → se publica solo en
  `gestion.amandagraficos.store`.
- Regla: **no pushear sin probar local primero.**

---

## Convenciones

- Textos y etiquetas de la UI en español rioplatense, tono cercano.
- Nombres de columnas en Supabase en snake_case y en español (`cliente_nombre`,
  `costo_materiales`, etc.). Mantener ese estilo.
- Evitar combinaciones de azul + amarillo en lo visual (preferencia de marca).
- **Modo ninja** (`data-ninja` en `<html>`, localStorage `ag-ninja`): tapa marca y montos con CSS sobre `<span class="nj">`;
  no cambia los textos reales, así los mensajes a clientes siguen diciendo Amanda Gráficos.

---

## Notas

- Mantener este archivo por debajo de ~200 líneas.
- Revisarlo cuando cambie algo importante del proyecto.
