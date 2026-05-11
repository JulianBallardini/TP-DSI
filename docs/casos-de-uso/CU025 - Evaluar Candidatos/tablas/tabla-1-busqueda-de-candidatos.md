# Tabla - Búsqueda de Candidatos

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU025 - Evaluar Candidatos**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Apellido | Textbox | Cadena de caracteres | 100 | SI | NO | NO | SI | 1 | – |
| Nombre | Textbox | Cadena de caracteres | 100 | SI | NO | NO | SI | 2 | – |
| Nro. Candidato | Textbox | Numérico | 10 | SI | NO | NO | SI | 3 | – |
| Checkbox | Checkbox | Boolean | – | SI | False (desmarcado) | NO | SI | 4 | Determina si el empleado se agrega o no como candidato |
| Cancelar | Button | – | – | – | – | – | – | 5 | Finaliza el caso de uso |
| Agregar | Button | – | – | – | – | – | – | 6 | Agrega a los candidatos con las checkbox en true a una lista que muestra luego |