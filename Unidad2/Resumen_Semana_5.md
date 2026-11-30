# Sistemas Digitales — Semana 5

## 1. Procesamiento digital de señales (DSP)

- **Señal analógica:** varía continuamente, como el voltaje de un sensor.
- **Señal digital:** representa información mediante valores discretos.
- **ADC:** convierte voltajes analógicos en códigos numéricos.
- **DSP:** procesa esos números para escalar, filtrar y tomar decisiones.

```text
Temperatura → LM35 → Voltaje → ADC → Código → LED/LCD
```

**Idea clave:** el ESP32 no mide grados directamente; mide el voltaje producido por el sensor y lo interpreta mediante código.

## 2. Muestreo

Consiste en medir una señal cada cierto tiempo. Cada medición es una muestra $x[n]$.

- $T_s$: periodo entre muestras, en segundos.
- $f_s$: frecuencia de muestreo, en Hz.

$$f_s=\frac{1}{T_s},\qquad T_s=\frac{1}{f_s}$$

**Ejemplo:** medir cada 100 ms equivale a $T_s=0.1$ s y $f_s=10$ Hz.

### Nyquist y aliasing

Para una señal limitada en banda, se debe muestrear a una frecuencia superior al doble de su máxima frecuencia:

$$f_s>2f_{max}$$

El **aliasing** ocurre cuando se mide demasiado lento y una señal rápida parece más lenta, como una rueda que aparenta girar hacia atrás en un video.

$$f_{alias}=|f-kf_s|$$

Se elige el entero $k$ que minimiza el resultado.

**Ejemplo:** una señal de 3 Hz muestreada a 4 Hz aparenta tener una frecuencia de $|3-4|=1$ Hz. Para evitarlo se puede muestrear a 10 Hz.

> El aliasing implica pérdida de información; promediar posteriormente no recupera la señal original.

## 3. Cuantización y resolución

Cuantizar es asignar cada muestra a un nivel disponible, como redondear una medida con una regla.

$$L=2^N,\qquad D_{max}=2^N-1$$

| Bits | Niveles | Códigos |
|---:|---:|---|
| 3 | 8 | 0–7 |
| 10 | 1024 | 0–1023 (Arduino UNO) |
| 12 | 4096 | 0–4095 (ESP32) |

El **LSB** representa el tamaño de un escalón:

$$LSB=\frac{V_{FS}}{2^N}$$

Ejemplo ideal del ESP32 a 0 dB: $1100/4096\approx0.269$ mV. El error ideal de redondeo es como máximo $\pm LSB/2$, sin saturación.

**ADC SAR:** determina los bits mediante comparaciones sucesivas. Ejemplo con 3 bits y entrada de 5.3 escalones: compara con 4 (sí), 6 (no) y 5 (sí). Resultado: `101` = 5.

> Muestreo = discretizar tiempo. Cuantización = discretizar amplitud. Resolución = distinguir cambios pequeños. Exactitud = acercarse al valor real. Más bits no garantizan más exactitud.

## 4. ADC del ESP32

En el ESP32 clásico, ADC1 (GPIO32–39) funciona con Wi-Fi; ADC2 presenta conflictos con Wi-Fi. En la práctica se usa **GPIO34**, solo de entrada.

### Atenuación

Amplía el rango de voltajes medibles, como alejar el zoom de una cámara.

| Atenuación | Rango confiable indicado en clase |
|---|---|
| 0 dB | 100–950 mV |
| 2.5 dB | 100–1250 mV |
| 6 dB | 150–1750 mV |
| 11 dB | 150–3100 mV |

Elegir la menor atenuación que cubra el rango esperado. Para el LM35 en el aula: 0 dB; para una señal de 1.5 V: 6 dB. Los rangos dependen del chip y la calibración.

```cpp
analogRead(34);           // Código crudo (0–4095 a 12 bits)
analogReadMilliVolts(34); // Voltaje calibrado en mV
```

**Ruido:** fluctuaciones de lectura aunque la magnitud real no cambie. Se puede reducir promediando muestras o mediante un condensador de 100 nF cerca del ADC, verificando la estabilidad del circuito.

> La referencia interna nominal de 1.1 V no es la alimentación de 3.3 V. La atenuación no permite conectar 5 V a un GPIO.

## 5. Sensor LM35

Produce 10 mV por cada grado Celsius:

$$V_{mV}=10T,\qquad T=\frac{V_{mV}}{10}$$

Ejemplos: 250 mV = 25 °C; 400 mV = 40 °C.

| LM35 | ESP32 |
|---|---|
| +Vs | VIN/5 V |
| Vout | GPIO34 |
| GND | GND |

Requiere al menos 4 V según el material. Verificar el patillaje antes de alimentar. Con 0 dB, el rango confiable indicado equivale a 10–95 °C.

```cpp
float temperatura = analogReadMilliVolts(34) / 10.0f;
```

