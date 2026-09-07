<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Introducción</h1><p>Este documento especifica los requerimientos funcionales y no funcionales, así como los casos de uso, del <strong>Sistema de Itinerarios Personales</strong>: una plataforma de planificación de viajes que integra tres estilos arquitectónicos —<strong>microservicios, arquitectura basada en eventos y arquitectura serverless</strong>— sobre un dominio compuesto por aeropuertos colombianos e itinerarios de viaje.</p><p>El documento sirve como base para el diseño detallado, la implementación y la evaluación del proyecto, y complementa al <strong>README técnico</strong>, donde se documentarán los diagramas de componentes, clases, relacional, secuencia y despliegue.</p><hr><h1>2. Objetivos</h1><h2>2.1 Objetivo general</h2><p>Especificar de manera clara y trazable los requerimientos y casos de uso necesarios para construir un sistema distribuido de itinerarios de viaje que integre microservicios, comunicación basada en eventos y funciones serverless, aplicando patrones de diseño y buenas prácticas de arquitectura de software.</p><h2>2.2 Objetivos específicos</h2><ul><li><p>Definir los requerimientos funcionales que debe cumplir cada servicio del sistema.</p></li><li><p>Definir los requerimientos no funcionales relacionados con resiliencia, observabilidad, seguridad y desacoplamiento.</p></li><li><p>Identificar los actores que interactúan con el sistema.</p></li><li><p>Especificar los casos de uso principales, incluyendo flujos alternativos y excepciones.</p></li><li><p>Establecer la trazabilidad entre requerimientos y casos de uso.</p></li></ul><hr><h1>3. Alcance</h1><p>El sistema permitirá a un usuario consultar aeropuertos colombianos (a través de la <strong>API pública API Colombia</strong>), visualizarlos en un mapa interactivo y crear, consultar, actualizar y eliminar itinerarios de viaje, validando en cada caso que los aeropuertos involucrados existan.</p><p>La creación de un itinerario dispara, de forma asíncrona, un proceso de notificación implementado como función serverless.</p><p>El alcance incluye:</p><ul><li><p><strong>Airport Service</strong></p></li><li><p><strong>Itinerary Service</strong></p></li><li><p>Componente de notificaciones/reportes</p></li><li><p><strong>API Gateway</strong></p></li><li><p>Broker de mensajería</p></li><li><p>Infraestructura de soporte:</p><ul><li><p>Caché</p></li><li><p>Observabilidad</p></li></ul></li></ul><p>Quedan fuera del alcance de este documento los requerimientos de otros dominios de viaje (hoteles, vuelos comerciales reales, pagos) y cualquier integración con proveedores distintos a <strong>API Colombia</strong>.</p><hr><h1>4. Actores del Sistema</h1>

<table>
  <thead>
    <tr>
      <th>Actor</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Usuario / Viajero</strong></td>
      <td>Actor primario. Persona que utiliza el frontend para consultar aeropuertos, visualizar el mapa y crear/gestionar sus itinerarios de viaje.</td>
    </tr>
    <tr>
      <td><strong>Airport Service</strong></td>
      <td>Actor de sistema. Provee información de aeropuertos ya adaptada al modelo de dominio interno; es consultado por el Itinerary Service y por el frontend.</td>
    </tr>
    <tr>
      <td><strong>Itinerary Service</strong></td>
      <td>Actor de sistema. Gestiona el ciclo de vida completo (CRUD) de los itinerarios y publica eventos de integración.</td>
    </tr>
    <tr>
      <td><strong>Gestor de Mensajes (Broker)</strong></td>
      <td>Actor de soporte. Transporta el evento <code>ItineraryCreatedEvent</code> desde el Itinerary Service hacia las funciones serverless.</td>
    </tr>
    <tr>
      <td><strong>SendNotificationFunction</strong></td>
      <td>Actor de sistema (serverless). Se activa automáticamente al recibir el evento de itinerario creado y procesa la notificación.</td>
    </tr>
    <tr>
      <td><strong>GenerateItineraryReportFunction</strong></td>
      <td>Actor de sistema (serverless, opcional). Se activa bajo demanda para generar reportes de itinerarios.</td>
    </tr>
    <tr>
      <td><strong>API Colombia</strong></td>
      <td>Actor externo. Sistema de terceros que provee la información cruda de aeropuertos colombianos.</td>
    </tr>
    <tr>
      <td><strong>API Gateway / BFF</strong></td>
      <td>Actor de soporte. Punto único de entrada que enruta, aplica rate limiting y propaga el JWT hacia los servicios internos.</td>
    </tr>
  </tbody>
</table>
</body></html><!--EndFragment-->
</body>
</html>