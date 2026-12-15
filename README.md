# Análisis de Ventas TECNOMAX · Power BI

Dashboard de ventas de **TECNOMAX**, una cadena ficticia de tiendas de tecnología con **8 sucursales en el noreste de México** (Nuevo León, Tamaulipas y Coahuila). Cubre de **2021 a 2023** y sus cifras están en pesos mexicanos (MXN).

La pregunta de negocio es **¿por qué cerró la sucursal Torreón?** Además, el reporte resume el desempeño de toda la cadena, de sus clientes y de sus vendedores.

![Resumen ejecutivo](docs/img/01-resumen-ejecutivo.jpg)

## Hallazgos principales

| Indicador | Valor |
|---|---|
| Ventas totales 2021–2023 | **21.01 mill. MXN** |
| Tickets | 2,316 |
| Ticket promedio | 9,071 MXN |
| Ventas por año | 2021: 7.62 mill. · 2022: 5.71 mill. (−25 %) · 2023: 7.68 mill. (+34.6 %) |

- **2022 fue el año débil de la cadena** y 2023 lo recuperó. La caída más fuerte fue la de San Nicolás de los Garza, que pasó de 2.01 mill. a 0.67 mill.
- **Monterrey Centro concentra un tercio de las ventas** (32 %).
- **Las ventas se concentran a fin de año.** Noviembre y diciembre son los picos de los tres años.
- **Los clientes de nivel Plata generan la mayor parte de los ingresos** todos los años.

### Caso Torreón

![Caso Torreón](docs/img/02-caso-torreon.jpg)

- **Torreón no cerró por una caída de ventas.** Vendió 0.24 mill. en 2021 y 0.32 mill. en 2022 (+32.7 %).
- **Tuvo una pausa de tres meses:** no registró ventas de agosto a octubre de 2022, volvió en noviembre y su última venta fue el 31/12/2022. No tiene ventas en 2023.
- **La rotación de vendedores no lo explica por sí sola.** Torreón operó con 2 a 4 vendedores. Monclova también perdió a casi toda su plantilla (de 5 vendedores a 1) y aun así pasó de 0.09 mill. en 2021 a 1.03 mill. en 2023.
- **La plantilla asignada no refleja toda la fuerza de venta:** 29 de los 57 vendedores con ventas registradas venden en más de una sucursal.
- **Pendiente de calidad de datos:** dos vendedores de Torreón siguen marcados como activos después del cierre.

### Clientes y vendedores

![Clientes y vendedores](docs/img/03-clientes-y-vendedores.jpg)

## Calidad de datos: qué se corrigió

Antes de analizar, revisé los datos de origen y encontré problemas que cambiaban los resultados:

| Problema | Efecto | Solución |
|---|---|---|
| 34 líneas de 2021 venían copiadas en el archivo de 2022 | +1.64 mill. inflados en 2022 | Se quitan duplicados por `Ticket ID` + `Linea de Venta ID` |
| La corrección original de sucursal reasignaba 434 líneas que ya tenían una sucursal válida | Monclova 2023 aparecía en 0 en vez de 1.03 mill. | Solo se corrigen las líneas con sucursal vacía o inexistente (por ejemplo, ID 31), usando la sucursal del vendedor |
| 100 líneas con `Cliente ID` vacío, `#REF!` o inexistente | 0.53 mill. sin nivel de cuenta | Se etiquetan como "Cliente no registrado" en lugar de "(En blanco)" |
| 25 líneas en las que el precio total no es igual a cantidad × precio unitario, y 41 con precios por debajo del 10 % del precio de lista | Posibles errores de captura | Documentado; no se modificó |

Además:

- La **fecha/hora automática** está desactivada y `Calendario` está marcada como tabla de fechas, con las columnas `Año` y `Año-Mes`.
- Las tablas de dimensiones, que antes venían de Google Sheets, y los tickets, que apuntaban a una carpeta local de otra persona, ahora se leen desde `data/` mediante el parámetro `RutaDatos`.

## Modelo de datos

Es un modelo estrella. La tabla de hechos es `Tickets` y se relaciona con las dimensiones `Calendario`, `Sucursales`, `Vendedores`, `Clientes` y `Productos`; `Productos` a su vez se relaciona con `Categorías de productos`.

La venta se mide **con el descuento por nivel de cuenta** del cliente: Plata 3 %, Oro 8 % y Platino 12 %.

Las 16 medidas DAX están documentadas, con su fórmula y su propósito, en [`docs/DAX_measures.md`](docs/DAX_measures.md). Se agrupan así:

- **Ventas:** año anterior, variación anual, participación por sucursal y meses sin ventas.
- **Clientes:** clientes con compra y ventas sin cliente registrado.
- **Vendedores:** plantilla activa al cierre del periodo y salidas, usando `TREATAS` porque `Vendedores` no tiene relación directa con `Sucursales`.

## Estructura del repositorio

```
├── Análisis de Ventas TECNOMAX.pbip              # Abre el proyecto en Power BI Desktop
├── Análisis de Ventas TECNOMAX.Report/           # Páginas y visuales (formato PBIR)
├── Análisis de Ventas TECNOMAX.SemanticModel/    # Modelo, Power Query y DAX (formato TMDL)
├── data/                                         # base-de-datos.xlsx y tickets_2021–2023.xlsx
└── docs/
    ├── DAX_measures.md
    └── img/
```

El proyecto se guarda como **Power BI Project (.pbip)**: el modelo y el reporte son archivos de texto, así que cada cambio en una medida o un visual se puede revisar en Git.

## Cómo abrirlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/jsescobar2707/powerbi-tecnomax-sales-dashboard.git
   ```
2. Abre `Análisis de Ventas TECNOMAX.pbip` con Power BI Desktop.
3. Si clonaste el repositorio en otra ruta, ve a **Transformar datos → Administrar parámetros** y cambia `RutaDatos` por la ruta de tu carpeta `data\`. Debe terminar en `\`.
4. Pulsa **Actualizar**.

## Herramientas

Power BI Desktop · Power Query (M) · DAX · Python (pandas), para validar las cifras después de la limpieza · Git

## Créditos

Los datos provienen del curso de Power BI de **Platzi**, que completé con certificación. La limpieza, el modelo, las medidas, el diseño del reporte y el análisis del caso Torreón son trabajo propio.

## Licencia

[MIT](LICENSE) © 2026 Jordan Escobar
