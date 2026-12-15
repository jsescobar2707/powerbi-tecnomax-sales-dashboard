# Medidas DAX — Análisis de Ventas TECNOMAX

Documentación de las medidas y columnas calculadas del modelo semántico (`Análisis de Ventas TECNOMAX.SemanticModel`).
Todas las medidas viven en la tabla `Tickets` y están agrupadas en carpetas de visualización: **Ventas**, **Clientes** y **Vendedores**.

> El importe de venta siempre es el total **con descuento por nivel de cuenta** del cliente (Plata 3 %, Oro 8 %, Platino 12 %). Moneda: MXN.

---

## Ventas

### Ventas
Medida base del reporte. Todas las demás medidas de importe parten de ella.

```dax
Ventas = SUM(Tickets[Total de ticket con descuento por nivel de cuenta])
```

### Conteo de tickets
Número de tickets distintos (una venta puede tener varias líneas).

```dax
Conteo de tickets = DISTINCTCOUNT(Tickets[Ticket ID])
```

### Ticket promedio
Importe medio por ticket. Se calcula como ventas entre tickets, no como promedio de líneas, para que siga siendo correcto si un ticket tiene varias líneas.

```dax
Ticket promedio = DIVIDE([Ventas], [Conteo de tickets])
```

### Ventas año anterior
Ventas del mismo periodo del año previo. Requiere que `Calendario` esté marcada como tabla de fechas.

```dax
Ventas año anterior = CALCULATE([Ventas], SAMEPERIODLASTYEAR(Calendario[Date]))
```

### Variación % vs año anterior
Crecimiento frente al mismo periodo del año previo. Tiene sentido cuando el contexto es un año (o meses) concretos.

```dax
Variación % vs año anterior = DIVIDE([Ventas] - [Ventas año anterior], [Ventas año anterior])
```

### Variación % anual
Variante pensada para tarjetas y tablas: si no hay un año filtrado, toma el último año disponible (2023 frente a 2022) en lugar de comparar todo el periodo.

```dax
Variación % anual =
VAR anio = MAX(Calendario[Año])
RETURN CALCULATE([Variación % vs año anterior], Calendario[Año] = anio)
```

### % participación sucursal
Peso de cada sucursal sobre el total de ventas, respetando los demás filtros (año, categoría).

```dax
% participación sucursal = DIVIDE([Ventas], CALCULATE([Ventas], ALL(Sucursales)))
```

### Meses sin ventas
Meses del periodo filtrado en los que no hubo ventas. Se usa en el caso Torreón (agosto–octubre de 2022).

```dax
Meses sin ventas = COUNTROWS(FILTER(VALUES(Calendario[Año-Mes]), ISBLANK([Ventas])))
```

### Última venta
Fecha de la última venta registrada en el contexto.

```dax
Última venta = MAX(Tickets[Fecha Venta])
```

### Conteo de productos

```dax
Conteo de productos = DISTINCTCOUNT(Tickets[Producto ID])
```

### Total con descuento mismo mes del año anterior
Medida original del curso. Hoy equivale a `Ventas año anterior` y se conserva solo por compatibilidad.

```dax
Total con descuento mismo mes del año anterior =
CALCULATE(
    SUM([Total de ticket con descuento por nivel de cuenta]),
    SAMEPERIODLASTYEAR(Calendario[Date])
)
```

---

## Clientes

### Clientes con compra

```dax
Clientes con compra = DISTINCTCOUNT(Tickets[Cliente ID])
```

### Ventas cliente no registrado
Ventas cuyo `Cliente ID` no existe en la tabla Clientes (o venía vacío o como `#REF!`). Sirve para dimensionar el problema de calidad de datos.

```dax
Ventas cliente no registrado =
CALCULATE([Ventas], Tickets[Nivel de cuenta (cliente)] = "Cliente no registrado")
```

---

## Vendedores

`Vendedores` no tiene relación directa con `Sucursales` ni con `Calendario`, por eso estas medidas usan `TREATAS` para aplicar el filtro de sucursal y leen las fechas del contexto con `MIN`/`MAX`. En el maestro, `FechaSalida = 9999-01-01` significa que el vendedor sigue activo.

### Conteo de vendedores
Vendedores que registraron al menos una venta en el contexto.

```dax
Conteo de vendedores = DISTINCTCOUNT(Tickets[Vendedor ID])
```

### Plantilla activa
Vendedores asignados a la sucursal y vigentes al cierre del periodo (contratados antes y sin salida hasta esa fecha).

```dax
Plantilla activa =
VAR fin = MAX(Calendario[Date])
RETURN
    CALCULATE(
        COUNTROWS(Vendedores),
        TREATAS(VALUES(Sucursales[SUCURSAL_ID]), Vendedores[SucursalID]),
        Vendedores[FechaContratacion] <= fin,
        Vendedores[FechaSalida] > fin
    )
```

### Vendedores que salieron
Salidas de vendedores con fecha dentro del periodo filtrado.

```dax
Vendedores que salieron =
VAR ini = MIN(Calendario[Date])
VAR fin = MAX(Calendario[Date])
RETURN
    CALCULATE(
        COUNTROWS(Vendedores),
        TREATAS(VALUES(Sucursales[SUCURSAL_ID]), Vendedores[SucursalID]),
        Vendedores[FechaSalida] >= ini,
        Vendedores[FechaSalida] <= fin
    ) + 0
```

---

## Columnas calculadas

| Tabla | Columna | Fórmula | Uso |
|---|---|---|---|
| Calendario | `Año` | `YEAR([Date])` | Segmentador y ejes por año (reemplaza la jerarquía automática de fechas, desactivada) |
| Calendario | `Año-Mes` | `FORMAT([Date], "yyyy-MM")` | Eje mensual; se ordena solo de forma alfabética |
| Tickets | `Descuento por nivel de cuenta` | `RELATED(Clientes[Descuento por nivel de cuenta])` | Descuento del cliente |
| Tickets | `Total de ticket con descuento por nivel de cuenta` | `[Precio Total] * (1 - [Descuento por nivel de cuenta])` | Base de `Ventas` |
| Tickets | `Nivel de cuenta (cliente)` | `COALESCE(RELATED(Clientes[Nivel de cuenta]), "Cliente no registrado")` | Etiqueta las ventas sin cliente válido |

## Limpieza en Power Query (tabla Tickets)

- **Duplicados:** se quitan las líneas repetidas por `Ticket ID` + `Linea de Venta ID` (34 líneas de 2021 venían copiadas en el archivo de 2022).
- **Cliente ID:** los valores `None` y `#REF!` se convierten en nulos.
- **Sucursal ID (Corrección):** si la sucursal del ticket es válida se conserva; si viene vacía o con un ID inexistente, se usa la sucursal asignada al vendedor.
- **Origen de datos:** el parámetro `RutaDatos` apunta a la carpeta `data/` del repositorio.
