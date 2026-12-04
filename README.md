# Micromouse – Proyecto Final

Proyecto final del Laboratorio de Elementos Programables: un robot tipo **Micromouse** que recorre un
laberinto siguiendo la pared derecha. Está programado en C con el **Pico SDK** sobre una
**Raspberry Pi Pico 2 W**, y usa sensores infrarrojos, encoders en las ruedas y un giroscopio MPU6050
para girar con precisión.

## Integrantes

- Jonathan Hernández Lazcano
- Camila Rodrigues Rosas
- Hamid Susen Santiago Garcia

## Videos

- [Prueba 1](https://github.com/camilarosas6/proyectoFinalWicho/raw/main/img/v1rob.mp4)
- [Prueba 2](https://github.com/camilarosas6/proyectoFinalWicho/raw/main/img/v2rob.mp4)
- [Prueba 3](https://github.com/camilarosas6/proyectoFinalWicho/raw/main/img/v3rob.mp4)

## Hardware y conexiones

| Componente | Señal | GPIO |
|---|---|---|
| Botón de inicio/paro (a GND, pull-up interno) | — | GP22 |
| Puente H – motor A | PWM / IN1 / IN2 | GP14 / GP16 / GP17 |
| Puente H – motor B | PWM / IN1 / IN2 | GP15 / GP18 / GP19 |
| Puente H | STBY (habilita motores) | GP20 |
| Encoder izquierdo | A / B | GP10 / GP11 |
| Encoder derecho | A / B | GP12 / GP13 |
| Sensor IR FC-51 izquierdo | OUT | GP2 |
| Sensor IR FC-51 frontal | OUT | GP3 |
| Sensor IR FC-51 derecho | OUT | GP6 |
| Giroscopio MPU6050 (I2C0) | SDA / SCL | GP4 / GP5 |

## Funcionamiento

1. **Arranque:** al encender, el giroscopio se calibra durante ~5 s. El robot debe estar **quieto**.
   Si el MPU6050 no responde, los giros se hacen midiendo los encoders.
2. **Inicio:** un solo botón (GP22) sirve para iniciar y parar. Con el robot detenido, al **presionar y
   soltar** el botón arranca. Mientras está en reposo, STBY se mantiene en bajo y los motores quedan
   deshabilitados.
3. **Ciclo de navegación:** lee las paredes con los tres sensores IR (con filtro de estabilidad) y decide:

   | Paredes detectadas | Acción |
   |---|---|
   | Izquierda, frente y derecha (callejón) | Retrocede y gira 180° |
   | Izquierda y derecha, frente libre | Avanza |
   | Frente y derecha | Retrocede un poco y gira 90° a la izquierda |
   | Derecha libre | Avanza un poco y gira 90° a la derecha |
   | Otro caso | Avanza |

   Avanzar se ejecuta de inmediato. Antes de girar o retroceder, el robot hace una segunda lectura
   detenido para descartar lecturas falsas.
4. **Giros:** se controlan con el ángulo del giroscopio. El robot frena un poco antes de llegar para
   compensar la inercia y, si se queda corto, da un segundo impulso.
5. **Seguridad:**
   - Mientras el robot está en marcha, presionar el botón (GP22) lo detiene de inmediato.
   - Cada avance y cada giro tienen un tiempo límite.
   - Si el robot falla 3 avances seguidos (por ejemplo, una rueda atorada), se detiene.

## Estructura del código

Todo el código está en [`Micromouse_Botones_Final/`](Micromouse_Botones_Final):

| Archivo | Descripción |
|---|---|
| `main.c` | Máquina principal: botones, lectura de paredes, decisión, avances y giros |
| `motor.c/.h` | Control de los motores con el puente H (PWM y dirección) |
| `encoder.c/.h` | Conteo de pulsos de los encoders de cada rueda |
| `sensores.c/.h` | Lectura y filtrado de los sensores IR FC-51 |
| `giroscopio.c/.h` | Driver del MPU6050: calibración, velocidad angular y ángulo acumulado |
| `CMakeLists.txt` | Configuración de compilación (placa `pico2_w`) |
| `build_win.ps1` | Script de compilación para Windows |

## Compilación y carga

### VS Code (recomendado)

1. Instala VS Code y la extensión **Raspberry Pi Pico**.
2. Desde la extensión, instala el Pico SDK 2.3.1, el toolchain 13_2_Rel1 y picotool 2.3.1.
3. Abre la carpeta `Micromouse_Botones_Final` y compila con **Ctrl+Shift+B** (tarea *Compile Project*).
4. Conecta la Pico por USB con **BOOTSEL** presionado y copia
   `build/SE1_EQ3_EQ4_PROYECTO_FINAL.uf2` a la unidad que aparece.

Para más detalles de Windows, consulta
[`README_WINDOWS.txt`](Micromouse_Botones_Final/README_WINDOWS.txt).

### Línea de comandos

Con `PICO_SDK_PATH` configurado:

```bash
cd Micromouse_Botones_Final
cmake -S . -B build -DPICO_BOARD=pico2_w
cmake --build build
```

## Parámetros de calibración

Los parámetros principales están al inicio de `main.c` y conviene ajustarlos en el robot real:

| Parámetro | Valor | Uso |
|---|---|---|
| `PWM_AVANCE` / `PWM_GIRO` | 300 | Velocidad al avanzar y al girar (0–1000) |
| `PULSOS_ENTRADA` | 100 | Pulsos para avanzar una celda |
| `PULSOS_RETROCESO` | 100 | Pulsos de retroceso en un callejón |
| `PULSOS_GIRO_90` | 300 | Giro de 90° por encoders (solo si falla el giroscopio) |
| `PULSOS_ANTES_DER` | 40 | Avance antes de girar a la derecha |
| `PULSOS_SEPARACION` | 30 | Retroceso antes de girar a la izquierda |
| `ANTICIPO_GIRO_S` | 0.04 | Anticipo de frenado en los giros |
| `TOL_SUBGIRO` | 8.0 | Grados faltantes que activan una corrección |
| `CALLEJON_GIRA_180` | 1 | En un callejón: 1 = retrocede y gira 180°, 0 = solo retrocede |
| `DEBUG_SERIAL` | 0 | 1 = muestra por USB lo que lee y decide el robot |

> Recomendación: haz las primeras pruebas con las ruedas suspendidas.
