  <h1>9. Arquitectura del sistema</h1>
  <p class="subtitle">Sistema de Itinerarios Personales — microservicios, arquitectura basada en eventos y serverless</p>

  <h2><span class="num"></span>Resumen</h2>
  <p>El sistema permite a un usuario consultar aeropuertos colombianos (vía la API pública API Colombia), visualizarlos en un mapa interactivo y gestionar (crear, consultar, actualizar, eliminar) itinerarios de viaje. La creación de un itinerario dispara de forma asíncrona un proceso de notificación implementado como función serverless.</p>
  <p>La arquitectura integra tres estilos:</p>
  <ul>
    <li><strong>Microservicios</strong>: cada capacidad de negocio (aeropuertos, itinerarios) vive en un servicio independiente, desplegable y escalable por separado.</li>
    <li><strong>Arquitectura basada en eventos</strong>: los servicios se comunican de forma asíncrona a través de un broker de mensajería, evitando acoplamiento directo entre <code>Itinerary Service</code> y las funciones serverless.</li>
    <li><strong>Serverless (FaaS)</strong>: las funciones de notificación y reporte se ejecutan bajo demanda, sin infraestructura permanente que mantener.</li>
  </ul>
  <p>Todo el backend está implementado en <strong>Python</strong>.</p>

  <h2><span class="num"></span>Vista de componentes</h2>
  <table>
    <thead>
      <tr><th>Componente</th><th>Responsabilidad</th><th>Tecnología</th></tr>
    </thead>
    <tbody>
      <tr><td data-label="Componente">Frontend</td><td data-label="Responsabilidad">UI del usuario, mapa interactivo de aeropuertos</td><td data-label="Tecnología"><span class="tech">React + Plotly JS</span></td></tr>
      <tr><td data-label="Componente">API Gateway / BFF</td><td data-label="Responsabilidad">Punto único de entrada, enrutamiento, rate limiting, propagación de JWT</td><td data-label="Tecnología"><span class="tech">FastAPI</span></td></tr>
      <tr><td data-label="Componente">Airport Service</td><td data-label="Responsabilidad">Consulta y adapta la información de aeropuertos colombianos</td><td data-label="Tecnología"><span class="tech">FastAPI, Pydantic, redis-py, httpx</span></td></tr>
      <tr><td data-label="Componente">Itinerary Service</td><td data-label="Responsabilidad">CRUD de itinerarios, validación cruzada y publicación de eventos</td><td data-label="Tecnología"><span class="tech">FastAPI, Pydantic, SQLAlchemy</span></td></tr>
      <tr><td data-label="Componente">Redis Cache</td><td data-label="Responsabilidad">Cachea las respuestas de la API externa de aeropuertos</td><td data-label="Tecnología"><span class="tech">Redis</span></td></tr>
      <tr><td data-label="Componente">API Colombia</td><td data-label="Responsabilidad">Fuente externa de datos de aeropuertos (tercero)</td><td data-label="Tecnología">—</td></tr>
      <tr><td data-label="Componente">Itinerary DB</td><td data-label="Responsabilidad">Persistencia relacional de itinerarios y tabla Outbox</td><td data-label="Tecnología"><span class="tech">PostgreSQL</span></td></tr>
      <tr><td data-label="Componente">Message Broker</td><td data-label="Responsabilidad">Transporta eventos de integración de forma confiable</td><td data-label="Tecnología"><span class="tech">RabbitMQ / Kafka</span></td></tr>
      <tr><td data-label="Componente">SendNotificationFunction</td><td data-label="Responsabilidad">Procesa la notificación al crear un itinerario</td><td data-label="Tecnología"><span class="tech">AWS Lambda (Python)</span></td></tr>
      <tr><td data-label="Componente">GenerateItineraryReportFunction</td><td data-label="Responsabilidad">Genera reportes de itinerarios bajo demanda (opcional)</td><td data-label="Tecnología"><span class="tech">AWS Lambda (Python)</span></td></tr>
    </tbody>
  </table>

  <h2><span class="num"></span>Flujo principal de comunicación</h2>
  <ol>
    <li>El <strong>Frontend</strong> envía todas las solicitudes al <strong>API Gateway</strong>, que valida el JWT y las enruta al servicio correspondiente.</li>
    <li>Para consultar aeropuertos, el <strong>Airport Service</strong> revisa primero Redis; si no hay dato en caché, un Adapter invoca API Colombia, traduce la respuesta al modelo de dominio interno y la almacena en caché.</li>
    <li>Para crear un itinerario, el <strong>Itinerary Service</strong> valida el formato de los datos, confirma contra el Airport Service que los aeropuertos existan, persiste el itinerario en Itinerary DB y, en la misma transacción, registra el evento en la tabla Outbox (patrón Transactional Outbox, evita el problema de doble escritura).</li>
    <li>Un worker de publicación lee la tabla Outbox y publica el evento <code>ItineraryCreatedEvent</code> en el Message Broker.</li>
    <li>El broker entrega el evento a <strong>SendNotificationFunction</strong>, que procesa la notificación y guarda su propio historial.</li>
    <li><strong>GenerateItineraryReportFunction</strong> se invoca bajo demanda (no reactiva a eventos) para consolidar métricas de itinerarios.</li>
  </ol>

  <h2><span class="num"></span>Patrones y decisiones de diseño</h2>
  <ul class="pill-list">
    <li><span class="label">Arquitectura Hexagonal por servicio:</span>cada microservicio separa dominio, aplicación e infraestructura en puertos y adaptadores, de modo que el dominio no depende de FastAPI, PostgreSQL, Redis ni de la API externa.</li>
    <li><span class="label">Adapter:</span><code>AirportColombiaAdapter</code> traduce la respuesta cruda de API Colombia al modelo de dominio interno (<code>Airport</code>), desacoplando al resto del sistema del formato externo.</li>
    <li><span class="label">Transactional Outbox:</span>garantiza que la persistencia del itinerario y el registro del evento ocurran de forma atómica, sin depender de que el broker esté disponible en el momento de la escritura.</li>
    <li><span class="label">Circuit Breaker + reintentos con backoff exponencial:</span>protege al Airport Service de fallos prolongados de API Colombia; ante fallo persistente, responde con dato en caché (fallback) o un error controlado.</li>
    <li><span class="label">Domain-Driven Design (DDD):</span>cada servicio constituye un contexto delimitado (bounded context) con su propio lenguaje ubicuo (<code>Airport</code> en un contexto, <code>Itinerary</code> en otro).</li>
    <li><span class="label">BFF / API Gateway:</span>único punto de entrada, responsable de rate limiting y de propagar el JWT a los servicios internos para la comunicación segura servicio-a-servicio.</li>
  </ul>

  <h2><span class="num"></span>Modelo de dominio (resumen)</h2>
  <p>El diagrama de clases agrupa los siguientes elementos por contexto:</p>
  <ul>
    <li><strong>Airport Service</strong>: entidad <code>Airport</code>; puertos <code>AirportRepositoryPort</code>, <code>AirportExternalPort</code>, <code>CachePort</code>; adaptadores <code>AirportColombiaAdapter</code>, <code>RedisCacheAdapter</code>; servicio de aplicación <code>AirportService</code>.</li>
    <li><strong>Itinerary Service</strong>: entidades <code>Itinerary</code>, <code>OutboxEvent</code>, <code>ItineraryCreatedEvent</code>; puertos <code>ItineraryRepositoryPort</code>, <code>OutboxRepositoryPort</code>, <code>AirportClientPort</code>; servicio de aplicación <code>ItineraryService</code>.</li>
    <li><strong>Funciones serverless</strong>: <code>SendNotificationFunction</code> consume <code>ItineraryCreatedEvent</code>; <code>GenerateItineraryReportFunction</code> lee <code>Itinerary</code> bajo demanda.</li>
  </ul>

  <h2><span class="num"></span>Requerimientos no funcionales cubiertos</h2>
  <table>
    <thead><tr><th>RNF</th><th>Cómo se cubre</th></tr></thead>
    <tbody>
      <tr><td data-label="RNF">Desacoplamiento</td><td data-label="Cómo se cubre">Patrón Adapter en Airport Service; comunicación asíncrona vía broker</td></tr>
      <tr><td data-label="RNF">Resiliencia</td><td data-label="Cómo se cubre">Circuit breaker, reintentos con backoff, timeout hacia API Colombia</td></tr>
      <tr><td data-label="RNF">Escalabilidad</td><td data-label="Cómo se cubre">Cada microservicio se despliega y escala de forma independiente</td></tr>
      <tr><td data-label="RNF">Observabilidad</td><td data-label="Cómo se cubre">OpenTelemetry + Jaeger, logs estructurados en JSON con <code>trace_id</code> / <code>span_id</code></td></tr>
      <tr><td data-label="RNF">Consistencia</td><td data-label="Cómo se cubre">Transactional Outbox en la publicación de eventos</td></tr>
      <tr><td data-label="RNF">Seguridad</td><td data-label="Cómo se cubre">JWT propagado por el API Gateway, rate limiting básico</td></tr>
      <tr><td data-label="RNF">Mantenibilidad</td><td data-label="Cómo se cubre">Arquitectura Hexagonal y Contextos Delimitados (DDD) en cada servicio</td></tr>
      <tr><td data-label="RNF">Portabilidad</td><td data-label="Cómo se cubre">Despliegue completo mediante Docker y docker-compose</td></tr>
      <tr><td data-label="RNF">Documentación</td><td data-label="Cómo se cubre">Swagger automático por servicio; contrato de eventos en AsyncAPI</td></tr>
      <tr><td data-label="RNF">Rendimiento</td><td data-label="Cómo se cubre">Caché en Redis para reducir llamadas repetidas a la API externa</td></tr>
    </tbody>
  </table>

  <h2><span class="num"></span>Stack tecnológico (Python)</h2>
  <ul class="pill-list">
    <li><span class="label">Framework web:</span><code>FastAPI</code> (Airport Service, Itinerary Service, API Gateway)</li>
    <li><span class="label">Validación y modelos:</span><code>Pydantic</code></li>
    <li><span class="label">Persistencia:</span><code>SQLAlchemy</code> + PostgreSQL</li>
    <li><span class="label">Caché:</span><code>redis-py</code></li>
    <li><span class="label">Cliente HTTP:</span><code>httpx</code></li>
    <li><span class="label">Mensajería:</span><code>aio-pika</code> (RabbitMQ) o <code>confluent-kafka-python</code> (Kafka)</li>
    <li><span class="label">Resiliencia:</span><code>tenacity</code> (reintentos), <code>pybreaker</code> o <code>circuitbreaker</code> (circuit breaker)</li>
    <li><span class="label">Observabilidad:</span><code>opentelemetry-python</code>, <code>python-json-logger</code></li>
    <li><span class="label">Funciones serverless:</span>AWS Lambda (Python), reutilizando los mismos modelos Pydantic de los eventos</li>
    <li><span class="label">Contenedores:</span>Docker y docker-compose para desplegar todos los servicios y su infraestructura de soporte</li>
  </ul>

  <h2><span class="num"></span>Despliegue</h2>
  <p>Todo el sistema se empaqueta con Docker, orquestado mediante docker-compose, incluyendo: los microservicios, el broker de mensajería, Redis, PostgreSQL y un entorno local que simule las funciones serverless (por ejemplo, con un runtime local de Lambda o contenedores equivalentes) para pruebas end-to-end antes del despliegue en la nube.</p>

</main>
</body>
</html>
