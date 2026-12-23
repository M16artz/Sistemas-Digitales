# Sistemas Digitales — Semana 7

## 1. Interfaces de comunicación serial

Permiten intercambiar datos entre el ESP32 y otros dispositivos utilizando pocos GPIO.

- **Bit:** valor binario 0 o 1. **Byte:** conjunto de 8 bits.
- **MSB:** bit más significativo (b7). **LSB:** bit menos significativo (b0).
- **Protocolo:** reglas de comunicación (señales, velocidad y orden de bits).
- **Trama:** datos y elementos de control necesarios para transmitirlos.
- **TX/RX:** transmisor y receptor. Un **búfer** almacena temporalmente los bytes pendientes de procesar.

| Comunicación | Característica |
|---|---|
| Paralela | Varios bits simultáneamente; requiere más cables |
| Serial | Bits enviados sucesivamente |
| Síncrona | Reloj compartido (I2C y SPI) |
| Asíncrona | Sin reloj compartido; velocidad acordada (UART) |

**GND común:** ambos dispositivos deben compartir la referencia de voltaje. El ESP32 utiliza lógica de 3.3 V; una salida de 5 V requiere adaptación de niveles.

### Sentido de comunicación

- **Simplex:** transmite en un único sentido.
- **Half-duplex:** ambos sentidos, pero por turnos (I2C).
- **Full-duplex:** permite enviar y recibir simultáneamente (UART y SPI).

## 2. UART (Universal Asynchronous Receiver-Transmitter)

Interfaz asíncrona punto a punto, útil entre dos microcontroladores o para el Monitor Serie.

```text
ESP32 A         ESP32 B
TX  ----------> RX
RX  <---------- TX
GND ----------- GND
```

Ambos equipos deben compartir velocidad y configuración de trama. No se conectan directamente señales RS-232 (voltajes positivos y negativos) ni salidas TTL de 5 V al RX del ESP32.

### Trama 8N1

Contiene 8 bits de datos, sin paridad (N) y un bit de parada. Se añade un bit de inicio. UART transmite normalmente el LSB primero.

Ejemplo: letra A, ASCII 65 = `01000001`.

```text
Reposo | Inicio | D0 D1 D2 D3 D4 D5 D6 D7 | Parada
   1   |   0    |  1  0  0  0  0  0  1  0 |   1
```

El receptor detecta el inicio y muestrea cerca del centro de cada bit. Si las velocidades no coinciden, puede interpretar caracteres incorrectos.

### Velocidad y tiempo

En UART binaria, un baudio equivale a un bit por segundo.

$$T_{bit}=\frac{1}{B},\qquad T_{byte}=\frac{10}{B},\qquad R_{byte}=\frac{B}{10}$$

| Baudios | Tiempo por bit | Bytes/s (8N1) |
|---:|---:|---:|
| 9600 | 104.17 µs | 960 |
| 115200 | 8.68 µs | 11520 |

Ejemplo: enviar cuatro bytes ("Hola") a 9600 baudios, sin saltos de línea, tarda $40/9600=4.17$ ms.

### UART en el ESP32 clásico

| Periférico | Arduino | Pines de ejemplo |
|---|---|---|
| UART0 | Serial | TX GPIO1, RX GPIO3 |
| UART1 | Serial1 | Configurables (evitar los pines de flash) |
| UART2 | Serial2 | TX GPIO17, RX GPIO16 |

```cpp
Serial.begin(115200);
Serial2.begin(9600, SERIAL_8N1, 16, 17);
Serial2.println("Hola");
if (Serial2.available()) {
  Serial.write(Serial2.read());
}
```

El hardware gestiona las tramas y el almacenamiento temporal de datos. En el DevKit clásico, un conversor como CP2102 o CH340 comunica UART0 con el puerto USB del computador; USB y UART son protocolos diferentes.

## 3. I2C (Inter-Integrated Circuit)

Bus síncrono de dos señales compartidas, útil para conectar sensores, relojes RTC y pantallas LCD.

- **SDA:** datos bidireccionales.
- **SCL:** reloj generado por el controlador (los dispositivos compatibles pueden prolongar el nivel bajo).
- **Dirección:** identifica al periférico, normalmente mediante 7 bits.

### Drenaje abierto

Los equipos solo fuerzan la señal a nivel bajo o la liberan. Resistencias **pull-up** (por ejemplo, 4.7 kΩ) recuperan el nivel alto cuando nadie mantiene la línea baja. El valor depende de la velocidad y capacitancia del bus.

```text
ESP32 ── SDA/SCL ── LCD 0x27 ── Sensor 0x76 ── RTC 0x68
          Bus compartido + GND común
```

En el ESP32, las líneas deben mantenerse dentro de los niveles compatibles con 3.3 V.

