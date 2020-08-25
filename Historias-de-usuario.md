# Historias de usuario

En esta sección se encuentra todo lo relacionado para la realización del proyecto de manera ágil utilizando un desglose de tareas usando historias de usuario, ademas del marco teórico y principios usados para su definición.

## Contenido
- [Introducción](#Introducción)
- [Heuristicas de historias de usuario](#Heuristicas-de-historias-de-usuario)
- [Definición de listo](#Definición-de-listo)
- [Definición de terminado](#Definición-de-terminado)
- [Lista de historias de usuario](#Lista-de-historias-de-usuario)

## Introducción

Con el fin de desarrollar la propuesta de valor bajo un enfoque ágil, el equipo se propone desglosar el trabajo en historias de usuario que expresen en un lenguaje sencillo y cercano al lenguaje de negocio de forma tal que solo describa lo que la propuesta de valor requiere para su consecución. 

## Heuristicas de historias de usuario
Como equipo de desarrollo que necesita garantizar la calidad del desarrollo y consientes que la calidad de este empieza desde la correcta definición de las historias de usuario. Por esta razón se propone el establecimiento de una serie de principios los cuales sirvan de guía al equipo para la correcta definición de las historias. 

### INVEST

El acrónimo INVEST ayuda a recordar un conjunto de criterios o lista de verificación ampliamente aceptados para evaluar la calidad de una historia de usuario. Si la historia no cumple con uno de estos criterios, es posible que el equipo desee volver a redactarla, o incluso considerar una reescritura (lo que a menudo se traduce en romper físicamente la tarjeta de la historia anterior y escribir una nueva).

Una buena historia de usuario debería ser:

"I" independiente (de todos los demás)
"N" Negotiable (no es un contrato específico para funciones)
"V" valuable (o agrega valor al negocio)
"E" estimable (en una buena aproximación)
"S" mall (para que encaje en una iteración)
"T" estable (en principio, incluso si aún no hay una prueba para ello)

### Regla de las 3 Cs

“Card (Tarjeta), conversación, confirmación”; esta fórmula (de Ron Jeffries) captura los componentes de una historia de usuario:

una "Card (Tarjeta)" (o, a menudo, una nota Post-It), una ficha física que da forma tangible y duradera a lo que de otro modo sería solo una abstracción:
una "Conversación" que tiene lugar en diferentes momentos y lugares durante un proyecto entre las diversas personas interesadas por una característica determinada de un producto de software: clientes, usuarios, desarrolladores, probadores; esta conversación es en gran parte verbal, pero la mayoría de las veces se complementa con documentación;
la “Confirmación”, finalmente, cuanto más formal mejor, de que se han alcanzado los objetivos en torno a los que giraba la conversación.

### Listas de validación

Como listas de validación consideramos la Definición de listo (_Definition of Ready_) y Definición de terminado (_Definition of Done) 

#### Definición de terminado

El equipo está de acuerdo y muestra de manera destacada en algún lugar de la sala del equipo, una lista de criterios que deben cumplirse antes de que un incremento de producto "a menudo una historia de usuario" se considere "terminado". El incumplimiento de estos criterios al final de un sprint normalmente implica que el trabajo no debe contarse para la velocidad de ese sprint.

la Definición de terminado proporciona una lista de verificación que guía de manera útil las actividades previas a la implementación: discusión, estimación, diseño
la Definición de Terminado limita el costo de la reelaboración una vez que una función ha sido aceptada como "terminada"
Tener un contrato explícito limita el riesgo de malentendidos y conflictos entre el equipo de desarrollo y el cliente o propietario del producto.

#### Definición de listo

Por analogía con la "Definición de Terminado", el equipo hace explícitos y visibles los criterios (generalmente basados en la matriz INVEST) que una historia de usuario debe cumplir antes de ser aceptada en la próxima iteración.

Uno de los mas grandes beneficios de esta lista es que evita comenzar a trabajar en características que no tienen criterios de finalización claramente definidos, lo que generalmente se traduce en una costosa discusión o reelaboración.
proporciona al equipo un acuerdo explícito que le permite "rechazar" la aceptación de funciones mal definidas en las que trabajar

## Definición de listo

En el caso particular del proyecto realizado por el equipo Arquitectonicos, se construyo en equipo la siguiente definición de listo:

- La historia cumple con el criterio INVEST
- La historia pasó por el proceso de las 3 C
- La historia fue entendida por todo el equipo


## Definición de terminado

En el caso particular del proyecto realizado por el equipo Arquitectónicos, se construyo en equipo la siguiente definición de terminado:

- La historia supera las pruebas unitarias de desarrollador
- La historia supera las pruebas de QA en un ambiente de preproducción
- La historia se encuentra versionada en el repositorio de código fuente


## Lista de historias de usuario

A continuación se presentan en una tabla en orden de prioridad para el negocio la lista de historias de usuario definidas para el proyecto. La estimación se realiza utilizando puntos de historia, obtenidos a través de un ejercicio de planning poker.

| Código | Prioridad | Titulo | Contenido | Criterios de aceptación | Puntuación | Pivote? |
| --- | --- | --- | --- | --- | --- | --- |
| HU001 | 100 | Diseño UX Lista de Planes | Como "Usuario del portal de Toures Balón" quiero ver la lista de planes disponibles para seleccionar el que mas se adecua a mis necesidades | La lista de planes deben aparecer en la página principal del portal. Cada ítem de la lista debe mostrar información relevante para el usuario: Precio, lo que incluye, si hace parte de una promoción y una fotografía llamativa. Cuando de de click debe llevar a la pantalla de Reserva | 3 | No |
| HU002 | 200 | Servicio Consulta de Planes | Como Gerente de Toures Balón quiero que los clientes puedan consultar los planes creados en la plataforma en tiempo real para fortalecer el canal de venta digital | Como servicio de consulta debe responder en tiempos menores a 3 segundos. Debe tener como interfaz una API REST con contenido de tipo JSON | 5 | No |
| HU003 | 300 | Diseño UX Módulo de Reserva | Como "Usuario del portal de Toures Balón" quiero tener la capacidad de realizar reservas para garantizar la disponibilidad del recurso (Plan, Hotel, Transporte, Entrada al espectáculo) | Debe permitir hacer la reserva en menos de 3 clicks | 2 | No |
| HU004 | 400 | Servicio Crear Reserva | Como Gerente de Toures Balón quiero que los clientes puedan crear reservas automáticamente en la plataforma con para simplificar el proceso de venta mediante la autogestión de usuarios.| Como servicio de consulta debe responder en tiempos menores a 3 segundos. Debe tener como interfaz una API REST con contenido de tipo JSON| 5 | No |
| HU005 | 500 | Diseño UX Pagos | Como "Usuario del portal de Toures Balón" quiero acceder a un formulario con la información estrictamente necesaria para realizar el pago del plan seleccionado para completar la compra | Debe permitir realizar el pago en menos de 3 clicks| 3 | No |
| HU006 | 600 | Servicio de Realizar Pagos | Como Gerente de Toures Balón quiero que los clientes puedan realizar sus pagos automáticamente en la plataforma con fácil integración a servicios de terceros para simplificar el proceso de venta mediante la autogestión de usuarios. | Como servicio de consulta debe responder en tiempos menores a 3 segundos. Debe tener como interfaz una API REST con contenido de tipo JSON| 5 | No |
| HU007 | 700 | UX Compra Exitosa | Como "Cliente de Toures Balón" quiero recibir retroalimentación para saber si la compra que se realizó en la plataforma fue exitosa | Debe mostrar claramente el resultado de la operación | 2 | No |
| HU008 | 800 | UX Compra Falla | Como "Cliente de Toures Balón" quiero recibir retroalimentación para saber si la compra que se realizó en la plataforma tuvo un problema. | Debe mostrar claramente cuál fue el origen de la falla en términos de negocio. Evitar mostrar errores técnicos (Ej: conexión a base de datos, etc) | 1 | Si |

Fuente: https://www.agilealliance.org/agile101/agile-glossary/