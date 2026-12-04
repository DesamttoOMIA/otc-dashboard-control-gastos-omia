# #12 (3.3) — Registros faltantes en Notificaciones

Investigación del 2026-12-04. **No tiene cambio de código asociado:** el objetivo
es dejar documentado por qué el Centro de notificaciones no muestra todas las
SOLPED abiertas y cómo se comporta cada etapa que alimenta el panel.

## Resumen

El panel no pierde registros por un error de cálculo. Cada grupo de
notificación aplica sus propios filtros, y solo uno de ellos es un umbral
arbitrario: el de «SOLPED sin OC», que exige más de 10 días desde la creación
de la solicitud.

Las demás etapas usan ventanas de negocio (7 días), filtros duros de carga
(documentos que no llegan al modelo) o simplemente no tienen alerta.

> **Actualización (3.9, #18).** Después de esta investigación se agregó la
> alerta «OC sin nota de entrada» (umbral de 30 días) y el panel muestra la
> regla de cada grupo cuando se filtra un tipo de notificación. Ver
> [Transparencia de las reglas en el panel](#transparencia-de-las-reglas-en-el-panel).

## Cómo se arma el panel

```
Fact_solicitud_de_pedido ─┐
Fact_ordenes_de_compra ───┤
Fact_entrada_de_mercancia_factura_conformada ─┤→ staging → Fact_bitacora_documental
Fact_stg_solped_oc_fc_em_fp_pe ───────────────┘              │
                                                              ▼
                                             'Notificaciones gestion' (calculada)
                                                              │
                                                              ▼
                                              [_Medidas.Notif gestion html]
                                                              │
                                                              ▼
                                          visual HTML (Centro de notificaciones)
```

Todo el contenido sale de `Fact_bitacora_documental`, una tabla **import**. La
tabla de notificaciones es **calculada**: se reconstruye en cada refresh y los
días se congelan a la fecha del refresh (`DateTime.LocalNow()`), que el reporte
muestra como «Actualizado — …» (`_Medidas[Texto actualizado]`).

El visual pinta **todas** las filas, sin tope ni paginación; el contenedor
tiene scroll propio. No existe un límite de tarjetas en el cálculo.

## Cómo funcionan las etapas ODC y EM (notas de entrada)

### Terminología

| Término | En el tablero | En SAP |
|---|---|---|
| ODC / OC | Orden de compra (`Tipo de documento = "Orden de compra"`) | Orden de compra |
| Nota de entrada / EM | Entrada de mercancía (`Tipo de documento = "Entrada de mercancía"`) | Entrada de mercancía |
| FC | Factura conformada | Entrada de mercancía sin OC |

«Nota de entrada» y «entrada de mercancía» son el mismo documento. El tablero
usa «nota de entrada» en el tooltip de la OC y «entrada de mercancía» como
nombre de la etapa.

### Orden de compra (ODC)

**Origen.** N.4.1 (OC + SOLPED + proveedor + clasificación de artículo) →
`Fact_ordenes_de_compra`. En la carga solo se conservan las OC con
`Cancelado = "N"`.

**Staging (`stg_orden_de_compra`).**

- Solo líneas abiertas: `Status de la línea = "O"`. Una línea totalmente
  recibida deja de aparecer en la bitácora.
- `Cantidad` = `Cantidad abierta restante`: el saldo por recibir, no la
  cantidad pedida.
- `Valor total` = `Cantidad abierta restante × Precio`: el valor **pendiente**.
  Por eso el consumo de una OC en el tablero es lo que falta por recibir, no
  lo comprado.
- `% entrega` = indicador `Indic.:% Entrega` de SAP (entregado). La medida
  `% pendiente` (3.8) es su complemento: `1 − % entrega`.
- `Días en la etapa` = días desde la **última nota de entrada** de la línea si
  `% entrega > 0`; si no, desde la creación de la OC (3.1 / 3.2).
- La última EM se busca en N.10.1 completo por `OC + artículo + precio
  redondeado`, sin importar si esa entrada ya está facturada.
- Contexto adicional: `Fecha entrega OC`, `Días para entrega proveedor`,
  `Contrato marco`, `Tipo de OC`.

**Qué alimenta.**

- Notificación «OC más cara que su SOLPED»: compara `Total Líneas OC` contra
  `Total Lineas Solped` en `Fact_ordenes_de_compra` (todas las no canceladas,
  no solo las abiertas).
- Tabla de Detalle documental: una fila por línea abierta, con el tooltip de
  recepción (`% entrega`, última nota de entrada, fechas).
- Notificación «OC sin nota de entrada» (3.9): OC abiertas con más de 30
  días sin una nueva nota de entrada. Se agrupa por OC y toma el **mínimo** de
  `Días en la etapa` entre sus líneas, es decir, los días desde el último
  movimiento de la OC. El detalle distingue «Sin recepción» (ninguna entrada,
  días desde la creación) de «Recepción parcial» (días desde la última
  entrada).

### Entrada de mercancía / nota de entrada

**Origen.** N.10.1 (total de entradas de mercancía) →
`Fact_entrada_de_mercancia_factura_conformada`.

**Filtro duro de carga.** Se descartan las EM cuyo `Código del cálculo del
costo 3` no exista en `Dim_subseco`: el cruce es `LeftOuter` y luego se filtra
`Id subseco <> null`. Una EM sin subseco reconocido **no llega al modelo**.

**Dos ramas** (`stg_entrada_de_mercancia_factura_conformada`):

| Rama | Condición | Tipo | Orden | Estado |
|---|---|---|---|---|
| Sin OC | `Orden de Compra` vacía | Factura conformada | 3 | Recibido sin OC |
| Con OC abierta | `Status de documento = "O"` y `Clase de documento de destino = -1` | Entrada de mercancía | 4 | Pendiente por facturar |

- `N° documento` = número de la entrada de mercancía.
- `Días en la etapa` = días desde la `Fecha de contabilización`.
- La EM con OC permanece en esta rama mientras no tenga documento destino;
  cuando se factura pasa a verse como **factura de proveedor** (N.22.2).
- Las conformadas son el caso «gasto recibido sin SOLPED ni OC».

**Qué alimenta.**

- Notificación «Entrada sin factura de proveedor»: EM con más de 7 días desde
  la contabilización.
- Notificación «Factura conformada»: todas las conformadas; el detalle separa
  las de más de 7 días («sin facturar») del resto («registrada»).
- Tooltip de la OC: fecha y días de la última nota de entrada.

### Cómo se unen en la bitácora

`Fact_bitacora_documental` es un `Table.Combine` de los cuatro staging
(SOLPED, OC, EM/FC, FP/Pago). Cada fila es una línea de documento con
`Tipo de documento` y `Orden etapa`; las columnas que no aplican a una etapa
quedan nulas (por eso `% entrega` solo tiene valor en OC).

- `Cantidad pendiente` → `Cantidad`; `Valor` → `Valor total`.
- `Reembolsable` se resuelve por documento con `List.Min` entre líneas, según
  el tipo: SOLPED → N.1, OC → N.4.1, EM/FC → N.10.1; si falta, hereda de la OC
  o de la SOLPED; si no hay dato, queda en 2 (No reembolsable).

### Días por etapa

| Etapa | Se cuenta desde |
|---|---|
| SOLPED | creación de la solicitud |
| Orden de compra | última nota de entrada de la línea (si hay recepción); si no, creación de la OC |
| Factura conformada | contabilización de la EM |
| Entrada de mercancía | contabilización de la EM |
| Factura de proveedor | creación de la factura |
| Pago efectuado | fecha del pago |

### Límites de esta vista

- La bitácora es de **documentos abiertos**: líneas de OC cerradas y EM ya
  facturadas no aparecen.
- Es una foto del refresh (import, refresco diario): los días y los documentos
  nuevos dependen del último corte.
- Las notificaciones se calculan **después** de estos filtros, así que un
  registro ausente en la bitácora nunca llega al panel.

## Reglas de cada grupo de notificación

| Orden | Grupo | Regla | Ubicación |
|---|---|---|---|
| 1 | SOLPED sin OC | `Tipo = "SOLPED"` y `Días > 10` | `Notificaciones gestion.tmdl` |
| 2 | SOLPED sobre/sin presupuesto | estado presupuestal de la categoría | `Notificaciones gestion.tmdl` |
| 3 | OC más cara que su SOLPED | `Total OC − Total SOLPED > 0` | `Notificaciones gestion.tmdl` |
| 4 | OC sin nota de entrada | `Tipo = "Orden de compra"` y `MIN(Días) > 30` por OC | `Notificaciones gestion.tmdl` |
| 5 | Factura conformada | todas las conformadas | `Notificaciones gestion.tmdl` |
| 6 | Entrada sin factura | `Tipo = "EM"` y `Días > 7` | `Notificaciones gestion.tmdl` |
| 7 | Factura por vencer/vencida | `plazo − días ≤ 7` y plazo no vacío | `Notificaciones gestion.tmdl` |

El número de orden se usa también en `Notif gestion html` (distintivo y prefijo
de cada tarjeta): si se agrega o reordena un grupo, hay que actualizar los dos
lugares.

## Reglas que ocultan registros por etapa

No todas las etapas se comportan igual. SOLPED y OC sin nota de entrada usan
umbrales definidos por el equipo; las demás usan ventanas de negocio o filtros
de carga.

| Etapa | Regla | Tipo | Qué deja fuera |
|---|---|---|---|
| SOLPED | `Días > 10` | Umbral arbitrario | Solicitudes de 10 días o menos |
| OC | `Total OC − Total SOLPED > 0` | Condición de la alerta | OCs sin sobrecosto |
| OC | `MIN(Días en la etapa) > 30` por OC | Umbral por validar con Ingeniería | OC con alguna nota de entrada en los últimos 30 días |
| EM / nota de entrada | `Días > 7` | Umbral semántico | Entradas de la última semana |
| EM / nota de entrada | Código de costo sin cruce con `Dim_subseco` | Filtro duro de carga | La EM no llega al modelo |
| Factura conformada | Sin filtro de días | — | Ninguna |
| Factura de proveedor | `plazo − días ≤ 7` y plazo no vacío | Ventana + filtro duro | Facturas que vencen después de 7 días y facturas sin condiciones de pago |
| Pago efectuado | Excluido del universo de notificaciones | Por diseño | Los pagos no alertan |
| Todas | `Proyecto IN VALUES(Dim_proyecto...)` | Filtro de contexto | Documentos sin código de proyecto válido |

### Lectura

- **Umbral arbitrario:** solo SOLPED. El valor no representa una regla de
  negocio y no está documentado.
- **Ventanas semánticas:** EM y facturas de proveedor. Los 7 días son parte de
  la definición de la alerta.
- **Filtros duros:** EM sin subseco y factura sin condiciones de pago. Aquí sí
  se pierden registros antes de cualquier umbral.
- **Umbral de OC (3.9):** 30 días sin nueva nota de entrada, propuesto como
  punto de partida y pendiente de validar con Ingeniería. Las OC de servicios
  podrían no registrar nota de entrada en SAP y quedar siempre en la alerta.

### Nota sobre la factura de proveedor

El plazo se obtiene concatenando los dígitos del código de condiciones de pago
(`Notificaciones gestion.tmdl`). Si el código no trae dígitos, la factura no se
puede ubicar en la ventana de vencimiento y no se lista.

## Transparencia de las reglas en el panel

El origen del issue fue que la regla de cada grupo no era visible: con «SOLPED
sin OC» se asumía que el panel mostraba todas las SOLPED abiertas. Desde la 3.9,
`Notificaciones gestion` tiene una columna `Regla` (texto por `Orden`) y
`Notif gestion html` la muestra bajo el encabezado cuando el filtro «Tipo de
notificación» deja un solo grupo (`SELECTEDVALUE`). Con «Todas» no se muestra.

| Orden | Texto visible |
|---|---|
| 1 | SOLPED con más de 10 días sin orden de compra |
| 2 | SOLPED cuya línea REE está sin presupuesto o sobrepresupuestada |
| 3 | Órdenes de compra cuyo valor supera el de su SOLPED |
| 4 | Órdenes de compra abiertas con más de 30 días sin nota de entrada (desde la creación o la última entrada) |
| 5 | Todas las facturas conformadas: gasto recibido sin SOLPED ni OC |
| 6 | Notas de entrada con más de 7 días sin factura de proveedor |
| 7 | Facturas vencidas o que vencen en 7 días o menos, según su condición de pago |

Si cambia un umbral en el cálculo, hay que actualizar también su texto en la
columna `Regla`.

## Revisión de las otras dos categorías del issue

- **Facturas por vencer o vencidas.** El filtro es una ventana de negocio, no
  un umbral arbitrario. El hueco real: si `Condiciones de pago` viene vacía o
  sin dígitos, la factura no se lista porque el plazo no se puede calcular.
- **Entradas sin factura de proveedor.** Además del umbral de 7 días, la carga
  descarta las EM sin subseco reconocido. Ese filtro ocurre antes de cualquier
  notificación.

## Causas alternativas (a descartar con datos)

| Hipótesis | Cómo se manifiesta | Cómo se descarta |
|---|---|---|
| Modelo sin refrescar | El documento se creó después del último refresh y no existe en la bitácora | Comparar fecha de creación con «Actualizado — …» |
| Filtro de reembolsables | El filtro está activo por defecto y selecciona un solo valor | Revisar `Reembolsable` del documento en la tabla calculada |
| Filtros de origen | Status, cancelación o clase de documento de destino distintos | Consultar la tabla cruda correspondiente |
| Subseco sin cruce (EM) | La EM no existe en la bitácora | Consultar N.10.1 y `Dim_subseco` |
| Plazo no parseable (FP) | La factura no aparece en la ventana de vencimiento | Revisar `Condiciones de pago` |

## Cómo verificarlo

Conteo de impacto del umbral de SOLPED:

```dax
EVALUATE
VAR _docs =
    ADDCOLUMNS (
        SUMMARIZE (
            FILTER ( ALL ( Fact_bitacora_documental ), Fact_bitacora_documental[Tipo de documento] = "SOLPED" ),
            Fact_bitacora_documental[N° documento],
            Fact_bitacora_documental[Proyecto]
        ),
        "@dias", CALCULATE ( MAX ( Fact_bitacora_documental[Días en la etapa] ) )
    )
RETURN
ROW (
    "SOLPED abiertas (docs)",   COUNTROWS ( _docs ),
    "Listadas hoy (> 10 días)", COUNTROWS ( FILTER ( _docs, [@dias] > 10 ) ),
    "Ocultas por el umbral",    COUNTROWS ( FILTER ( _docs, NOT ( [@dias] > 10 ) ) ),
    "Caracteres HTML",          LEN ( [Notif gestion html] ),
    "Tarjetas",                 [Notif gestion cantidad]
)
```

Listado de las ocultas:

```dax
EVALUATE
VAR _docs =
    ADDCOLUMNS (
        SUMMARIZE (
            FILTER ( ALL ( Fact_bitacora_documental ), Fact_bitacora_documental[Tipo de documento] = "SOLPED" ),
            Fact_bitacora_documental[N° documento],
            Fact_bitacora_documental[Proyecto],
            Fact_bitacora_documental[Reembolsable],
            Fact_bitacora_documental[Fecha documento]
        ),
        "@dias", CALCULATE ( MAX ( Fact_bitacora_documental[Días en la etapa] ) )
    )
RETURN
FILTER ( _docs, NOT ( [@dias] > 10 ) )
```

Auditoría de EM y facturas de proveedor:

```dax
EVALUATE
FILTER (
    ADDCOLUMNS (
        SUMMARIZE (
            Fact_bitacora_documental,
            Fact_bitacora_documental[Tipo de documento],
            Fact_bitacora_documental[N° documento],
            Fact_bitacora_documental[Proyecto]
        ),
        "@dias", CALCULATE ( MAX ( Fact_bitacora_documental[Días en la etapa] ) ),
        "@cond", CALCULATE ( MAX ( Fact_bitacora_documental[Condiciones de pago] ) )
    ),
    Fact_bitacora_documental[Tipo de documento] IN { "Factura de proveedor", "Entrada de mercancía" }
)
```

## Referencias

- `SemanticModel/definition/tables/Notificaciones gestion.tmdl`
- `SemanticModel/definition/tables/Fact_bitacora_documental.tmdl`
- `SemanticModel/definition/tables/Fact_ordenes_de_compra.tmdl`
- `SemanticModel/definition/tables/Fact_entrada_de_mercancia_factura_conformada.tmdl`
- `SemanticModel/definition/tables/_Medidas.tmdl` (`Notif gestion html`, tooltip de Detalle documental)
- `SemanticModel/definition/expressions.tmdl` (`stg_solicitud_de_pedido`, `stg_orden_de_compra`, `stg_entrada_de_mercancia_factura_conformada`)
- `Report/definition/pages/979dc580a20201544be3` (Centro de notificaciones)
