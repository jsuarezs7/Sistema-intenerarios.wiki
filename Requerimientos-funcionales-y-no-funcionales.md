# 5. Requerimientos Funcionales

<p>
A continuación se listan los requerimientos funcionales (RF), asociados al servicio o componente responsable de su implementación.
</p>

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Requerimiento</th>
      <th>Servicio / Componente responsable</th>
      <th>Prioridad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RF-01</td>
      <td>El sistema debe permitir consultar los aeropuertos colombianos a través de la API pública API Colombia.</td>
      <td>Airport Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-02</td>
      <td>El sistema debe mostrar la ubicación de los aeropuertos en un mapa interactivo usando Plotly JS.</td>
      <td>Frontend</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-03</td>
      <td>El sistema debe permitir a un usuario crear un itinerario de viaje indicando aeropuerto de salida, aeropuerto de llegada, fecha y duración.</td>
      <td>Itinerary Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-04</td>
      <td>El sistema debe permitir consultar (listar y ver el detalle de) los itinerarios existentes.</td>
      <td>Itinerary Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-05</td>
      <td>El sistema debe permitir actualizar los datos de un itinerario existente.</td>
      <td>Itinerary Service</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RF-06</td>
      <td>El sistema debe permitir eliminar un itinerario existente.</td>
      <td>Itinerary Service</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RF-07</td>
      <td>Antes de guardar un itinerario, el sistema debe validar que los aeropuertos de salida y llegada existan realmente, consultando al Airport Service.</td>
      <td>Itinerary Service → Airport Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-08</td>
      <td>Al crear un itinerario, el sistema debe publicar de forma asíncrona un evento de integración (ItineraryCreatedEvent) aplicando el patrón Transactional Outbox.</td>
      <td>Itinerary Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-09</td>
      <td>El sistema debe procesar de forma automática las notificaciones cuando se reciba el evento ItineraryCreatedEvent, simulando el envío de un correo/registro y guardando el historial.</td>
      <td>SendNotificationFunction (Serverless)</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-10</td>
      <td>El sistema debe permitir, bajo demanda, generar un reporte que consolide métricas de los itinerarios.</td>
      <td>GenerateItineraryReportFunction (Serverless)</td>
      <td>Baja (opcional)</td>
    </tr>
    <tr>
      <td>RF-11</td>
      <td>El sistema debe exponer un punto único de entrada que enrute las solicitudes hacia los microservicios internos.</td>
      <td>API Gateway / BFF</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RF-12</td>
      <td>El sistema debe propagar el token JWT del usuario hacia los servicios internos para la comunicación segura servicio-a-servicio.</td>
      <td>API Gateway / BFF</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RF-13</td>
      <td>El sistema debe cachear en Redis las respuestas de la API externa de aeropuertos para reducir llamadas repetidas.</td>
      <td>Airport Service</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RF-14</td>
      <td>El sistema debe adaptar la respuesta de la API externa a un modelo de dominio interno, desacoplando al resto del sistema del formato externo (patrón Adapter).</td>
      <td>Airport Service</td>
      <td>Alta</td>
    </tr>
  </tbody>
</table>

---

# 6. Requerimientos No Funcionales

<p>
Los requerimientos no funcionales (RNF) describen atributos de calidad transversales al sistema, exigidos explícitamente por el reto: resiliencia, observabilidad, desacoplamiento y despliegue mediante contenedores, entre otros.
</p>

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Requerimiento</th>
      <th>Servicio / Componente responsable</th>
      <th>Prioridad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>RNF-01</td>
      <td>Desacoplamiento: el dominio y el frontend no deben depender directamente del formato de la API externa (patrón Adapter / Puerto-Adaptador).</td>
      <td>Airport Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RNF-02</td>
      <td>Resiliencia: el sistema debe tolerar fallos de la API externa mediante circuit breaker, reintentos con espera exponencial y timeout.</td>
      <td>Airport Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RNF-03</td>
      <td>Escalabilidad: cada microservicio debe poder desplegarse y escalar de forma independiente.</td>
      <td>Todos los servicios</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RNF-04</td>
      <td>Observabilidad: el sistema debe permitir trazabilidad distribuida (OpenTelemetry + Jaeger) y logs estructurados en JSON con correlation ID (trace_id / span_id).</td>
      <td>Todos los servicios</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RNF-05</td>
      <td>Consistencia: la publicación de eventos debe garantizar entrega confiable evitando el problema de doble escritura (Transactional Outbox).</td>
      <td>Itinerary Service</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RNF-06</td>
      <td>Seguridad: los endpoints deben protegerse mediante JWT y el gateway debe aplicar rate limiting básico.</td>
      <td>API Gateway / BFF</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RNF-07</td>
      <td>Mantenibilidad: cada servicio debe seguir Arquitectura Hexagonal con separación de capas (dominio, infraestructura, API) y Contextos Delimitados (DDD).</td>
      <td>Todos los servicios</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RNF-08</td>
      <td>Portabilidad: todo el sistema debe poder desplegarse mediante Docker y docker-compose.</td>
      <td>Infraestructura</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>RNF-09</td>
      <td>Documentación: cada servicio debe exponer documentación Swagger automática y el contrato de eventos debe documentarse en AsyncAPI.</td>
      <td>Todos los servicios</td>
      <td>Media</td>
    </tr>
    <tr>
      <td>RNF-10</td>
      <td>Rendimiento: el uso de caché en Redis debe reducir el número de llamadas repetidas hacia la API externa.</td>
      <td>Airport Service</td>
      <td>Baja</td>
    </tr>
  </tbody>
</table>