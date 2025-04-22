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