**Ojo:** `213 / 10` da 21 por división entera; `213 / 10.0` da 21.3.

## 6. Filtrado: media móvil

Promedia las últimas $N$ muestras para reducir el ruido.

$$y[n]=\frac{1}{N}\sum_{i=0}^{N-1}x[n-i]$$

Ejemplo: 25, 25.2, 26, 24.8 y 25 °C → promedio de 25.2 °C.

**Búfer circular:** reemplaza la muestra más antigua por la nueva sin volver a sumar todo el arreglo.

$$S_{nuevo}=S_{anterior}-x_{viejo}+x_{nuevo}$$

Ejemplo: `[20,21,22]` → entra 23 → suma = 63 − 20 + 23 = 66 → promedio = 22.

- Índice circular: `(indice + 1) % N`.
- Al inicio, dividir por las muestras realmente recibidas.
- Ventana aproximada: $NT_s$. Con 10 muestras cada 0.1 s, se renueva en aproximadamente 1 s.

> Más muestras = menos ruido, pero respuesta más lenta. La renovación de la ventana no es lo mismo que el retardo de grupo, $(N-1)T_s/2$.

## 7. Histéresis

Evita que una alarma parpadee cuando la temperatura oscila alrededor de un umbral. Utiliza dos límites y conserva el estado anterior entre ellos.

```cpp
if (temperatura >= 28) alarma = true;
else if (temperatura <= 26) alarma = false;
```

Ejemplo: 27 → 28 → 27 → 26 °C produce apagado → encendido → encendido → apagado (estado inicial apagado).

**Idea clave:** a 27 °C la alarma puede estar encendida o apagada, dependiendo de lo ocurrido antes.

---

## 8. Pantalla LCD 16×2

Tiene 16 columnas, 2 filas y 32 casillas. Cada carácter se dibuja en una matriz de 5×8 puntos. El controlador **HD44780** interpreta los códigos enviados por el ESP32 y dibuja las letras.

- Coordenadas: columnas 0–15, filas 0–1.
- ASCII: `A` = 65 = `01000001`; `'5'` = 53, no 5.
- `print(5)` convierte el número en texto; `write(5)` envía el código directamente.

| Memoria | Función |
|---|---|
| CGROM | Formas de caracteres de fábrica |
| DDRAM | Qué carácter aparece en cada posición |
| CGRAM | Hasta 8 caracteres personalizados |

**Para entender:** DDRAM es la pizarra; CGROM y CGRAM indican cómo dibujar los caracteres.

## 9. Conexión directa

| Pines LCD | Función |
|---|---|
| VSS, VDD | Alimentación |
| V0 | Contraste |
| RS | 0 = comando; 1 = dato |
| R/W | Lectura/escritura; GND para escribir |
| E | Pulso de transferencia |
| D0–D7 | Datos |
| A, K | Luz de fondo |

Para escribir `A`: RS = 1, enviar 65 y generar un pulso E.

**Modo de 4 bits:** divide el byte en dos mitades. `01000001` se envía como `0100` y `0001`, cada una con su pulso E. Usa 6 GPIO (RS, E y D4–D7).

## 10. Comunicación I2C

El módulo **PCF8574** traduce mensajes I2C a las señales paralelas del HD44780.

- SDA: datos (GPIO21).
- SCL: reloj (GPIO22).
- Direcciones habituales: `0x27` o `0x3F`; verificar con un escáner I2C.
- Alimentación: GND común y VCC según el módulo, normalmente 5 V.

| Característica | Directa | I2C |
|---|---|---|
| GPIO | 6 | 2 |
| Cables (esquema básico) | ≈12 | 4 |
| Contraste | Potenciómetro externo | Ajuste del módulo |

> **Precaución:** si SDA/SCL tienen pull-ups a 5 V, usar un conversor bidireccional de niveles 3.3/5 V. Los GPIO del ESP32 no toleran 5 V.

## 11. Programación de la LCD

La librería `LiquidCrystal_I2C` gestiona las señales internas.

```cpp
LiquidCrystal_I2C lcd(0x27, 16, 2);
lcd.init();              // Inicializar
lcd.backlight();         // Encender luz
lcd.setCursor(0, 0);     // Columna, fila
lcd.print("Temp:");      // Escribir texto
```

- `lcd.clear()`: borra todo; evitar en cada vuelta del `loop()` porque parpadea.
- `lcd.noBacklight()`: apaga la iluminación y reduce consumo.
- `lcd.createChar()` y `lcd.write()`: permiten crear y mostrar símbolos propios, como °.

**Buena práctica:** escribir etiquetas fijas en `setup()` y actualizar los valores en `loop()`. Si `25.10` cambia a `9.5`, sobrescribir con `9.5  ` para no dejar dígitos anteriores.

```text
|Temp: 21.3 C    |
|Alarma: NO      |
```