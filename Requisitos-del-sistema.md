# Requisitos del sistema

## Contenido
- [Objetivos detallados](#Objetivos-detallados)
  * [Actores roles y responsabilidades](#Actores-roles-y-responsabilidades)
  * [Actores humanos y roles](#Actores-humanos-y-roles)
  * [Actores informáticos y roles](#Actores-informáticos-y-roles)
- [Identificación de requisitos arquitecturalmente significativos](#Identificación-de-requisitos-arquitecturalmente-significativos)
  * [Negocio](#Negocio)
  * [Tecnológicos](#Tecnológicos)
  * [Otros](#Otros)
- [Requisitos](#Requisitos)
  * [Funcionales](#Funcionales)
  * [No funcionales](#No-funcionales)
- [Glosario](#Glosario)
## Objetivos detallados

Los objetivos detallados a cumplir por la arquitectura son los siguientes:

| Código | Descripción |
| --- | --- |
| O-001 | Crecer en el número de visitas a 24 millones mensuales o más con la salida a los mercados de Perú, Chile, México, más la aplicación en la cobertura de operación local. |
| O-002 | Asegurar que el sistema sea capaz de crecer y decrecer dinámicamente según la demanda. Este caso en especial se ve reflejado en las fechas como _Cyber-Mondays_, _Black-Fridays_ y otros en donde la demanda por los servicios puede crecer hasta significativamente sobre la operación normal.
- Soportar en el servicio de pagos transacciones con _VISA_, _MasterCard, AMEX, Discover_ y _PayPal_. Para el caso de Colombia se deben aceptar pagos por PSE adicionalmente a los mencionados y cumpliendo con la norma PCI. |

### Actores roles y responsabilidades

A continuación, se presenta el organigrama de la empresa Tures Balón:

[poner organigrama aquí]

### Actores humanos y roles

| **Actores** | **Descripción** |
| --- | --- |
| Cliente | Realizará la cotización, pago y consulta de paquetes y existentes en la página |
| Analista de ventas | Construye paquetes especiales que se ofrecen por la plataforma. |
| Analista de soporte | Ofrece soporte a los clientes cuando necesitan realizar operaciones que están restringidas por la plataforma de autogestión (incluye modificaciones en hospedaje, transporte o espectáculos y pagos) |

### Actores informáticos y roles

| **Ámbito** | **Actores informáticos** | **Descripción** |
| --- | --- | --- |
| Internos | Sistema de contabilidad | Habilita el registro de los movimientos contables que se realizan. |
| Sistema de clientes | Permite realizar la gestión de los clientes y productos. |
| Sistema de portal | Dispone servicios que serán usados por los clientes y usuarios para realizar gestión de pagos, cotizaciones entre otros |
| Sistema de servicios web | Encargado de realizar la lógica de negocio que se requiere para los servicios del portal y consumos externos para pagos, cancelaciones y demás. |
| Externos | Sistemas de transportadores | Sistemas externos de transportadores que interactúa con los sistemas de Toures Balón |
| Sistemas de hoteles | Sistemas externos de hoteles que interactúa con los sistemas de Toures Balón |
| Sistemas de espectáculos deportivos | Sistemas externos de espectáculos deportivos que interactúa con los sistemas de Toures Balón |

A continuación se presentan los requisitos funcionales y no funcionales identificados para el proyecto de Toures Balón.

## Identificación de requisitos arquitecturalmente significativos

### Motivadores y restricciones

#### Negocio

- Crear un portal de Internet que permita a nuestros clientes reducir el tiempo en la creación de planes turísticos para asistir a los espectáculos deportivos que escoja
- Solución Ágil a un precio justo y confiable que permita posicionarnos como una empresa pionera en la centralización de sus planes turísticos en espectáculos deportivos

- Automatizar las actividades del proceso para que los clientes obtengan su plan lo más rápido posible y reducir los costos de la operación
- Generar rentabilidad con calidad y servicio y cumplimientos a nuestros clientes
- Las cancelaciones de los paquetes solo se pueden realizar con mínimo 4 días de anticipación a la realización del evento con el fin de evitar perdidas monetarias
- El cliente debe poder realizar toda la cotización, aprobación y compra del paquete desde la aplicación web sin necesidad de un analista de Toures Balón.

#### Tecnológicos

- Alta disponibilidad de la aplicación web ya que debe soportar la operación del negocio se espera una disponibilidad del 99.999%.
- Seguridad debido al uso de información altamente confidencial para le usuario como lo son sus números de tarjetas de crédito o cuentas bancarias.
- Modificabilidad que permita responder ágilmente a las demandas del negocio, esto es habilitar la posibilidad de cambiar condiciones o reglas de negocio sin tener que desplegar nuevamente el sistema y si es posible sin requerir la intervención de un equipo de desarrollo.
- Interoperabilidad de forma tal que nuevos proveedores/convenios/alianzas puedan agregarse sin dificultades permitiendo llegar al mercado más rápido con la integración de procesos B2B.
- Elasticidad, con capacidad de respuesta de las funcionalidades del negocio para temporadas altas como lo son eventos deportivos (Mundiales y Olímpicos), Black Friday, Cyber -Monday y navidad sin afectar la experiencia del usuario y sin aumentar los costos de manera que su usen los recursos computacionales eficientemente.

- Extensible, que permita agregar nuevos canales digitales que permitan una mejor interacción con los usuarios. Aunque los canales principales son el portal web y los dispositivos móviles, debe estar abierto a nuevas interfaces de interacción (smartwatches, Amazon Echo, Google Home, StartTVs)

#### Otros

- Observabilidad, es necesario que la arquitectura sea altamente observable para garantizar una experiencia adecuada a los usuarios a través del análisis de datos sobre el comportamiento de los visitantes del sitio. Esto con el fin de realizar procesos de mejora de la experiencia de usuario y campañas comerciales.

## Requisitos

### Requisitos funcionales

| Código | Descripción |
| --- | --- |
| FR-001 | El sistema debe permitir el registro de un usuario para poder permitir la compra de un espectáculo. |
| FR-002 | El sistema debe permitir la búsqueda de espectáculos utilizando palabras clave. |
| FR-003 | El sistema debe listar todos los espectáculos que están disponibles para reservar. |
| FR-004 | El sistema debe permitir ver el detalle de un espectáculo seleccionado. |
| FR-005 | El sistema debe permitir agregar en un carrito de compra los espectáculos seleccionados. |
| FR-006 | El sistema debe permitir quitar elementos del carrito de compras. |
| FR-007 | El sistema debe permitir ver la lista de los productos que va a comprar el usuario (carrito de compras). |
| FR-008 | El sistema debe permitir la creación/adición de espectáculos al catalogo de productos. |
| FR-009 | El sistema debe permitir el registro de proveedores. |
| FR-010 | El sistema debe permitir el pago de los productos seleccionados en el carrito de compra. |
| FR-011 | El sistema debe permitir la modificación de los datos personales por parte del usuario. |
| FR-012 | El sistema nunca debe mostrar 0 resultados en una búsqueda. |

### Requisitos no funcionales

| Código | Descripción |
| --- | --- |
| NFR-001 | El sistema debe permitir la compra de un espectáculo en menos de 5 clicks. (Usabilidad) |
| NFR-002 | Garantizar que las peticiones de consulta de productos no tarden más de 1.5 segundos promedio por usuario. |
| NFR-003 | Controlar que ninguna petición tarde más de 3 segundos por usuario, pasando todos los servicios por pruebas de carga con el máximo de usuarios estimados de manera concurrente. |
| NFR-004 | Garantizar que la aplicación en general debe estar libre de al menos el Top 10 de riesgos mencionados por OWASP, en su última edición (anexo 1). |
| NFR-005 | Permitir en la aplicación el manejo de contenido (Imágenes, Vídeos Cortos, etc), cachearlo y hacerlo disponible de manera cercana al usuario que lo solicita. |

## Glosario
Con el fin de estar alineado con un lenguaje ubiquito con el negocio se decide agregar un glosario con las definiciones.
* Espectáculo: Función o diversión pública celebrada en un teatro, en un circo o en cualquier otro edificio o lugar en que se congrega la gente para presenciarla.
* Reservar: Guardar algo para lo futuro. Destinar un lugar o una cosa, de un modo exclusivo, para uso o persona determinados.
* Proveedor:  Dicho de una persona o de una empresa: Que provee o abastece de todo lo necesario para un fin a grandes grupos, asociaciones, comunidades.

- Revisar el FURPS+
