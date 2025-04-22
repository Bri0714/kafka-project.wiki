# Introducción y arquitectura de Kafka

Este proyecto implementa un sistema de asignación y recepción de citas médicas basado en Apache Kafka, con una interfaz gráfica desarrollada en Flet. La solución consta de dos componentes principales:

1. **Productor de citas** (`CitaProducerApp`)  
2. **Consumidor de citas y facturación** (`CitaConsumerApp`)

Ambos módulos se comunican a través de dos tópicos de Kafka:

- `cita-topic`: recibe los mensajes de nuevas citas.  
- `pagocita-topic`: transmite la confirmación de pago y dispara la generación de la factura.  

---

## 1. Productor de citas (`CitaProducerApp`)

### 1.1 Configuración de KafkaProducer

- Se inicializa un `KafkaProducer` con:
  - `bootstrap_servers` apuntando al broker.
  - `value_serializer` para convertir objetos Python a JSON.
- Al invocar `producer.send(topic, mensaje)` y luego `producer.flush()`, se garantiza el envío inmediato del mensaje.

### 1.2 Interfaz Flet

- **Controles**:
  - Dos `TextField` para **Nombre** y **Cédula**.
  - Tres `Dropdown` para **Tipo de cita**, **Día** y **Hora**.
  - Botón **Asignar Cita**.
- **Flujo**:
  1. El usuario completa todos los campos.
  2. Se validan; si falta alguno, se muestra un error.
  3. Si es válido:
     - Se envía el mensaje a `cita-topic`.
     - Aparece un mensaje de éxito (icono + texto) que se oculta tras 10 s (usando un `threading.Timer`).
     - Se limpian los campos para la siguiente asignación.

### 1.3 Lógica de periodización

- La función `get_hora_name(hora_text)` clasifica cada hora en:
  - **Mañana**: `08:00 AM` … `12:00 PM`
  - **Tarde**:  `01:00 PM` … `05:00 PM`
  - **Noche**:  `06:00 PM` … `11:00 PM`

---

## 2. Consumidor de citas y facturación (`CitaConsumerApp`)

### 2.1 Configuración de KafkaConsumer

- Suscripción al tópico `cita-topic` con:
  - `group_id="grupo-citas"`
  - `auto_offset_reset="earliest"`
  - `enable_auto_commit=True`
- Después de suscribirse, se llama a `consumer.poll()` y `consumer.seek_to_beginning()` para leer siempre desde el primer mensaje.

### 2.2 Mecanismo de “n consumidores” ordenados

1. Al arrancar, cada instancia escribe un archivo de lock en `consumer_locks/<client_id>.lock`.  
2. Antes de procesar, revisa todos los lock‑files ordenados alfabéticamente:
   - Si no es el primero, espera en bucle (`sleep(2)`).
   - Cuando su archivo es el primero, se convierte en **líder** y comienza a consumir.
3. Al terminar (o ante un error), elimina su lock‑file para ceder el turno.

### 2.3 Procesamiento y paginación

- Cada mensaje recibido genera una fila (`DataRow`) en un `DataTable` con columnas:
  - Nombre, Cédula, Día, Hora, Tipo de cita, Precio, **Confirmar pago**.
- La tabla muestra 10 filas por página; botones **Anterior** y **Siguiente** permiten navegar.

### 2.4 Confirmación de pago

- Al hacer clic en **Confirmar pago**:
  1. Se envía al tópico `pagocita-topic` un mensaje con el payload original más `"estado": "pago confirmado"`.
  2. Se deshabilita el botón y se colorea la fila de verde.
  3. Se genera un PDF de factura (`pagos/factura_<Nombre>_<cedula>.pdf`) con ReportLab.
  4. Aparece un `SnackBar` en la UI indicando que la confirmación se envió.

### 2.5 Concurrencia y UI

- El bucle de consumo se ejecuta en un hilo separado con `page.run_thread(self._consume_loop)`, manteniendo la interfaz reactiva.

---

## 3. Beneficios de la arquitectura basada en Kafka

- **Desacoplamiento**: productores y consumidores escalan de forma independiente.  
- **Persistencia y tolerancia a fallos**: Kafka almacena los mensajes en disco y gestiona offsets.  
- **Procesamiento ordenado**: el protocolo de lock‑files garantiza que solo un consumidor actúe a la vez, según orden de arranque.  
- **Alta escalabilidad**: basta desplegar más instancias de consumidores para aumentar la capacidad de lectura, manteniendo la coherencia del orden.  
