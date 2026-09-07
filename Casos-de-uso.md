# 7. Casos de Uso

## 7.1 Diagrama de casos de uso

El siguiente diagrama resume los actores y casos de uso principales, junto con las relaciones «incluye» entre ellos.

image

## 7.2 Especificación de casos de uso

<table>
  <thead>
    <tr>
      <th colspan="2">CU-01 — Consultar aeropuertos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario (indirecto), Airport Service, API Colombia</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Obtener el listado o el detalle de aeropuertos colombianos, adaptando la respuesta de la API externa al modelo de dominio interno.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El Airport Service está disponible.<br>• Existe conectividad (directa o degradada) con API Colombia.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El cliente (frontend u otro servicio) solicita información de aeropuertos al Airport Service.<br>
        2. El Airport Service revisa si la respuesta está disponible en la caché de Redis.<br>
        3. Si no está en caché, el Adapter invoca a la API Colombia.<br>
        4. El Adapter traduce la respuesta externa al modelo de dominio interno.<br>
        5. El Airport Service almacena el resultado en Redis y responde al cliente en el formato adaptado.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>
        • Caché disponible: se omiten los pasos 3 y 4 y se responde directamente desde Redis.<br>
        • Fallo de la API externa: se activan reintentos con backoff exponencial; si persiste, se abre el circuit breaker y se responde con un error controlado o dato en caché (fallback).<br>
        • Aeropuerto inexistente: se responde con un código HTTP 404.
      </td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El cliente recibe la información de aeropuertos en el formato interno, independiente de la estructura de la API externa.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-01, RF-13, RF-14, RNF-01, RNF-02, RNF-10</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-02 — Visualizar aeropuertos en mapa</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, Frontend, Airport Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Mostrar en un mapa interactivo (Plotly JS) la ubicación geográfica de uno o varios aeropuertos.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El Airport Service responde correctamente (ver CU-01).</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario abre la vista de mapa en el frontend.<br>
        2. El frontend solicita al Airport Service los datos de aeropuertos (incluye CU-01).<br>
        3. El Airport Service devuelve los datos ya transformados al formato requerido por Plotly.<br>
        4. El frontend renderiza los aeropuertos como puntos en el mapa interactivo.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Si el Airport Service no responde, el frontend muestra un mensaje de error y, si existe, el último dato cacheado.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El usuario visualiza al menos un aeropuerto ubicado correctamente en el mapa.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-02, RF-14</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-03 — Crear itinerario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, Itinerary Service, Airport Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Registrar un nuevo itinerario de viaje con aeropuerto de salida, aeropuerto de llegada, fecha y duración.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El usuario ha ingresado los datos obligatorios del itinerario.<br>• El Itinerary Service está disponible.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario ingresa nombre, aeropuerto de salida, aeropuerto de llegada, fecha de viaje y duración (minutos).<br>
        2. El Itinerary Service valida el formato de los datos recibidos (modelos Pydantic o equivalente).<br>
        3. El Itinerary Service valida que ambos aeropuertos existan (incluye CU-07).<br>
        4. El Itinerary Service persiste el itinerario y, en la misma transacción, registra el evento en la tabla Outbox.<br>
        5. El Itinerary Service publica el evento ItineraryCreatedEvent (incluye CU-08).<br>
        6. El sistema confirma al usuario la creación exitosa del itinerario.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>
        • Datos inválidos: se responde con HTTP 400 y el detalle de los campos incorrectos.<br>
        • Aeropuerto inexistente: se rechaza la creación con HTTP 422 antes de persistir.<br>
        • Fallo al publicar el evento: el registro en la tabla Outbox garantiza que un worker lo reintente sin bloquear la creación del itinerario.
      </td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>
        • El itinerario queda persistido en la base de datos del Itinerary Service.<br>
        • Un evento de integración queda garantizado para su publicación.
      </td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-03, RF-07, RF-08, RNF-05</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-04 — Consultar itinerarios</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, Itinerary Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Listar los itinerarios existentes o consultar el detalle de uno en particular.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El Itinerary Service está disponible.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario solicita el listado de itinerarios o el detalle de uno específico.<br>
        2. El Itinerary Service consulta su base de datos relacional.<br>
        3. El Itinerary Service responde con la información solicitada.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Itinerario no encontrado: se responde con HTTP 404.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El usuario visualiza los itinerarios solicitados.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-04</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-05 — Actualizar itinerario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, Itinerary Service, Airport Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Modificar los datos de un itinerario previamente creado.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El itinerario a modificar existe.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario solicita modificar un itinerario existente e ingresa los nuevos datos.<br>
        2. El Itinerary Service valida el formato de los datos.<br>
        3. Si cambian los aeropuertos, se vuelve a validar su existencia (incluye CU-07).<br>
        4. El Itinerary Service actualiza el registro en la base de datos.<br>
        5. El sistema confirma la actualización al usuario.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Itinerario no encontrado: HTTP 404.<br>• Datos inválidos o aeropuerto inexistente: HTTP 400 / 422.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El itinerario queda actualizado con los nuevos datos.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-05, RF-07</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-06 — Eliminar itinerario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, Itinerary Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Eliminar de forma definitiva un itinerario existente.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El itinerario a eliminar existe.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario solicita eliminar un itinerario.<br>
        2. El Itinerary Service verifica su existencia.<br>
        3. El Itinerary Service elimina el registro de la base de datos.<br>
        4. El sistema confirma la eliminación al usuario.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Itinerario no encontrado: HTTP 404.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El itinerario deja de existir en el sistema.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-06</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-07 — Validar existencia de aeropuertos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Itinerary Service, Airport Service</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Confirmar, antes de crear o actualizar un itinerario, que los aeropuertos de salida y llegada existan realmente.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• Se cuenta con los identificadores de los aeropuertos a validar.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El Itinerary Service invoca al Airport Service (HTTP directo, o copia local optimizada según el nivel de arquitectura) por cada aeropuerto.<br>
        2. El Airport Service responde con los datos del aeropuerto o un error si no existe.<br>
        3. El Itinerary Service continúa el flujo solo si ambos aeropuertos son válidos.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• El Airport Service no responde: se aplican reintentos/circuit breaker; si persiste el fallo, se rechaza la operación con un error controlado.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• Se garantiza que un itinerario nunca referencia aeropuertos inexistentes.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-07, RNF-02</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-08 — Publicar evento de itinerario creado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Itinerary Service, Gestor de Mensajes</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Publicar de forma confiable el evento de integración ItineraryCreatedEvent, evitando el problema de doble escritura.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• El itinerario fue persistido exitosamente.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. En la misma transacción de negocio, el Itinerary Service inserta el evento en la tabla Outbox.<br>
        2. Un worker/proceso de publicación lee los eventos pendientes de la tabla Outbox.<br>
        3. El worker publica el evento en el Gestor de Mensajes (cola/tópico dedicado).<br>
        4. El worker marca el evento como publicado.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Fallo al publicar: el evento permanece pendiente en la tabla Outbox y se reintenta en el siguiente ciclo, garantizando entrega eventual.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El evento queda disponible para los consumidores (funciones serverless).</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-08, RNF-05</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-09 — Procesar notificación de itinerario creado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>SendNotificationFunction, Gestor de Mensajes</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Reaccionar automáticamente al evento ItineraryCreatedEvent para notificar al usuario y dejar un registro histórico.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• Existe un evento ItineraryCreatedEvent disponible en el broker.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El Gestor de Mensajes entrega el evento a la función SendNotificationFunction.<br>
        2. La función procesa la alerta y simula el envío del correo/registro.<br>
        3. La función guarda el historial de la notificación en su propia base de datos.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• Error de procesamiento: el mensaje puede reintentarse o enviarse a una cola de mensajes muertos (dead letter) para su análisis posterior.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• Queda un registro histórico de la notificación asociada al itinerario creado.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-09</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th colspan="2">CU-10 — Generar reporte de itinerarios (opcional)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Actor(es)</strong></td>
      <td>Usuario, GenerateItineraryReportFunction</td>
    </tr>
    <tr>
      <td><strong>Descripción</strong></td>
      <td>Consolidar bajo demanda métricas agregadas de los itinerarios registrados, sin sobrecargar los servicios principales.</td>
    </tr>
    <tr>
      <td><strong>Precondiciones</strong></td>
      <td>• Existen itinerarios registrados en el sistema.</td>
    </tr>
    <tr>
      <td><strong>Flujo principal</strong></td>
      <td>
        1. El usuario solicita la generación de un reporte de itinerarios.<br>
        2. Se invoca la función GenerateItineraryReportFunction bajo demanda.<br>
        3. La función consulta los datos necesarios y consolida las métricas.<br>
        4. La función devuelve el reporte generado.
      </td>
    </tr>
    <tr>
      <td><strong>Flujos alternativos / excepciones</strong></td>
      <td>• No hay datos suficientes: se devuelve un reporte vacío o un mensaje informativo.</td>
    </tr>
    <tr>
      <td><strong>Postcondiciones</strong></td>
      <td>• El usuario obtiene un reporte consolidado de itinerarios.</td>
    </tr>
    <tr>
      <td><strong>Requerimientos relacionados</strong></td>
      <td>RF-10</td>
    </tr>
  </tbody>
