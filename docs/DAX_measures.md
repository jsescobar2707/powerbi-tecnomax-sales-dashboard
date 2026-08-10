# Medidas DAX — Análisis de Ventas TECNOMAX

Documentación de las principales medidas DAX utilizadas en el modelo de datos del dashboard.

## Conteo de productos
Cuenta el número de productos distintos vendidos.

```dax
Conteo de productos = DISTINCTCOUNT(Tickets[Producto ID])
```

## Ticket promedio
Calcula el valor promedio de venta por ticket, considerando el descuento aplicado por nivel de cuenta.

```dax
Ticket promedio = AVERAGE(Tickets[Total de ticket con descuento por nivel de cuenta])
```

## Total con descuento mismo mes del año anterior
Medida de time intelligence que compara el total de ventas (con descuento) del mes actual contra el mismo mes del año anterior, usando `SAMEPERIODLASTYEAR`. Permite construir comparativas interanuales dentro del dashboard sin duplicar columnas.

```dax
Total con descuento mismo mes del año anterior = 
CALCULATE(
    SUM([Total de ticket con descuento por nivel de cuenta]),
    SAMEPERIODLASTYEAR(Calendario[Date])
)
```
