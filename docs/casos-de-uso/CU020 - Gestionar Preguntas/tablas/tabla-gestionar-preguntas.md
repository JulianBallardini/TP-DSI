# Tabla - Gestionar Preguntas

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU020 - Gestionar Preguntas**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Competencia | Drop-down list | Cadena de caracteres | 50 | SI | NO | NO | SI | 1 | Lista para filtrar por competencia |
| Nombre de pregunta | Text | Cadena de caracteres | 50 | SI | NO | NO | SI | 2 | Entrada de texto para filtrar por el nombre de la pregunta |
| Factor | Drop-down list | Cadena de caracteres | 50 | SI | NO | NO | SI | 3 | Lista para filtrar por factor |
| Buscar | Button | – | – | – | – | – | – | 4 | Al presionarlo el sistema presenta la lista de las preguntas que coinciden con los filtros ingresados |
| Eliminar | Button | – | – | – | – | – | – | 5 | Al presionarlo, el sistema invoca el CU023 |
| Modificar | Button | – | – | – | – | – | – | 6 | Al accionarlo, el sistema invoca el CU022 |
| Nuevo | Button | – | – | – | – | – | – | 7 | Al presionarlo el sistema invoca al CU021 |