</table>

<br>

# 8. Matriz de Trazabilidad

La siguiente matriz relaciona cada requerimiento funcional con el o los casos de uso que lo satisfacen, permitiendo verificar la cobertura completa de los requerimientos.

<table>
  <thead>
    <tr>
      <th>Requerimiento</th>
      <th>Caso(s) de uso relacionado(s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF-01</strong></td>
      <td>CU-01</td>
    </tr>
    <tr>
      <td><strong>RF-02</strong></td>
      <td>CU-02</td>
    </tr>
    <tr>
      <td><strong>RF-03</strong></td>
      <td>CU-03</td>
    </tr>
    <tr>
      <td><strong>RF-04</strong></td>
      <td>CU-04</td>
    </tr>
    <tr>
      <td><strong>RF-05</strong></td>
      <td>CU-05</td>
    </tr>
    <tr>
      <td><strong>RF-06</strong></td>
      <td>CU-06</td>
    </tr>
    <tr>
      <td><strong>RF-07</strong></td>
      <td>CU-03, CU-05, CU-07</td>
    </tr>
    <tr>
      <td><strong>RF-08</strong></td>
      <td>CU-03, CU-08</td>
    </tr>
    <tr>
      <td><strong>RF-09</strong></td>
      <td>CU-09</td>
    </tr>
    <tr>
      <td><strong>RF-10</strong></td>
      <td>CU-10</td>
    </tr>
    <tr>
      <td><strong>RF-11</strong></td>
      <td>Todos (vía API Gateway)</td>
    </tr>
    <tr>
      <td><strong>RF-12</strong></td>
      <td>Todos (seguridad S2S)</td>
    </tr>
    <tr>
      <td><strong>RF-13</strong></td>
      <td>CU-01</td>
    </tr>
    <tr>
      <td><strong>RF-14</strong></td>
      <td>CU-01, CU-02</td>
    </tr>
  </tbody>
</table>