### Trama I2C

```text
START | Dirección (7 bits) + R/W | ACK | Dato (8 bits) | ACK | STOP
```

- START: SDA pasa de alto a bajo mientras SCL está alto.
- R/W: 0 = escritura, 1 = lectura.
- Se transmite primero el MSB.
- ACK: el receptor baja SDA durante el noveno pulso; NACK: SDA queda alta. En lectura, un NACK final puede indicar que el controlador ya no solicita más bytes.
- STOP: SDA pasa de bajo a alto mientras SCL está alto.

Durante los bits de datos, SDA debe mantenerse estable mientras SCL está alto. START y STOP son las excepciones.

**Velocidad:** 100 kHz (estándar) o 400 kHz (rápido). Existen 128 combinaciones de dirección de 7 bits, aproximadamente 112 disponibles para uso ordinario. No se deben repetir direcciones; algunos módulos permiten cambiarlas con A0–A2.

### I2C en ESP32

El ESP32 clásico dispone de dos controladores I2C. Los pines habituales son SDA = GPIO21 y SCL = GPIO22. La capacitancia de pistas y cables limita la distancia (400 pF como límite típico del modo estándar/rápido).

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);

  for (int dir = 8; dir < 120; dir++) {
    Wire.beginTransmission(dir);
    if (Wire.endTransmission() == 0) {
      Serial.printf("Encontrado: 0x%02X\n", dir);
    }
  }
}

void loop() {}
```

**Relación con la semana 5:** el PCF8574 recibe los datos por I2C y los convierte en señales paralelas para el HD44780. Las direcciones habituales de la LCD son 0x27 y 0x3F.

## 4. SPI (Serial Peripheral Interface)

Interfaz síncrona de alta velocidad para memorias, tarjetas SD, lectores RFID y pantallas TFT.

| Señal | Función |
|---|---|
| SCK | Reloj generado por el controlador |
| MOSI / COPI | Datos del controlador al periférico |
| MISO / CIPO | Datos del periférico al controlador |
| CS / SS | Selección del periférico (habitualmente activa en bajo) |

SCK, MOSI y MISO se comparten. Cada periférico utiliza su propia selección CS; para $n$ periféricos normalmente se requieren $3+n$ señales.

### Intercambio de datos

SPI emplea registros de desplazamiento. En cada pulso, controlador y periférico intercambian un bit. Después de 8 pulsos se ha transferido un byte en ambos sentidos.

- Full-duplex, sin bits de inicio o parada añadidos a cada byte.
- Sin dirección ni ACK propios del protocolo.
- Para recibir, el controlador debe generar pulsos de reloj, generalmente enviando un byte de relleno como 0x00 o 0xFF.
- MSB primero es habitual, pero el orden puede configurarse.

### Modos SPI

CPOL define el nivel de reposo de SCK; CPHA determina si se captura el dato en el primer o segundo flanco.

| Modo | CPOL | CPHA | Flanco de captura |
|---|---:|---:|---|
| 0 | 0 | 0 | Subida |
| 1 | 0 | 1 | Bajada |
| 2 | 1 | 0 | Bajada |
| 3 | 1 | 1 | Subida |

El modo y la velocidad deben coincidir con la hoja de datos del periférico.

### SPI en ESP32 clásico

SPI0 y SPI1 están asociados a la memoria flash. SPI2 (HSPI) y SPI3 (VSPI) pueden utilizarse para periféricos externos. Pines VSPI habituales:

| SCK | MISO | MOSI | CS |
|---|---|---|---|
| GPIO18 | GPIO19 | GPIO23 | GPIO5 |

```cpp
#include <SPI.h>

SPI.begin(18, 19, 23, 5);
pinMode(5, OUTPUT);
digitalWrite(5, HIGH);

// Ejemplo genérico de intercambio de un byte.
SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
digitalWrite(5, LOW);
byte recibido = SPI.transfer(0x00);
digitalWrite(5, HIGH);
SPI.endTransaction();
```

> Adaptar el comando, el modo y la frecuencia al dispositivo. En SPI las conexiones MOSI/MISO no se cruzan.

## 5. Comparación y selección

| Característica | UART | I2C | SPI |
|---|---|---|---|
| Señales (sin GND) | 2 | 2 | 3 + CS por dispositivo |
| Reloj | No | Sí | Sí |
| Sentido | Full-duplex | Half-duplex | Full-duplex |
| Destino | Punto a punto | Dirección | CS |
| Confirmación | No | ACK | No |
| Orden habitual | LSB | MSB | MSB |
| Velocidad típica | 9600–115200 bps | 100–400 kHz | Varios MHz |
| Aplicaciones | PC, GPS | LCD, sensores | SD, TFT, memorias |

