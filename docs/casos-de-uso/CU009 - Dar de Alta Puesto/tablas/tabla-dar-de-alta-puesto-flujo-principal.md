# Tabla - Dar de Alta Puesto

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU009 - Dar de Alta Puesto**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Código | Textbox | Alfanumérico | 20 | NO | – | NO | SI | 1 | Único en el sistema. Ingreso SIEMPRE en mayúsculas. |
| Nombre | Textbox | Cadena de caracteres | 100 | NO | – | NO | SI | 2 | Único en el sistema. Ingreso SIEMPRE en mayúsculas. |
| Empresa | Dropdown | Cadena de caracteres | – | NO | Seleccione su empresa | NO | SI | 3 | Valores provenientes del sistema de Gestión de Candidatos y CV |
| Descripción | Textarea | Cadena de caracteres | 500 | NO | – | NO | SI | 4 | Ingreso SIEMPRE en mayúsculas. |
| Competencia | Dropdown | Cadena de caracteres | – | NO | Seleccione una competencia | NO | SI | 5 | Lista de competencias. Cada competencia puede existir una sola vez por puesto. |
| Ponderación | Number input | Numérico | 2 | NO | – | NO | SI | 6 | Valores permitidos entre 0 y 10. |
| Botón Agregar | Button | – | – | – | – | – | – | 7 | Añade la competencia y ponderación a la grilla inferior. |
| Botón Cancelar | Button | – | – | – | – | – | – | 8 | Descarta los cambios y cierra la pantalla. |
| Botón Aceptar | Button | – | – | – | – | – | – | 9 | Valida todos los campos y guarda el puesto en el sistema. |