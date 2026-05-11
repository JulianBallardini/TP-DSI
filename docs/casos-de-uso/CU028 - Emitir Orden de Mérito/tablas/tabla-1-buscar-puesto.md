# Tabla - Buscar Puesto

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU028 - Emitir Orden de Mérito**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Código | Textbox | Alfanumérico | 20 | SI | – | NO | SI | 1 | Filtro opcional. Ingreso en mayúsculas. |
| Puesto | Textbox | Cadena de caracteres | 100 | SI | – | NO | SI | 2 | Filtro opcional. Ingreso en mayúsculas. |
| Empresa | Dropdown | Cadena de caracteres | – | SI | Seleccionar empresa | NO | SI | 3 | Filtro opcional. |
| Botón Buscar | Button | – | – | – | – | – | – | 4 | Ejecuta la búsqueda |
| Botón Cancelar | Button | – | – | – | – | – | – | 5 | Limpia los filtros |
| Grilla puestos | Grid | – | – | – | – | – | – | 6 | Muestra resultados de la búsqueda. |
| Botón Emitir orden | Button | – | – | – | – | – | – | 7 | Ubicado en la columna “Acciones” de cada fila. Lleva al paso 6 del flujo principal. |