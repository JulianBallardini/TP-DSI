# Mensajes Emergentes - CU009

## Descripción

Tabla de mensajes emergentes correspondiente al caso de uso **CU009 - Dar de Alta Puesto**.

| ID Mensaje | Tipo de mensaje | Escenario | Mensaje de error | Botones/Controles |
|---|---|---|---|---|
| MSG-09-01 | Confirmación (Éxito) | Flujo principal (Paso 3) | "El puesto [NombrePuesto] se ha creado correctamente. ¿Desea cargar otro?" | [SI]/[NO] |
| MSG-09-02 | Error (Validación) | Flujo alternativo 2.A | "Por favor, complete los siguientes campos obligatorios: [Detalle de campos omitidos]." | Ninguno (Se muestra como banner en la pantalla sin tapar campos ni botones) |
| MSG-09-03 | Error (Validación) | Flujo alternativo 2.B | "El código [Código ingresado] y el nombre [Nombre ingresado] ya se encuentran registrados en el sistema." | Ninguno (Se muestra como banner en la pantalla) |