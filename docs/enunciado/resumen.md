# Resumen Funcional

## Descripción General

El presente trabajo práctico consiste en el análisis, diseño e implementación de un sistema de gestión de evaluaciones de perfiles laborales para la consultora ficticia **“Capit@l Humano”**, especializada en selección de recursos humanos orientados al mercado TIC.

La aplicación tiene como objetivo automatizar parte del proceso de evaluación técnica y actitudinal de candidatos para distintos puestos laborales solicitados por empresas clientes.

El sistema permitirá administrar competencias, factores, preguntas y cuestionarios, además de generar reportes comparativos y rankings de candidatos según su desempeño.

---

## Objetivo del Sistema

Desarrollar una plataforma que permita:

- Gestionar evaluaciones de candidatos.
- Administrar competencias técnicas y actitudinales.
- Configurar preguntas y opciones de respuesta.
- Asociar competencias requeridas a distintos puestos laborales.
- Permitir a los candidatos completar cuestionarios online.
- Generar reportes comparativos y órdenes de mérito.
- Importar y exportar información desde otros sistemas.

El proyecto contempla etapas de análisis, diseño orientado a objetos e implementación parcial del sistema. 

---

## Problemática

La consultora “Capit@l Humano” realiza procesos de selección de personal para empresas del sector tecnológico.

Actualmente, parte de las evaluaciones se realizan manualmente, lo que dificulta:

- La administración de cuestionarios.
- La evaluación homogénea de candidatos.
- La generación de reportes comparativos.
- El seguimiento de resultados.
- La reutilización de preguntas y competencias.

Para solucionar esto, se plantea el desarrollo de un sistema que permita informatizar las evaluaciones y agilizar el proceso de selección.

---

## Funcionalidades Principales

El sistema contará con las siguientes funcionalidades:

### Autenticación
- Inicio de sesión para consultores.
- Acceso de candidatos a cuestionarios mediante credenciales.

### Gestión de Datos
- Gestión de competencias.
- Gestión de factores.
- Gestión de preguntas.
- Gestión de opciones de respuesta.
- Gestión de puestos o funciones.

### Evaluaciones
- Asociación de candidatos a puestos.
- Generación de cuestionarios.
- Resolución de cuestionarios por bloques.
- Persistencia de progreso parcial.

### Integración
- Importación de candidatos desde un sistema externo.
- Exportación de resultados en formato CSV.

### Reportes
- Reporte comparativo entre perfil requerido y perfil obtenido.
- Orden de mérito de candidatos por puesto.

### Inteligencia Artificial
- Generación asistida de preguntas mediante IA.
- Generación asistida de puestos mediante IA.

---

## Actores del Sistema

### Consultor
Usuario encargado de:
- Administrar datos del sistema.
- Configurar evaluaciones.
- Gestionar candidatos.
- Generar reportes.

### Candidato
Usuario que:
- Accede al cuestionario.
- Completa evaluaciones asignadas.
- Puede continuar cuestionarios parcialmente respondidos.

---

## Modelo de Evaluación

Las evaluaciones se estructuran jerárquicamente de la siguiente manera:

```text
Competencia
└── Factor
    └── Preguntas
        └── Opciones de respuesta
```

Cada puesto laboral posee:
- Competencias requeridas.
- Puntajes mínimos esperados.
- Ponderaciones por competencia.

El sistema genera cuestionarios tomando preguntas aleatorias de cada factor asociado a las competencias requeridas.

---

## Casos de Uso Relevantes

Entre los principales casos de uso del sistema se encuentran:

- CU001 - Autenticar Usuario
- CU006 - Importar Candidatos
- CU007 - Exportar Resultados
- CU008 - Gestionar Puestos
- CU009 - Dar de Alta Puesto
- CU020 - Gestionar Preguntas
- CU021 - Dar de Alta Pregunta
- CU025 - Evaluar Candidatos
- CU026 - Completar Cuestionario
- CU027 - Emitir Reporte Comparativo
- CU028 - Emitir Orden de Mérito

---

## Tecnologías y Metodología

El trabajo práctico se desarrolla utilizando:

- Metodología Orientada a Objetos.
- Diagramas UML.
- Base de datos relacional.
- Desarrollo incremental por etapas.

Las entregas contemplan:
- Diseño de entradas y salidas.
- Diagramas de clases.
- Diagramas de secuencia.
- Diagramas entidad-relación.
- Diagramas de despliegue.
- Implementación de casos de uso específicos.

