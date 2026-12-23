# Sistemas Digitales — Semana 10

## 1. Introducción a FreeRTOS

FreeRTOS es un núcleo de sistema operativo de tiempo real orientado a microcontroladores. Proporciona planificación de tareas, temporización, sincronización y comunicación.

- Utiliza tareas con prioridades configurables.
- Permite suspender, reanudar o bloquear tareas.
- Administra el tiempo de CPU mediante un planificador.
- Ofrece colas, semáforos, mutex y notificaciones.

En el entorno Arduino para ESP32, FreeRTOS ya forma parte del sistema: no es necesario instalar un sistema operativo adicional ni iniciar manualmente el planificador.

## 2. Estructura de una tarea

Una tarea normalmente contiene un bucle infinito con periodos de ejecución y espera. Si debe terminar, se elimina mediante `vTaskDelete(NULL)`; no debe retornar normalmente de su función.

```cpp
void tarea(void *parametro) {
  for (;;) {
    // Operaciones de la tarea.
    vTaskDelay(pdMS_TO_TICKS(100));
  }
}
```

### Creación de tareas

```cpp
xTaskCreate(tarea, "Sensor", 2048, NULL, 2, NULL);
```

| Parámetro | Función |
|---|---|
| tarea | Función que ejecutará |
| "Sensor" | Nombre para identificación |
| 2048 | Tamaño de pila |
| NULL | Parámetro de entrada |
| 2 | Prioridad de ejecución |
| NULL | Handle opcional para controlar la tarea |

En ESP-IDF/Arduino ESP32 el tamaño de pila de estas funciones se indica en bytes, a diferencia de las palabras utilizadas en FreeRTOS convencional.

El valor de retorno se puede comparar con `pdPASS` para verificar si la tarea se creó correctamente.

## 3. Prioridades y planificación

La tarea lista con mayor prioridad tiene preferencia en un núcleo compatible. Un número mayor representa mayor prioridad; 0 es la prioridad mínima.

- Las tareas bloqueadas no compiten por CPU mientras esperan el evento o tiempo correspondiente.
- Tareas de igual prioridad pueden repartir el tiempo de CPU según la configuración.
- Una tarea de prioridad alta que nunca se bloquea puede impedir la ejecución de tareas menos prioritarias.

### Ejemplo de preempción

```text
t (ms):     0         3     4               8
Prioridad 1:|--- A ---|     |------ A ------|
Prioridad 3:          |--B--|
```

La tarea A se ejecuta hasta que B queda lista; B la interrumpe. Cuando B termina o se bloquea, A continúa.

## 4. Control del tiempo

| Función | Utilidad |
|---|---|
| `pdMS_TO_TICKS(ms)` | Convierte milisegundos a ticks |
| `vTaskDelay(ticks)` | Bloquea la tarea por un intervalo relativo |
| `vTaskDelayUntil(&ultimo, ticks)` | Mantiene activaciones periódicas respecto a una referencia |
| `xTaskGetTickCount()` | Obtiene el contador de ticks |

Una espera relativa se suma al tiempo de ejecución. Por ejemplo, una tarea que tarda 5 ms en trabajar y espera 100 ms tiene un ciclo aproximado de 105 ms (sin considerar otras demoras).

```cpp
void tareaPeriodica(void *p) {
  TickType_t ultimo = xTaskGetTickCount();
  for (;;) {
    // Adquirir dato.
    vTaskDelayUntil(&ultimo, pdMS_TO_TICKS(100));
  }
}
```

Esta forma evita acumular el tiempo de trabajo sobre el periodo objetivo. Si la tarea tarda demasiado o sufre interferencias, puede incumplir su plazo.

## 5. Ejemplo: dos tareas concurrentes en ESP32

Una tarea cambia el estado de un LED cada 500 ms; otra lee el ADC cada 100 ms y envía los datos al Monitor Serie. Utilizan recursos diferentes.

```cpp
#include <Arduino.h>
#include <freertos/FreeRTOS.h>
#include <freertos/task.h>

const int LED = 25;
const int SENSOR = 34;

void tareaLed(void *p) {
  bool estado = false;
  TickType_t ultimo = xTaskGetTickCount();

  for (;;) {
    estado = !estado;
    digitalWrite(LED, estado);
    vTaskDelayUntil(&ultimo, pdMS_TO_TICKS(500));
  }
}

void tareaSensor(void *p) {
  TickType_t ultimo = xTaskGetTickCount();

  for (;;) {
    float temperatura = analogReadMilliVolts(SENSOR) / 10.0f;
    Serial.printf("Temperatura: %.1f C\n", temperatura);
    vTaskDelayUntil(&ultimo, pdMS_TO_TICKS(100));
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  analogReadResolution(12);
  analogSetPinAttenuation(SENSOR, ADC_0db);

  if (xTaskCreate(tareaLed, "LED", 2048, NULL, 1, NULL) != pdPASS)
    Serial.println("Error al crear tarea LED");

  if (xTaskCreate(tareaSensor, "Sensor", 4096, NULL, 2, NULL) != pdPASS)
    Serial.println("Error al crear tarea sensor");
}

void loop() {
  vTaskDelay(pdMS_TO_TICKS(1000));
}
```

La tarea Sensor funciona con una prioridad superior, pero se bloquea entre lecturas. La tarea LED también tiene intervalos de espera, de modo que no ocupa la CPU innecesariamente.

**Nota:** ejemplo propuesto para estudiar planificación, no evidencia de una práctica ejecutada. Se debe ajustar el circuito y verificar la ejecución real.

## 6. Afinidad de núcleo en ESP32

En el ESP32 de dos núcleos, ESP-IDF FreeRTOS puede ejecutar tareas en núcleos compatibles.

```cpp
xTaskCreatePinnedToCore(tareaLed, "LED", 2048,
                        NULL, 1, NULL, 0);
```

El último parámetro selecciona el núcleo. Se puede usar `tskNO_AFFINITY` para permitir ejecución en cualquier núcleo disponible. No se debe asumir que un modelo ESP32 siempre dispone de dos núcleos.

## 7. Buenas prácticas

- Asignar prioridades según necesidades temporales, no según la longitud del código.
- Alternar ejecución y bloqueo para evitar monopolizar la CPU.
- Medir uso de pila y tiempos reales antes de reducir márgenes.
- No utilizar esperas activas innecesarias.
- Coordinar el acceso a datos y periféricos compartidos.
- Evitar realizar operaciones largas dentro de una interrupción; notificar a una tarea cuando corresponda.
- Comprobar que periodos y deadlines se cumplen bajo carga.
