# PRODUCER

![image](https://github.com/user-attachments/assets/e3ba3170-1ad7-4937-a794-74b706e6d287)

## Paquetes

### producer  
Contiene la lógica de envío de mensajes a Kafka.

#### CitaProducer

- **Atributos**  
  - `bootstrap_servers: String` – dirección del broker Kafka.  
  - `topic: String` – nombre del tópico (p.ej. `cita-topic`).  
  - `producer: KafkaProducer` – cliente kafka‑python.  

- **Métodos**  
  - `__init__(bootstrap_servers, topic)` – configura el `KafkaProducer`.  
  - `send_cita(nombre, cedula, dia, hora, tipo, precio)` – envía un mensaje JSON al tópico y hace `flush()`.

---

### app  
Gestiona la interfaz de usuario con Flet y conecta con `CitaProducer`.

#### CitaProducerApp

- **Atributos**  
  - `tipos_cita_options: Map<String,int>` – mapea tipo de cita → precio.  
  - `kafka_producer: CitaProducer` – instancia del productor Kafka.  
  - `page: Page` – referencia a la página Flet.  
  - `nombre_cliente, cedula_cliente: TextField` – campos de entrada.  
  - `tipo_dropdown, dia_dropdown, hora_dropdown: Dropdown` – selectores.  
  - `result_icon: Icon`, `result_text: Text` – feedback visual.  

- **Métodos**  
  - `__init__(bootstrap_servers, topic)` – inicializa las opciones y el productor.  
  - `build_ui(page)` – construye y despliega los controles Flet.  
  - `on_asignar_cita(e)` – valida campos, envía la cita y muestra mensaje de éxito o error.  
  - `ocultar_mensaje_exito()` – oculta el feedback tras 10 s.  
  - `get_hora_name(hora_text)` – categoriza la hora en “Mañana”, “Tarde” o “Noche”.

---

## Clases de apoyo

- **KafkaProducer** (de `kafka-python`)  
  Cliente que serializa y envía mensajes JSON a un broker Kafka.  

- **Page, TextField, Dropdown, Icon, Text** (de Flet)  
  Componentes UI para construir formularios, botones e indicadores visuales.

---

## Relaciones

- **CitaProducerApp → CitaProducer**  
  Usa el productor Kafka para enviar las citas.

- **CitaProducer → KafkaProducer**  
  Instancia y configura el cliente Kafka.

- **CitaProducerApp → Page, TextField, Dropdown, Icon, Text**  
  Depende de los componentes de Flet para renderizar la interfaz y manejar eventos.  

# CONSUMER

![image](https://github.com/user-attachments/assets/1603f89f-1718-4b79-98bc-eb963ec39105)

## Paquetes

### consumer  
Contiene la lógica de conexión y consumo de mensajes desde Kafka.

#### CitaConsumer

- **Atributos**  
  - `consumer: KafkaConsumer` – cliente `kafka-python` suscrito al tópico.  

- **Métodos**  
  - `__init__(bootstrap_servers, topic, group_id="grupo-citas")`  
    - Configura y suscribe el `KafkaConsumer` con:  
      - `auto_offset_reset="earliest"`  
      - `enable_auto_commit=True`  
      - `value_deserializer` a JSON.  
    - Tras la suscripción, llama a `poll()` y a `seek_to_beginning()` para leer siempre desde el inicio.

---

### app  
Gestiona la UI de recepción, paginación, coordinación de múltiples consumidores y facturación en PDF.

#### CitaConsumerApp

- **Atributos**  
  - `consumer: KafkaConsumer` – provisto por `CitaConsumer`.  
  - `confirm_producer: KafkaProducer` – para emitir confirmaciones de pago a `pagocita-topic`.  
  - `confirm_topic: String` – nombre del tópico de confirmaciones.  
  - `all_rows: List[DataRow]` – fila por mensaje recibido.  
  - `page_size: int`, `current_page: int` – parámetros de paginación.  
  - `page: Page`, `table: DataTable`, `prev_btn`, `next_btn`, `page_info` – referencias UI de Flet.  
  - **Lock‑files**  
    - `lock_dir: String` – carpeta donde cada instancia crea su archivo.  
    - `client_id: String`, `lock_file: String` – identificador único para coordinar turnos.

- **Métodos**  
  - `__init__(bootstrap_servers, topic, group_id)`  
    - Instancia `CitaConsumer` y `KafkaProducer` para confirmaciones.  
    - Inicializa estado de paginación y lock‑files.  
  - `build_ui(page)`  
    - Construye un `DataTable` con columnas: Nombre, Cédula, Día, Hora, Tipo, Precio, Acciones.  
    - Añade botones **Anterior/Siguiente** para navegar páginas.  
    - Lanza `_consume_loop()` en un hilo con `page.run_thread()`.  
  - `send_confirm(data)`  
    - Envía `{...data, estado: "pago confirmado"}` a `pagocita-topic`.  
    - Muestra un `SnackBar` de éxito.  
  - `refresh_table()`  
    - Calcula páginas, habilita/deshabilita botones y refresca filas visibles.  
  - `on_prev_page(e)`, `on_next_page(e)`  
    - Navegan entre páginas y llaman a `refresh_table()`.  
  - `_consume_loop()`  
    1. **Registro**: escribe su lock‑file en `consumer_locks/`.  
    2. **Esperar turno**: revisa archivos ordenados, solo el primero procesa.  
    3. **Consumir mensajes** en bucle:  
       - Por cada mensaje crea un `DataRow` con un botón **Confirmar pago**.  
       - Al hacer clic, llama a `send_confirm()`, marca la fila en verde y genera PDF.  
    4. **Liberación**: elimina su lock‑file al salir.  
  - `_generar_factura_pdf(data)`  
    - Genera un PDF en `pagos/factura_<Nombre>_<cedula>.pdf` con ReportLab.

---

## Clases de apoyo

- **KafkaConsumer**, **KafkaProducer** (`kafka-python`)  
  Clientes para leer y escribir mensajes JSON en tópicos Kafka.

- **DataTable**, **DataRow**, **DataCell**, **Text**, **ElevatedButton**, **Column**, **Row**, **SnackBar**, **Page** (de Flet)  
  Componentes UI para mostrar tablas, botones y mensajes.

- **canvas** (de ReportLab)  
  Herramienta para generar facturas en PDF.

---

## Relaciones

- **CitaConsumerApp → CitaConsumer**  
  Usa la clase para obtener un consumidor configurado.

- **CitaConsumerApp → KafkaProducer**  
  Instancia un productor para confirmaciones de pago.

- **CitaConsumerApp → Flet components**  
  Construye y actualiza la interfaz con tablas, botones y snackbars.

- **CitaConsumerApp → ReportLab canvas**  
  Genera archivos PDF de facturación.


## Flujo de Comunicación: Productor ⇄ Broker ⇄ Consumidor

Este apartado describe cómo interactúan `CitaProducerApp` y `CitaConsumerApp` a través de Apache Kafka:

1. **Productor de citas**  
   - La UI de Flet (`CitaProducerApp`) recoge nombre, cédula, tipo, día y hora.  
   - Al pulsar **Asignar Cita**, el productor serializa esos datos a JSON y los envía al tópico `cita-topic` con `KafkaProducer.send()` + `flush()`.

2. **Kafka Broker**  
   - Recibe el mensaje en `cita-topic` y lo persiste en disco.  
   - Gestiona offsets y permite a uno o varios consumidores leer los mismos mensajes, incluso tras reinicios.

3. **Consumidor de citas**  
   - `CitaConsumerApp` arranca uno o varios hilos consumidores usando `CitaConsumer`, que fuerza `auto_offset_reset="earliest"` y `seek_to_beginning()`.  
   - Mediante lock‑files coordina quién consume en primer lugar para mantener orden de arranque.  
   - Cada mensaje leído de `cita-topic` se muestra en la tabla de la UI con un botón **Confirmar pago**.

4. **Confirmación de pago**  
   - Al confirmar, el consumidor envía un nuevo mensaje JSON a `pagocita-topic` con campo `"estado":"pago confirmado"`.  
   - Además genera un PDF de factura y lo guarda en disco.

5. **Cierre del ciclo**  
   - Otros servicios o consumidores secundarios pueden suscribirse a `pagocita-topic` para actualizar bases de datos, enviar notificaciones, etc.  

En resumen, Kafka actúa como un bus desacoplado que garantiza:
- **Durabilidad**: los mensajes quedan almacenados.  
- **Escalabilidad**: múltiples productores o consumidores pueden añadirse sin modificar el código existente.  
- **Tolerancia a fallos**: el broker recupera offsets y permite relecturas desde el inicio.  
