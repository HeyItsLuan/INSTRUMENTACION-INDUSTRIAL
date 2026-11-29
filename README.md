# Pesa Digital Portátil con Galga Extensiométrica Casera

Diseño, caracterización e implementación de un sistema de medición de peso en gramos (`[g]`) de bajo costo. El proyecto abarca desde la fabricación artesanal de un sensor piezoresistivo (galga extensiométrica de grafito) hasta el diseño de su etapa de acondicionamiento analógico a `3.3 V`, la adquisición y emulación digital en una **Raspberry Pi Pico W** y la visualización en tiempo real en una pantalla OLED.

<p align="center">
  <img src="images/montaje_final.jpg" alt="Montaje final de la pesa digital" width="500">
</p>

---

## Tabla de Contenidos
1. [Descripción y Arquitectura del Sistema](#1-descripción-y-arquitectura-del-sistema)
2. [Diseño y Fabricación del Sensor Casero](#2-diseño-y-fabricación-del-sensor-casero)
3. [Etapa de Acondicionamiento Analógico](#3-etapa-de-acondicionamiento-analógico)
4. [Etapa de Emulación y Visualización](#4-etapa-de-emulación-y-visualización)
5. [Implementación Física](#5-implementación-física)
6. [Caracterización Experimental y Análisis de Resultados](#6-caracterización-experimental-y-análisis-de-resultados)
7. [Cálculo de Resolución, Exactitud, Precisión y Sensibilidad](#7-cálculo-de-resolución-exactitud-precisión-y-sensibilidad)
8. [Especificaciones Finales del Dispositivo](#8-especificaciones-finales-del-dispositivo)
9. [Cómo Replicar el Proyecto](#9-cómo-replicar-el-proyecto)

---

## 1. Descripción y Arquitectura del Sistema

El objetivo del sistema es medir masas en el rango de `0 g` a `110 g` utilizando una cadena de medición completa:

> **Galga Casera** ➔ **Puente de Wheatstone** ➔ **Seguidores + Restador (`LM324AD`)** ➔ **Amplificador (`MC332002`)** ➔ **ADC 12-bit (`Pico W`)** ➔ **OLED 128x64**

Toda la electrónica analógica opera con una única alimentación de **`3.3 V`** suministrada directamente por la Raspberry Pi Pico W (alimentada a su vez por una batería LiPo de `3.7 V` / `2000 mAh`), lo que garantiza portabilidad total y protege los pines del ADC frente a sobrevoltajes.

---

## 2. Diseño y Fabricación del Sensor Casero

El sensor replica el principio físico de una galga extensiométrica: al someterse a flexión por efecto de una masa, las pistas conductoras se elongan y su resistencia eléctrica aumenta.

* **Sustrato y pistas:** Se utilizó lija de referencia `P100` como superficie abrasiva para depositar grafito mediante un lápiz, trazando un patrón de serpentín (caminos resistivos en serie) que maximiza el cambio de resistencia ante deformaciones pequeñas.
* **Soporte mecánico:** La lija se adhirió a una tarjeta plástica flexible para permitir la deflexión y asegurar el retorno elástico a su estado inicial al retirar el peso.
* **Aislamiento:** Se cubrió la superficie con cinta aislante para fijar el grafito, evitar su desgaste y prevenir alteraciones en la resistencia por contacto directo con los objetos medidos.
* **Respuesta base:** En estado estacionario (`0 g`) la galga presenta una resistencia de **`23.500 kΩ`**, alcanzando **`24.402 kΩ`** a `100 g` y **`24.428 kΩ`** a `110 g`.

<p align="center">
  <img src="images/galga_casera.jpg" alt="Galga extensiométrica casera y aislada" width="600">
</p>

---

## 3. Etapa de Acondicionamiento Analógico

El acondicionamiento transforma las variaciones de resistencia en una señal de voltaje lineal, referenciada a tierra y escalada para el ADC del microcontrolador.

### 3.1. Puente de Wheatstone
Se implementó un puente de Wheatstone de un cuarto de puente (único sensor activo **R₄**). Para maximizar la sensibilidad se definió una relación de puente **K ≈ 1**, seleccionando **R₃** lo más cercana posible a la resistencia en reposo de la galga (**R₄₀ ≈ 23 kΩ**) para reducir el nivel de pedestal inicial:

* **R₁ = R₂ = 22 kΩ** y **R₃ ≈ R₄₀ ≈ 23 kΩ**
* **K = R₁ / R₃ = 22 kΩ / 23 kΩ ≈ 0.956**

<p align="center">
  <img src="images/puente_wheatstone.png" alt="Puente de Wheatstone aplicado a la galga" width="500">
</p>

### 3.2. Acople de Impedancias (`LM324AD`)
Para evitar que las etapas posteriores carguen el puente de Wheatstone, se conectaron dos seguidores de voltaje en los nodos **Vₐ⁺** y **Vₐ⁻**. Se eligió el amplificador operacional cuádruple **`LM324AD`** por dos razones técnicas:
1. Permite trabajar con tensiones cercanas al riel negativo (`0 V`) sin verse limitado por **Vₒₗ**.
2. Al integrar cuatro operacionales en un mismo encapsulado, los voltajes de *offset* de entrada son muy similares entre canales y se cancelan mutuamente en la etapa diferencial siguiente.

### 3.3. Etapa Diferencial / Multientradas Universal (`LM324AD`)
La salida del puente (**Vₐ = Vₐ⁺ − Vₐ⁻**) es flotante y debe referenciarse a tierra. Se diseñó un amplificador diferencial con ganancia unitaria:

* **Vₒ(Multientradas) = 1 · Vₐ⁺ − 1 · Vₐ⁻**

Para cumplir la condición de balance de ganancias en el nodo no inversor (**A⁺ = A⁻ + 1**), se compensó con una resistencia adicional a tierra (`0 V`):

* **Vₒ(Multientradas) = 1(Vₐ⁺) − 1(Vₐ⁻) + 1(0 V)**
* **R_f / R₁ = R_f / R₂ = R_f / R₃ = 1** ➔ **R₁ = R₂ = R₃ = R_f = 20 kΩ**

El cuarto operacional disponible del `LM324AD` se configuró como seguidor de voltaje a la salida de esta etapa para acoplar impedancias con el amplificador final.

### 3.4. Etapa de Amplificación Rail-to-Rail (`MC332002`)
Dado que la señal diferencial del puente es del orden de decenas de milivoltios, se añadió un amplificador no inversor con ganancia teórica **G = 11**. Se utilizó el operacional *rail-to-rail* **`MC332002`** alimentado a `3.3 V` y `0 V` para aprovechar toda la ventana de tensión del ADC sin recortes en **Vₒₕ** ni **Vₒₗ**:

* **Vₒ(Amplificado) = Vₒ(Multientradas) · (1 + R_f / R₁)**
* **1 + (R_f / R₁) = 11** ➔ **R_f / R₁ = 10**

Se implementó con valores comerciales de **R_f = 51 kΩ** y **R₁ = 5.1 kΩ**.

### 3.5. Esquemático Completo del Acondicionador

<p align="center">
  <img src="images/esquematico_acondicionador.png" alt="Esquemático completo del acondicionador" width="750">
</p>

> La simulación completa en NI Multisim está disponible en el repositorio: [`ProyectoFinalInstrumentacionIndustrialDisenio.ms14`](ProyectoFinalInstrumentacionIndustrialDisenio.ms14).

---

## 4. Etapa de Emulación y Visualización

### 4.1. Procesamiento en Raspberry Pi Pico W
El ADC de la Raspberry Pi Pico W cuenta con una resolución nativa de **12 bits** (`0` a `4095`), aunque MicroPython escala la lectura a un entero de 16 bits (`0` a `65535` mediante `read_u16()`). Con una referencia de `3.3 V`, la resolución de voltaje es:

* **Resolución ADC = V_ref / (2¹² − 1) = 3.3 V / 4095 ≈ 0.8 mV**

A partir de la recta de calibración obtenida experimentalmente a la salida del acondicionador:

* **Vₒ(Acondicionador) = 0.00285 · (Gramos) + 0.802**

Se despeja la ecuación inversa (emulador) para convertir la lectura de voltaje a gramos, incorporando una variable de **Tara** activada por pulsador para fijar el cero en cualquier momento:

* **Gramos = ((Vₒ(Acondicionador) − 0.802) / 0.00285) − Tara**

### 4.2. Interfaz de Visualización y Pinout
El peso calculado se muestra con 3 cifras decimales en una pantalla **OLED 1.3" 128x64 I2C** (controlador `SSD1306`), actualizando la lectura cada `0.5 s`.

<p align="center">
  <img src="images/EmuladorGalgaCasera.jpg" alt="Diagrama de conexión en Fritzing" width="700">
</p>

| Componente | Señal / Pin del Módulo | Pin en Raspberry Pi Pico W |
| :--- | :--- | :--- |
| **Alimentación Acondicionador** | `VCC` / `GND` | `3V3(OUT)` (Pin 36) / `GND` (Pin 38) |
| **Pantalla OLED (I2C0)** | `SCL` | `GP17` (Pin 22) |
| **Pantalla OLED (I2C0)** | `SDA` | `GP16` (Pin 21) |
| **Botón de Tara** | Pin 1 / Pin 2 | `GP22` (Pin 29) / `GND` (Pin 33) |
| **Entrada Analógica** | `Vo_Amplificado` | `GP28 / ADC2` (Pin 34) |

---

## 5. Implementación Física

El sistema se montó sobre una base rígida que sujeta un extremo de la galga en voladizo (permitiendo la flexión libre al colocar masas en el extremo opuesto), conectando las pistas de grafito mediante pinzas caimán hacia la protoboard de acondicionamiento y la placa del microcontrolador.

<p align="center">
  <img src="images/base_y_protoboard.jpg" alt="Base mecánica y circuito de acondicionamiento" width="650">
</p>

---

## 6. Caracterización Experimental y Análisis de Resultados

### 6.1. Caracterización por Etapas (0 g – 110 g)
Se realizaron barridos de carga con masas patrón de `0 g` a `110 g` en pasos de `10 g`, registrando la resistencia de la galga, la salida diferencial del puente y la salida final amplificada:

| Peso [g] | Masa [kg] | Resistencia Galga [kΩ] | Voltaje Puente [mV] | Voltaje Amplificado [V] |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0.00 | 23.500 | 18.55 | 0.802 |
| 10 | 0.01 | 23.548 | 21.80 | 0.829 |
| 20 | 0.02 | 23.622 | 25.52 | 0.852 |
| 30 | 0.03 | 23.722 | 29.59 | 0.891 |
| 40 | 0.04 | 23.807 | 34.21 | 0.924 |
| 50 | 0.05 | 23.888 | 35.27 | 0.939 |
| 60 | 0.06 | 23.944 | 39.13 | 0.972 |
| 70 | 0.07 | 24.050 | 41.15 | 1.009 |
| 80 | 0.08 | 24.141 | 45.32 | 1.040 |
| 90 | 0.09 | 24.320 | 49.97 | 1.065 |
| 100 | 0.10 | 24.402 | 51.52 | 1.075 |
| 110 | 0.11 | 24.428 | 55.21 | 1.112 |

**Modelos lineales obtenidos por regresión:**
* **Sensor:** `R [kΩ] = 0.00897 · (Peso [g]) + 23.5`
* **Puente de Wheatstone:** `V_puente [mV] = 0.33 · (Peso [g]) + 19.1`
* **Salida Amplificada:** `V_amp [V] = 0.00285 · (Peso [g]) + 0.802`
* **Relación de Amplificación real:** `V_amp [mV] = 8.59 · (V_puente [mV]) + 639`

> *Nota:* La ganancia real medida (`8.59`) difiere de la teórica (`11`) debido a tolerancias de los resistores, resistencias de contacto en la protoboard y derivas térmicas, lo cual queda completamente absorbido al calibrar el emulador con la curva experimental final.

<p align="center">
  <img src="images/graficas_caracterizacion.png" alt="Gráficas de caracterización lineal" width="700">
</p>

### 6.2. Comportamiento Dinámico (Histéresis Mecánica)
Debido a las propiedades viscoelásticas de la tarjeta plástica usada como soporte, se caracterizaron los tiempos de respuesta del sensor:

| Parámetro Dinámico | Tiempo [s] |
| :--- | :---: |
| **Tiempo de estabilidad de medición** | `56 s` |
| **Tiempo de recuperación a punto cero** | `114 s` |

---

## 7. Cálculo de Resolución, Exactitud, Precisión y Sensibilidad

### 7.1. Resolución del Sistema
Evaluando un incremento mínimo de un paso del ADC (`0.8 mV`) sobre el punto de operación de `90 g` (**V_amp = 1065 mV**):

1. **V_amp' = 1065 mV + 0.8 mV = 1065.8 mV**
2. **V_puente' = (1065.8 − 639) / 8.59 ≈ 49.68 mV**
3. **Peso' = (49.68 − 19.1) / 0.33 ≈ 92.68 g**
4. **Resolución = 92.68 g − 90 g = 2.68 g**

### 7.2. Sensibilidad
Derivando la función de transferencia del sistema completo respecto a la variable de entrada (peso):

* **Sensibilidad = d(V_amp) / d(Peso) = d(0.00285 · Peso + 0.802) / d(Peso) = 0.00285 V/g = 2.85 mV/g**

### 7.3. Validación de Error, Exactitud y Precisión
Se contrastaron 10 mediciones del emulador frente a una gramera digital de referencia:

| Medición | Peso Real [g] | Peso Medido [g] | Error [%] | Desviación xᵢ [%] | xᵢ² |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 10 | 10.46 | +4.560 | +3.152 | 9.935 |
| 2 | 20 | 20.09 | +0.450 | -0.958 | 0.918 |
| 3 | 30 | 31.96 | +6.533 | +5.125 | 26.268 |
| 4 | 40 | 39.50 | -1.250 | -2.658 | 7.065 |
| 5 | 50 | 49.30 | -1.400 | -2.808 | 7.885 |
| 6 | 60 | 59.60 | -0.667 | -2.075 | 4.305 |
| 7 | 70 | 71.50 | +2.143 | +0.735 | 0.540 |
| 8 | 80 | 80.80 | +1.000 | -0.408 | 0.167 |
| 9 | 90 | 90.10 | +0.111 | -1.297 | 1.682 |
| 10 | 100 | 102.60 | +2.600 | +1.192 | 1.421 |

* **Exactitud (Error promedio):** `e_prom = ∑(eᵢ) / 10 = 1.408 %`
* **Varianza:** `σ² = ∑(xᵢ²) / (n − 1) = 60.185 / 9 = 6.687 %`
* **Precisión (Desviación estándar):** `σ = √6.687 = 2.586 %`

---

## 8. Especificaciones Finales del Dispositivo

| Característica | Valor Obtenido |
| :--- | :---: |
| **Rango de medición** | `0 g – 110 g` |
| **Resolución** | `2.68 g` |
| **Exactitud (Error promedio)** | `1.408 %` |
| **Precisión (Desviación estándar)** | `2.586 %` |
| **Sensibilidad** | `2.85 mV/g` |
| **Alimentación** | `3.3 V` (desde Raspberry Pi Pico W / LiPo `3.7 V`) |

---

## 9. Cómo Replicar el Proyecto

1. **Firmware:** Instala **MicroPython** en la Raspberry Pi Pico W.
2. **Librería OLED:** Descarga y guarda `ssd1306.py` en la memoria interna de la placa.
3. **Código principal:** Sube [`EmuladorGalgaCasera.py`](EmuladorGalgaCasera.py) (puedes renombrarlo a `main.py` si deseas que arranque automáticamente al conectar la batería).
4. **Calibración inicial:** Enciende el sistema sin carga sobre la plataforma y presiona el botón conectado a `GP22` para encerar la lectura (**Tara**). El LED integrado de la Pico W se encenderá confirmando el ajuste.
