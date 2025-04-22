# Kafka Project

**Gestión de citas médicas mediante Apache Kafka y Flet: productor, consumidor y facturación**

---

## Tecnologías

- **Python 3.8+**  
- **Flet** (UI multiplataforma)  
- **kafka‑python** (cliente Kafka)  
- **ReportLab** (generación de PDFs)  
- **Docker & Docker Compose** (opcional)  
- **Git**  

---

## Características

1. **Productor de citas**  
   - UI con campos: Nombre, Cédula, Tipo de cita, Día, Hora  
   - Envía mensajes JSON a `cita-topic`  
   - Feedback visual que desaparece tras 10 s  

2. **Consumidor de citas y facturación**  
   - Suscripción a `cita-topic` con `auto_offset_reset=earliest`  
   - Lock‑files para coordinar múltiples consumidores en orden de arranque  
   - Tabla paginada (10 citas/página) con botón “Confirmar pago”  
   - Emisión de mensaje a `pagocita-topic` y generación de factura PDF  

---

## Prerrequisitos

- Kafka broker activo en `localhost:9092`  
- Python 3.8+ instalado  
- (Opcional) Docker & Docker Compose  
- Git  

---

## Instalación

1. **Clonar repositorio**  
   ```bash
   git clone https://github.com/Bri0714/kafka-project.git
   cd kafka-project

# Kafka Project Installation Guide

## Setup

### 1. **Crear y activar entorno virtual**

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 2. **Instalar dependencias**

```bash
pip install -r requirements.txt
```

### 3. **Crear tópicos en Kafka**

```bash
kafka-topics.sh --create --bootstrap-server localhost:9092 \
--topic cita-topic --partitions 1 --replication-factor 1

kafka-topics.sh --create --bootstrap-server localhost:9092 \
--topic pagocita-topic --partitions 1 --replication-factor 1
```

## Uso

### **Iniciar Productor**

```bash
python cita_producer.py
```

Abre la UI de Flet para asignar citas.

### **Iniciar Consumidor**

```bash
python cita_consumer.py
```

Muestra la agenda, permite confirmar pagos y genera facturas en `pagos/`.

## Docker (opcional)

### 1. **Construir y levantar todo**

```bash
docker-compose up --build -d
```

### 2. **Ver logs**

```bash
docker-compose logs -f
```

## Estructura del proyecto

```
kafka-project/
├── producer.py
├── consumer.py
├── requirements.txt
├── docker-compose.yml
└── pagos/ # Facturas PDF generadas
```