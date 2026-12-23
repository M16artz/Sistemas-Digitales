# Sistemas Digitales — Semana 8

## 1. Sistemas operativos de tiempo real (RTOS)

Un **RTOS (Real-Time Operating System)** administra tareas y recursos de un sistema embebido, procurando que las operaciones respondan dentro de plazos definidos.

**Tiempo real no significa simplemente rapidez:** importa saber cuándo se obtendrá una respuesta y si cumple su plazo.

| Tipo | Característica | Ejemplo |
|---|---|---|
| Hard real-time | Incumplir un plazo implica un fallo inaceptable | Control crítico de seguridad |
| Firm real-time | Un resultado tardío pierde su utilidad | Procesamiento de una trama caducada |
| Soft real-time | El retraso reduce calidad, pero se tolera | Actualización de una LCD |

## 2. Programa secuencial frente a RTOS

En un programa secuencial, el microcontrolador realiza las operaciones en un orden fijo. Una espera bloqueante puede impedir la atención oportuna de otras actividades.

```text
Programa secuencial:  Leer sensor → Esperar → Mostrar → Repetir
RTOS:                 Tarea sensor  ─┐
                      Tarea alarma  ─┼→ Planificador → CPU
                      Tarea pantalla─┘
```

| Sin RTOS (superloop) | Con RTOS |
|---|---|
| Un bucle principal | Múltiples tareas independientes |
| Temporización manual | Planificador y temporizadores |
| Coordinación explícita | Mecanismos de sincronización |
| Menor sobrecarga | Más organización, pero consume memoria |

Un programa con `millis()` e interrupciones puede atender varias actividades sin RTOS. Su conveniencia depende de la complejidad del sistema.

## 3. Concepto de tarea

Una tarea es una unidad de ejecución que tiene código, prioridad, contexto de CPU y memoria de pila. Puede ejecutarse periódicamente o reaccionar ante un evento.

- **Periódica:** toma una muestra cada 100 ms.
- **Esporádica:** se activa ante la llegada de un dato.
- **Aperiódica:** responde a una petición sin intervalo fijo.

### Estados

```text
READY   → RUNNING   : el planificador selecciona la tarea
RUNNING → READY     : cede CPU o es desplazada
RUNNING → BLOCKED   : espera un evento o tiempo
BLOCKED → READY     : recibe el evento o vence la espera
SUSPENDED → READY   : reanudación explícita
```

| Estado | Descripción |
|---|---|
| Running | Está usando un núcleo de CPU |
| Ready | Puede ejecutarse, espera que el planificador la seleccione |
| Blocked | Espera un tiempo, dato o evento |
| Suspended | Detenida explícitamente hasta que se reanude |

## 4. Planificador (scheduler)

Decide qué tarea lista debe ocupar la CPU. El cambio de contexto guarda el estado de una tarea y restaura el de otra para continuar su ejecución.

- **Cooperativo:** una tarea entrega voluntariamente la CPU.
- **Preventivo (preemptive):** una tarea lista de mayor prioridad puede desplazar a otra de menor prioridad.
- **Round Robin:** alterna tareas de igual prioridad mediante intervalos de CPU, si se configura el reparto temporal.

**Tick:** interrupción periódica que sirve como referencia temporal al sistema operativo.

$$T_{tick}=\frac{1}{f_{tick}}$$

Ejemplo: con 1000 Hz, el tick dura 1 ms; con 100 Hz, dura 10 ms. La frecuencia real depende de la configuración.

## 5. Parámetros temporales

| Símbolo | Significado |
|---|---|
| $C_i$ | Tiempo de ejecución en el peor caso |
| $T_i$ | Periodo de activación |
| $D_i$ | Plazo relativo (deadline) |
| $R_i$ | Tiempo de respuesta desde la activación hasta finalizar |

Una tarea cumple su deadline si $R_i\leq D_i$.

El **jitter** es la variación temporal en la ejecución de una actividad periódica. El tiempo de respuesta incluye esperas, interrupciones y ejecución.

### Utilización de CPU

En un modelo monoprocesador de tareas periódicas:

$$U=\sum_{i=1}^{n}\frac{C_i}{T_i}$$

| Tarea | $C_i$ | $T_i$ | Utilización |
|---|---:|---:|---:|
| Sensor | 2 ms | 100 ms | 2 % |
| Alarma | 1 ms | 20 ms | 5 % |
| LCD | 8 ms | 500 ms | 1.6 % |

$$U=0.02+0.05+0.016=0.086=8.6\%$$

El resultado es una estimación ideal de carga; tener $U<1$ por sí solo no garantiza que se cumplan todos los plazos.

## 6. Aplicación al ESP32

El monitoreo de temperatura estudiado anteriormente puede dividirse en tareas, cada una con una frecuencia adecuada:

| Tarea | Periodo de ejemplo | Prioridad relativa |
|---|---:|---|
| Leer sensor y filtrar | 100 ms | Media |
| Evaluar alarma | 20 ms | Alta |
| Actualizar LCD | 500 ms | Baja |

La alarma usa una lectura disponible; su periodo de comprobación no mejora por sí mismo la frecuencia de adquisición del sensor.

**Ventajas:** separación de responsabilidades, atención a eventos y menor dependencia de una única función `loop()`.

**Limitaciones:** consumo de memoria, competencia por recursos, necesidad de sincronización y ausencia de garantías temporales si no se diseñan y comprueban los plazos.