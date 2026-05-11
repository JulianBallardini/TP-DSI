# Tabla - Reporte Orden de Mérito

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU028 - Emitir Orden de Mérito**.

| Sección | Campo | Tipo | Origen | Observaciones |
|---|---|---|---|---|
| Encabezado | Título | Texto fijo | Sistema | "Reporte: Orden de Mérito". |
| Encabezado | Fecha de evaluación | Fecha | Sistema | Fecha(s) de las evaluaciones seleccionadas. |
| Encabezado | Puesto | Texto | Selección previa | Nombre del puesto filtrado. |
| Encabezado | Código | Texto | Selección previa | Código del puesto filtrado. |
| Encabezado | Empresa | Texto | Selección previa | Empresa correspondiente al puesto. |
| Candidatos en Orden de Mérito | Tipo de documento | Texto | Datos del candidato | Tipo de documento del candidato. |
| Candidatos en Orden de Mérito | N° Documento | Numérico | Datos del candidato | Número de documento del candidato. |
| Candidatos en Orden de Mérito | Apellido | Texto | Datos del candidato | Apellido del candidato. |
| Candidatos en Orden de Mérito | Nombre | Texto | Datos del candidato | Nombre del candidato. |
| Candidatos en Orden de Mérito | Puntaje obtenido | Numérico | Sistema (Cálculo) | Puntaje obtenido por el candidato. Es mayor o igual al puntaje mínimo requerido. Ordenados de mayor a menor. |
| Candidatos en Orden de Mérito | Fecha Inicio | Fecha/Hora | Cuestionario | Fecha de inicio del cuestionario. |
| Candidatos en Orden de Mérito | Fecha de fin | Fecha/Hora | Cuestionario | Fecha de fin del cuestionario. |
| Candidatos en Orden de Mérito | Cantidad de accesos | Numérico | Cuestionario | Cantidad de accesos al cuestionario del candidato. |
| Candidatos que no alcanzaron el puntaje mínimo | Tipo de documento | Texto | Datos del candidato | Tipo de documento del candidato. |
| Candidatos que no alcanzaron el puntaje mínimo | N° Documento | Numérico | Datos del candidato | Número de documento del candidato. |
| Candidatos que no alcanzaron el puntaje mínimo | Apellido | Texto | Datos del candidato | Apellido del candidato. |
| Candidatos que no alcanzaron el puntaje mínimo | Nombre | Texto | Datos del candidato | Nombre del candidato. |
| Candidatos que no alcanzaron el puntaje mínimo | Puntaje obtenido | Numérico | Sistema (Cálculo) | Puntaje obtenido por el candidato. Es menor al puntaje mínimo requerido. |
| Candidatos que no alcanzaron el puntaje mínimo | Fecha Inicio | Fecha/Hora | Cuestionario | Fecha de inicio del cuestionario. |
| Candidatos que no alcanzaron el puntaje mínimo | Fecha de fin | Fecha/Hora | Cuestionario | Fecha de fin del cuestionario. |
| Candidatos que no alcanzaron el puntaje mínimo | Cantidad de accesos | Numérico | Cuestionario | Cantidad de accesos al cuestionario del candidato. |
| Otros candidatos | Tipo de documento | Texto | Datos del candidato | Tipo de documento del candidato. |
| Otros candidatos | N° Documento | Numérico | Datos del candidato | Número de documento del candidato. |
| Otros candidatos | Apellido | Texto | Datos del candidato | Apellido del candidato. |
| Otros candidatos | Nombre | Texto | Datos del candidato | Nombre del candidato. |
| Otros candidatos | Fecha Inicio | Fecha/Hora | Cuestionario | Fecha de inicio del cuestionario. |
| Otros candidatos | Último ingreso | Fecha/Hora | Cuestionario | Fecha de último ingreso al cuestionario. |
| Otros candidatos | Cantidad de accesos | Numérico | Cuestionario | Cantidad de accesos al cuestionario del candidato. |
| Botonera | Botón Imprimir | Acción | Sistema | Ejecuta la impresión del listado. |