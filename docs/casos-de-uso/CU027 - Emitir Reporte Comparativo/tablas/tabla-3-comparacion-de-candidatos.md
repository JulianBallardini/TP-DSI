# Tabla - Comparación de Candidatos

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU027 - Emitir Reporte Comparativo**.

| Sección | Campo | Tipo | Origen | Observaciones |
|---|---|---|---|---|
| Tabla | Emisión | Fecha | Sistema | El sistema lo registra automáticamente |
| Tabla | Emitido | Texto | BD | Quien solicitó el reporte |
| Tabla | Función | Texto | BD | – |
| Tabla | Empresa | Texto | BD | – |
| Tabla | Candidato | Texto | BD | – |
| Tabla | DNI | Decimal | BD | – |
| Tabla | Competencia | Texto | BD | – |
| Tabla | Requerido | Flotante | BD | Puntaje mínimo para ser aceptado |
| Tabla | Obtenido | Flotante | Calculado | Puntaje obtenido por el candidato |
| Tabla | Estado | Tilde o Cruz | Calculado | Tilde es aceptado, cruz es no aceptado |
| Tabla | Resultados | Flotante | Calculado | Suma de columnas |
| Gráfico | – | Decimal | Calculado | Es la representación gráfica (tipo radar) de la tabla |