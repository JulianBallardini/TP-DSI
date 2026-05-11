# Tabla - Preguntas

## Descripción

Tabla de especificación de campos correspondiente al caso de uso **CU026 - Completar Cuestionario**.

| Control | Tipo control | Tipo de dato | Longitud | Nulidad | Valor por defecto | Máscara | Editable | Tabulación | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| Opción respuesta | Radio Button | Booleano | – | NO | Desmarcado | – | SI | 1 | Al seleccionar una, se desmarcan las otras del mismo bloque. |
| Barra de Progreso | Progress Bar | Entero | – | NO | 0 | – | No | – | – |
| Botón Cancelar | Button | – | – | – | – | – | – | 2 | Al cancelar el cuestionario el sistema guarda el progreso. |
| Botón Siguiente/Finalizar | Button | – | – | – | – | – | – | 3 | Permite avanzar al siguiente bloque/finalizar el cuestionario. Al seleccionarlo el sistema evalúa si respondió todas las preguntas del bloque. |