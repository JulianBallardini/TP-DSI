# Tabla - Gestionar Puestos

## Descripción

Esta tabla corresponde a la pantalla de búsqueda y gestión de puestos del caso de uso **CU008 - Gestionar Puestos**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Código | Text | Cadena de caracteres | 50 | SI | NO | NO | SI | 1 | Código para filtrar puestos de trabajo |
| Puesto | Text | Cadena de caracteres | 50 | SI | NO | NO | SI | 2 | Entrada de texto para filtrar el nombre del puesto |
| Empresa | Drop-down list | Cadena de caracteres | 50 | SI | NO | NO | SI | 3 | Entrada de texto para filtrar la empresa del puesto |
| Buscar | Button | - | - | - | - | - | - | 4 | Al presionarlo se buscan los puestos de trabajo que coincidan con los filtros |
| Checkbox | Checkbox | Boolean | - | SI | False (desmarcado) | NO | SI | 5 | Selecciona un puesto de trabajo de los resultados |
| Eliminar | Button | - | - | - | - | - | - | 6 | Al haber seleccionado un puesto, invoca al CU011 |
| Modificar | Button | - | - | - | - | - | - | 7 | Luego de seleccionar un puesto, invoca al CU010 |
| Nuevo | Button | - | - | - | - | - | - | 8 | El sistema invoca el CU009 |