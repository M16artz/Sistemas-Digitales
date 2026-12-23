# Sistemas Digitales — Semana 9

## 1. Procesos y threads

Un **programa** es un conjunto de instrucciones almacenadas. Un **proceso** es una instancia de un programa en ejecución, normalmente con su propio espacio de memoria y recursos. Un **thread (hilo)** es una unidad de ejecución dentro de un proceso.

| Característica | Proceso | Thread |
|---|---|---|
| Memoria | Espacio de direcciones normalmente independiente | Comparte memoria con otros hilos del proceso |
| Estado | Recursos propios del proceso | Registros, contador de programa y pila propios |
| Comunicación | Mecanismos entre procesos | Memoria compartida o mecanismos de comunicación |
| Creación/cambio | Generalmente mayor costo | Generalmente menor costo |

En un microcontrolador con FreeRTOS se trabaja principalmente con **tareas**, similares a hilos de ejecución que comparten el espacio de memoria; no son procesos separados como en un sistema operativo de escritorio.

## 2. Concurrencia y paralelismo

- **Concurrencia:** varias actividades avanzan durante un mismo intervalo, aunque se turnen en un núcleo.
- **Paralelismo:** varias actividades se ejecutan físicamente al mismo tiempo, en distintos núcleos.

```text
Concurrencia (1 núcleo):
CPU:  [A][B][A][B][A]

Paralelismo (2 núcleos):
CPU0: [A][A][A][A][A]
CPU1: [B][B][B][B][B]
```

El ESP32 clásico suele contar con dos núcleos, según modelo y configuración. Esto permite paralelismo, pero también introduce riesgos al compartir recursos.

## 3. Conceptos de planificación

El scheduler selecciona tareas listas con base en una política de planificación. 

| Política | Criterio de selección |
|---|---|
| FCFS/FIFO | Orden de llegada |
| SJF | Menor tiempo de ejecución estimado |
| Round Robin | Turnos de duración definida |
| Prioridad fija | Mayor prioridad asignada |
| Rate Monotonic (RM) | Menor periodo = mayor prioridad |
| Earliest Deadline First (EDF) | Plazo absoluto más próximo |

RM y EDF son políticas de análisis de tiempo real. FreeRTOS utiliza normalmente planificación preventiva por prioridades fijas, no EDF de manera predeterminada.

### Ejemplo de planificación

Se consideran dos tareas que llegan en el instante 0, en un núcleo:

| Tarea | Duración | Prioridad |
|---|---:|---:|
| A | 4 ms | 1 |
| B | 2 ms | 2 |

Con prioridad fija y un número mayor como prioridad mayor:

```text
Tiempo (ms): 0       2               6
CPU:         |--- B ---|------ A ------|
```

B termina a los 2 ms y A a los 6 ms. Si llegara otra tarea de mayor prioridad mientras A se ejecuta, podría interrumpirla con planificación preventiva.

### Métricas

- Tiempo de respuesta: $R=t_{fin}-t_{llegada}$ (respuesta hasta completar).
- Tiempo de espera: $W=R-C$ en un modelo simple, sin bloqueos de E/S.
- Tiempo de retorno (turnaround): tiempo desde la llegada hasta la finalización.

En planificación general también se denomina tiempo de primera respuesta al intervalo desde la llegada hasta la primera ejecución; no debe confundirse con el tiempo hasta finalizar.

Para el ejemplo: $R_B=2$ ms, $R_A=6$ ms y $W_A=6-4=2$ ms.

## 4. Comunicación y recursos compartidos

Dos tareas pueden acceder simultáneamente al mismo dato o periférico.

```cpp
contador++;  // Leer, incrementar y escribir
```

Esta operación no es necesariamente atómica. Si dos tareas leen el mismo valor antes de escribir, pueden perderse incrementos.

- **Condición de carrera:** el resultado depende del orden de ejecución.
- **Sección crítica:** parte de código que accede a un recurso compartido.
- **Exclusión mutua:** impide que varias tareas accedan al recurso protegido al mismo tiempo.

| Mecanismo | Función |
|---|---|
| Mutex | Proteger un recurso compartido de acceso concurrente |
| Semáforo | Señalizar eventos o controlar recursos disponibles |
| Queue (cola) | Transferir datos entre tareas |
| Notificación de tarea | Enviar una señal ligera a una tarea concreta |

> `volatile` no vuelve atómica una operación ni garantiza exclusión mutua.

## 5. Problemas de planificación y sincronización

- **Starvation (inanición):** una tarea permanece lista, pero otras impiden que consiga CPU.
- **Deadlock (interbloqueo):** dos o más tareas esperan recursos que otras mantienen.
- **Inversión de prioridad:** una tarea de prioridad alta espera un recurso en poder de una tarea de prioridad baja.

La herencia de prioridad de un mutex puede reducir la inversión de prioridad: la tarea de menor prioridad recibe temporalmente una prioridad efectiva más alta para liberar el recurso.

## 6. Aplicación en sistemas embebidos

En el monitor de temperatura, las tareas de adquisición, alarma y visualización requieren intercambiar el dato medido.

```text
Tarea sensor → Dato de temperatura → Tarea alarma
                       └───────────→ Tarea LCD
```

Una solución consiste en transferir lecturas con colas o proteger una variable compartida mediante un mutex. Si varios componentes usan I2C, conviene coordinar el acceso al bus.