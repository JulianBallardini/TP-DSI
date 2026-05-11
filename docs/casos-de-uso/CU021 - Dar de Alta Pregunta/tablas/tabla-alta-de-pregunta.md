# Tabla - Dar de Alta Pregunta

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU021 - Dar de Alta Pregunta**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Competencia | Drop-down list | Cadena de caracteres | 50 | NO | NO | NO | SI | 1 | Lista para seleccionar la competencia |
| Nombre de pregunta | Text | Cadena de caracteres | 50 | NO | NO | NO | SI | 2 | Entrada de texto para elegir el nombre de la pregunta |
| Factor | Drop-down list | Cadena de caracteres | 50 | NO | NO | NO | SI | 3 | Lista para seleccionar el factor |
| Descripción | Text | Cadena de caracteres | 150 | SI | NO | NO | SI | 4 | Descripción opcional de la pregunta |
| Pregunta | Text | Cadena de caracteres | 100 | NO | NO | NO | SI | 5 | Entrada para ingresar el enunciado de la pregunta |
| Respuesta | Drop-down list | Cadena de caracteres | 50 | NO | NO | NO | SI | 6 | Lista para seleccionar la respuesta |
| Generar con IA | Button | – | – | – | – | – | – | 7 | Al seleccionarlo el sistema invoca el CU033 |
| Cancelar | Button | – | – | – | – | – | – | 8 | Al accionarlo el CU termina |
| Aceptar | Button | – | – | – | – | – | – | 9 | Al presionarlo el sistema evalúa los campos, si son correctos guarda la pregunta, sino emite un mensaje al usuario |