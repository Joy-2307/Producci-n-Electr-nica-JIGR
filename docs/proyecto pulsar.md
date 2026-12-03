# PULSAR: Reloj inteligente con PCB propia, pantalla OLED y minijuegos

Este proyecto integra el diseño de una **tarjeta de circuito impreso (PCB)**, la selección y soldadura de componentes electrónicos, la programación de un sistema embebido en C/C++ y el diseño mecánico de una carcasa en **SolidWorks**. El resultado es un reloj de escritorio autónomo con alarmas programables, lectura de temperatura ambiental, sincronización y pronóstico por Wi-Fi, e interfaz interactiva controlada por tres botones.

La electrónica se desarrolló alrededor de la tarjeta **PULSAR ESP32-C6**. El objetivo fue construir un dispositivo funcional de extremo a extremo y documentar el proceso completo: desde la arquitectura eléctrica y la fabricación de la placa hasta el ensamblaje, la depuración y la integración mecánica.

<img src="../recursos/imgs/pulsar_reloj_funcionando.png" alt="Reloj PULSAR mostrando hora en formato de 12 horas, fecha y temperatura durante las pruebas" width="600">

*Figura 1. Prototipo funcional del reloj sobre la PCB ensamblada, previo a su integración en la carcasa.*

### Ficha técnica rápida

| Parámetro | Especificación |
|---|---|
| **Microcontrolador** | PULSAR ESP32-C6 (Wi-Fi 2.4 GHz, USB-C nativo) |
| **Pantalla** | OLED monocromática SH1106 de 128 × 64 px (I²C) |
| **Sensor local** | Sensor digital de temperatura MCP9808 (I²C, `0x18`) |
| **Interfaz de usuario** | 3 pulsadores táctiles (`MENU`, `UP`, `OK`) + buzzer activo |
| **Alimentación** | Puerto USB-C o batería LiPo de 3.7 V / 1200 mAh |
| **Herramientas de diseño** | Altium Designer, Arduino IDE / CLI y SolidWorks |

---

## Contenido

- [1. Objetivo y arquitectura del sistema](#1-objetivo-y-arquitectura-del-sistema)
- [2. Selección de componentes (BOM)](#2-selección-de-componentes-bom)
- [3. Diseño del circuito y de la PCB](#3-diseño-del-circuito-y-de-la-pcb)
- [4. Fabricación y ensamblaje](#4-fabricación-y-ensamblaje)
- [5. Programación y carga del firmware](#5-programación-y-carga-del-firmware)
- [6. Funciones e instrucciones de uso](#6-funciones-e-instrucciones-de-uso)
- [7. Diseño y fabricación de la carcasa](#7-diseño-y-fabricación-de-la-carcasa)
- [8. Pruebas y dificultades del desarrollo](#8-pruebas-y-dificultades-del-desarrollo)
- [9. Archivos del proyecto y conclusiones](#9-archivos-del-proyecto-y-conclusiones)

---

## 1. Objetivo y arquitectura del sistema

El propósito del proyecto fue reunir electrónica digital, programación embebida y fabricación digital en un reloj de escritorio capaz de operar tanto conectado por USB como de forma portátil mediante batería. La pantalla muestra la información de manera continua, mientras los tres botones permiten navegar por menús, configurar alarmas, consultar datos meteorológicos y ejecutar minijuegos.

El sistema se divide en cuatro bloques funcionales:

1. **Control y conectividad:** la tarjeta PULSAR ESP32-C6 ejecuta el firmware, gestiona el reloj interno, almacena ajustes en memoria no volátil y se conecta a redes Wi-Fi de 2.4 GHz.
2. **Entradas:** tres pulsadores físicos para la interacción y un sensor digital de precisión para medir la temperatura local.
3. **Salidas:** una pantalla OLED de 128 × 64 píxeles para retroalimentación visual y un buzzer activo con etapa de conmutación por transistor para alertas sonoras.
4. **Alimentación y soporte mecánico:** batería LiPo, alimentación por USB, PCB personalizada y carcasa impresa en 3D.

<img src="../recursos/imgs/pulsar_diagrama_bloques.jpeg" alt="Diagrama de bloques del sistema mostrando la PULSAR ESP32-C6, bus I2C compartido, botones, buzzer y alimentación" width="750">

*Figura 2. Diagrama de bloques del sistema y distribución de interfaces de comunicación.*

La pantalla OLED y el sensor de temperatura comparten el mismo bus **I²C** (`SDA` y `SCL`). Debido a que cada dispositivo responde a una dirección distinta dentro del bus, ambos se comunican con el microcontrolador utilizando únicamente dos líneas de señal.

---

## 2. Selección de componentes (BOM)

La selección de componentes priorizó la compatibilidad eléctrica a **3.3 V**, el aprovechamiento de espacio en la placa, la disponibilidad comercial y la facilidad de soldadura e integración. La PULSAR ESP32-C6 ofrece conectividad inalámbrica, programación compatible con el ecosistema Arduino y gestión integrada para batería LiPo, características adecuadas para un dispositivo compacto ([Manual del fabricante](https://uelectronics.com/wp-content/uploads/2025/05/PULSAR-ESP32-C6-Manual.pdf)).

| Ref. | Componente | Cant. | Función y criterio de selección |
|---|---|---:|---|
| — | PULSAR ESP32-C6 | 1 | Unidad principal de control, conectividad Wi-Fi y ejecución de la interfaz. |
| — | Pantalla OLED SH1106 (128 × 64 px, I²C) | 1 | Visualización gráfica de bajo consumo con solo cuatro conexiones. |
| `U1` | Sensor de temperatura MCP9808 | 1 | Medición digital de temperatura mediante bus I²C (`0x18`). |
| `SW1`–`SW3` | Pulsadores táctiles | 3 | Navegación de menús, ajuste de parámetros y control de juegos. |
| `LS1` | Buzzer activo KXG1203C | 1 | Generación de tonos de alarma y avisos sonoros. |
| `Q1` | Transistor NPN MMBT3904 | 1 | Etapa de conmutación para aislar la corriente del buzzer respecto al GPIO. |
| `R1` | Resistor de 680 Ω | 1 | Limitación de corriente en la base del transistor `Q1`. |
| `R2`, `R3` | Resistores de 4.7 kΩ | 2 | Resistencias de elevación (*pull-up*) para las líneas `SDA` y `SCL` del bus I²C. |
| `R4` | Resistor de 100 kΩ | 1 | Resistencia *pull-down* para asegurar el corte de `Q1` durante el arranque. |
| `C1` | Capacitor de 100 nF | 1 | Desacoplo de ruido de alta frecuencia en la línea de alimentación. |
| `C2` | Capacitor de 10 µF | 1 | Filtrado y estabilización de alimentación ante picos de corriente. |
| `D1` | Diodo Schottky SS12 | 1 | Protección contra transitorios en la etapa de activación del buzzer. |
| `J1` | Header hembra de 4 pines | 1 | Conector desmontable para la pantalla OLED. |
| `J2`, `J3` | Headers hembra de 15 pines | 2 | Montaje desmontable de la tarjeta PULSAR sobre la PCB. |
| — | Batería LiPo de 1200 mAh (3.7 V) | 1 | Autonomía portátil sin depender de conexión USB permanente. |
| — | PCB personalizada y carcasa 3D | 1 | Interconexión eléctrica, rigidez estructural y protección del conjunto. |

> **Nota de ensamblaje:** Al adquirir o sustituir componentes, debe verificarse el valor eléctrico, el encapsulado físico (huella) y la polaridad (`U1`, `Q1`, `D1`, pantalla y batería), no únicamente el símbolo esquemático.

---

## 3. Diseño del circuito y de la PCB

El esquemático y el trazado de la placa se desarrollaron en **Altium Designer**. La distribución física ubicó el sensor, los botones, la pantalla y la etapa del buzzer alrededor de los headers de la PULSAR, conservando libre el acceso al puerto USB-C y priorizando la ergonomía de los controles frontales.

<img src="../recursos/imgs/pulsar_esquematico.png" alt="Diagrama esquemático completo del reloj PULSAR en Altium Designer" width="800">

*Figura 3. Diagrama esquemático del circuito: etapas de alimentación, bus I²C, pulsadores y control del buzzer.*

### Mapa de conexiones y pines

| Señal / Módulo | Pin en PULSAR ESP32-C6 | Configuración eléctrica |
|---|---|---|
| Botón `MENU` (`SW1`) | `GPIO0` | Entrada digital, activo en nivel bajo (*pull-up* interno) |
| Botón `UP` (`SW2`) | `GPIO1` | Entrada digital, activo en nivel bajo (*pull-up* interno) |
| Botón `OK` (`SW3`) | `GPIO3` | Entrada digital, activo en nivel bajo (*pull-up* interno) |
| Control de Buzzer (`LS1`) | `GPIO19` | Salida digital hacia base de `Q1` mediante `R1` (680 Ω) |
| Bus I²C (`SDA` / `SCL`) | `GPIO22` / `GPIO23` | Líneas con *pull-up* externo (`R2`, `R3` de 4.7 kΩ) |
| Pantalla OLED (`J1`) | `GND`, `3V3`, `SCL`, `SDA` | Alimentación a 3.3 V y comunicación I²C |
| Sensor MCP9808 (`U1`) | Bus I²C | Dirección configurada en `0x18` |

**Consideraciones clave del circuito:**
- **Cableado por señal en la OLED:** El orden físico de los pines en algunos módulos SH1106 comerciales (`GND-VCC-SCL-SDA` frente a `VCC-GND-SCL-SDA`) puede variar respecto al conector `J1`. Antes de energizar, se verificó la correspondencia por **nombre de señal**.
- **Etapa del buzzer:** En lugar de excitar `LS1` directamente desde el microcontrolador, `GPIO19` controla el transistor `Q1` (MMBT3904). La resistencia `R4` (100 kΩ) evita activaciones accidentales mientras el ESP32-C6 se reinicia, y el diodo `D1` protege la etapa de conmutación.

### Revisión y validación del diseño (DRC)

Antes de generar los archivos de fabricación, se ejecutó el verificador de reglas de diseño (**DRC**) para validar anchos de pista, separaciones mínimas, diámetros de taladro y anillos anulares (*annular rings*). Adicionalmente, se realizó una inspección manual enfocada en manufactura y operación:

- **Separación térmica:** El sensor `U1` (MCP9808) se ubicó alejado de las zonas de regulación de voltaje de la PULSAR para reducir la influencia del autocalentamiento en la lectura ambiental.
- **Zona de antena:** Se evitó colocar planos de cobre o pistas debajo del área de la antena Wi-Fi del módulo ESP32-C6.
- **Accesibilidad mecánica:** Se verificó que el conector USB-C y los tres pulsadores quedaran alineados con las aberturas previstas en la carcasa.

<img src="../recursos/imgs/pulsar_diseno_pcb.png" alt="Vista del ruteo 2D y modelo 3D de la PCB del reloj en Altium Designer" width="800">

<img src="../recursos/imgs/pulsar_diseno_pcb1.png" alt="Vista del ruteo 2D y modelo 3D de la PCB del reloj en Altium Designer" width="800">

*Figura 4. Trazado final de pistas, planos de tierra y vista 3D de la PCB en Altium Designer.*

---

## 4. Fabricación y ensamblaje

A partir del diseño validado se exportaron los archivos de fabricación (**Gerber** para capas de cobre, máscara antisoldante, serigrafía y contorno de placa, junto con los archivos de taladrado **NC Drill**), verificando que todos pertenecieran a la misma revisión antes de enviarlos a manufactura.

<img src="../recursos/imgs/pulsar_pcb_sin_soldar.jpeg" alt="Tarjeta de circuito impreso fabricada antes de soldar los componentes" width="600">

*Figura 5. PCB fabricada lista para la inspección visual y el proceso de soldadura.*

### Secuencia de ensamblaje e inspección

1. **Identificación y preparación:** Clasificar los componentes según la BOM y verificar su ubicación en la serigrafía de la tarjeta.
2. **Soldadura de componentes de montaje superficial (SMD):** Soldar primero los componentes de menor perfil (`U1`, `Q1`, `D1`, resistores y capacitores), comprobando la orientación del pin 1 y la polaridad.
3. **Montaje de componentes *through-hole*:** Colocar los pulsadores `SW1`–`SW3`, el buzzer `LS1` y los headers `J1`–`J3`, asegurando que las hileras queden perpendiculares para insertar la PULSAR sin forzar los pines.
4. **Inspección visual de uniones:** Revisar cada soldadura con lupa para descartar puentes de estaño, juntas frías o falta de mojabilidad.
5. **Pruebas eléctricas sin alimentación:** Con un multímetro en modo continuidad, comprobar ausencia de cortocircuito entre `3V3` y `GND`, y entre la entrada de batería y `GND`.
6. **Integración progresiva:** Insertar la PULSAR ESP32-C6 sin batería, realizar pruebas iniciales por USB y, una vez validados los voltajes, conectar la pantalla OLED y la batería LiPo respetando estrictamente su polaridad.

> **Precaución:** Desconectar siempre el cable USB y la batería antes de insertar o retirar la PULSAR o la pantalla OLED.

<img src="../recursos/imgs/pulsar_pcb_ensamblada.jpeg" alt="Vista superior de la PCB ensamblada con sensor, botones y etapa del buzzer" width="800">

*Figura 6. PCB completamente ensamblada con los componentes SMD, pulsadores, buzzer y headers soldados.*

---

## 5. Programación y carga del firmware

El firmware se desarrolló en **C/C++ dentro del entorno Arduino**, empleando el paquete de soporte para placas de UNIT Electronics. La librería **U8g2** gestiona el renderizado gráfico en la pantalla OLED, mientras que las librerías nativas del ESP32 administran la conectividad Wi-Fi, el cliente HTTP, la sincronización NTP y el almacenamiento persistente (`Preferences` / NVS).

El desarrollo siguió una estrategia modular incremental: primero comunicación serial por USB, después lectura de botones, activación del buzzer y lectura del sensor `MCP9808`; posteriormente la interfaz gráfica en OLED y, finalmente, la máquina de estados del reloj, alarmas, consulta meteorológica y minijuegos.

<img src="../recursos/imgs/pulsar_prueba_oled.jpg" alt="Programa de prueba de la PCB mostrando temperatura y detección del botón en la OLED" width="600">

*Figura 7. Prueba unitaria de hardware validando la comunicación I²C con la OLED, la lectura del MCP9808 y la respuesta de los botones.*

### Arquitectura del código fuente

| Archivo | Función principal |
|---|---|
| `Pulsar_Reloj_V3.ino` | Inicialización de periféricos y bucle principal de ejecución. |
| `Reloj.cpp` | Máquina de estados de la interfaz, navegación por botones y coordinación general. |
| `Alarmas.h` | Gestión de horarios, días activos, silenciado y función de posposición (*snooze*). |
| `Juegos.h` y `Extras.h` | Lógica, colisiones y renderizado de los cinco minijuegos y animaciones. |
| `Tiempo.h` | Formateo de hora (12 h / 24 h), calendario y cálculo aproximado de fase lunar. |
| `Clima.cpp`, `ClimaParse.cpp` y `Clima.h` | Peticiones HTTP y validación de respuestas JSON del servicio meteorológico. |

### Procedimiento de compilación y carga

1. Instalar el paquete de tarjetas **Uelectronics ESP32** y la librería **U8g2** en Arduino IDE.
2. Abrir el proyecto completo asegurándose de que todos los archivos `.cpp` y `.h` permanezcan en el mismo directorio que `Pulsar_Reloj_V3.ino`.
3. Configurar los parámetros de placa:
   - **Placa:** `PULSAR ESP32-C6`
   - **USB CDC On Boot:** `Enabled`
   - **Partition Scheme (V3):** `Huge APP (3MB No OTA)`
4. Compilar el proyecto. *(Opcionalmente, en este proyecto se utilizó un script portátil basado en `arduino-cli` y `esptool` para flashear el binario compilado).*
5. Retirar la PULSAR de la PCB y desconectar la batería; conectarla por un cable USB de datos y seleccionar el puerto serial asignado por el sistema (por ejemplo, `COM3` en Windows).
6. Si la placa no entra automáticamente en modo de programación, ejecutar la secuencia manual de botones (`BOOT` + `RESET`) y esperar la confirmación de escritura verificada.
7. Desconectar el cable USB antes de volver a montar la tarjeta en la PCB.

Los parámetros configurados por el usuario (credenciales Wi-Fi, alarmas, brillo y calibración térmica) se conservan en memoria no volátil (NVS) entre reinicios y actualizaciones de firmware.

---

## 6. Funciones e instrucciones de uso

### Configuración inicial y sincronización de hora

Al encenderse sin una red Wi-Fi almacenada, el reloj levanta un punto de acceso temporal llamado **`Pulsar-XXXX`** y muestra en la pantalla la contraseña y la dirección de configuración. Desde un teléfono móvil basta conectarse a dicha red y abrir **`http://192.168.4.1`** en el navegador para guardar una red Wi-Fi de **2.4 GHz**.

<img src="../recursos/imgs/pulsar_portal_wifi.jpeg" alt="Pantalla OLED mostrando el punto de acceso temporal Pulsar-XXXX y el portal cautivo de configuración Wi-Fi" width="600">

*Figura 8. Modo de configuración inicial mediante punto de acceso temporal y portal web local.*

Una vez conectado, el sistema sincroniza la fecha y la hora para **Puebla (UTC−6)** y permite alternar entre formato de **12 horas (AM/PM)** y **24 horas**. Si no existe acceso a internet, el usuario puede establecer la fecha y hora manualmente desde el menú; al restablecerse la conexión, la sincronización automática actualiza la hora.

> **Nota sobre respaldo horario:** Mientras cuente con energía por USB o batería, el reloj mantiene el conteo de tiempo sin necesidad de internet. Ante una desconexión total de energía, requiere volver a sincronizarse o ajustarse manualmente, ya que no incluye un módulo RTC externo con batería de respaldo dedicada.

### Mapa de controles

| Contexto / Vista | Botón `MENU` | Botón `UP` | Botón `OK` |
|---|---|---|---|
| **Pantalla principal** | Abrir menú de ajustes | Activar salvapantallas | Abrir vistas de información / cancelar posposición |
| **Menú de ajustes** | Regresar / salir | Desplazar selección | Entrar o confirmar opción |
| **Edición de alarma** | Cancelar edición | Incrementar / cambiar valor | Avanzar campo y guardar |
| **Alarma sonando** | Silenciar alarma | Silenciar alarma | Posponer 5 minutos (*snooze*) |
| **Vistas de información (V3)** | Volver al reloj | Siguiente pantalla | Siguiente pantalla |
| **Dentro de un minijuego** | Pausar (mantener 1.5 s para salir) | Acción primaria | Acción secundaria |

El sistema dispone de **tres alarmas independientes** configurables por hora, minuto y días de repetición. La pantalla ofrece ajuste de brillo y activa animaciones de salvapantallas tras un intervalo de inactividad.

### Temperatura local y datos meteorológicos

- **Temperatura interior (`MCP9808`):** Mide la temperatura en las inmediaciones de la PCB ([Hoja de datos MCP9808](https://www.microchip.com/en-us/product/MCP9808)). Debido a la disipación térmica propia de la placa y la carcasa, el menú incorpora un **offset de calibración ajustable** para alinear la lectura con un termómetro ambiental de referencia.
- **Clima exterior y astronomía:** El firmware consulta **Open-Meteo** ([Documentación Open-Meteo](https://open-meteo.com/en/docs)) para mostrar temperatura y humedad exterior, pronóstico, horas de salida y puesta del Sol y ubicación configurada. La fase lunar se calcula localmente a partir de la fecha vigente.

<img src="../recursos/imgs/pulsar_vistas_oled.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled1.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled2.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled3.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled4.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled5.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

<img src="../recursos/imgs/pulsar_vistas_oled6.jpeg" alt="Capturas de las distintas vistas de la pantalla OLED: reloj principal, datos meteorológicos, fase lunar y minijuegos" width="800">

*Figura 9. Vistas principales de la interfaz gráfica en la pantalla OLED de 128 × 64 píxeles.*

### Minijuegos integrados

Se accede al selector de juegos desde el menú principal o manteniendo presionado **`OK` durante 2 segundos** en el salvapantallas. Las alarmas programadas mantienen prioridad sobre cualquier juego en curso.

| Minijuego | Controles (`UP` y `OK`) |
|---|---|
| **Pong** | Mover la paleta hacia arriba (`UP`) y hacia abajo (`OK`). |
| **Snake** | Girar a la izquierda (`UP`) o a la derecha (`OK`) respecto al sentido de avance. |
| **Rompebloques** | Desplazar la barra horizontalmente hacia izquierda y derecha. |
| **Carreras** | Cambiar de carril para esquivar obstáculos. |
| **Atrapa objetos** | Mover la canasta para recoger objetivos y evitar elementos penalizadores. |

[Ver demostración en video del reloj, alarmas y minijuegos](../recursos/imgs/pulsar_demostracion.mp4)

### Gestión de energía

El funcionamiento portátil fue validado con la batería LiPo de **1200 mAh**. La autonomía real depende del nivel de brillo configurado en la OLED y de la frecuencia de sincronización Wi-Fi; no se presenta una cifra cerrada de horas al no haberse ejecutado una curva de descarga completa instrumentada.

Por decisiones de diseño de hardware, el indicador porcentual de batería permanece deshabilitado (requeriría un divisor de tensión o circuito *fuel gauge* dedicado) y la ranura microSD no se emplea debido a que uno de sus pines está asignado al control del buzzer (`GPIO19`).

---

## 7. Diseño y fabricación de la carcasa

La envolvente mecánica se modeló en **SolidWorks** a partir de las dimensiones reales de la PCB ensamblada, la altura máxima de la PULSAR sobre sus headers, la ventana de visualización de la OLED, el recorrido de los tres pulsadores y el alojamiento de la batería LiPo.

El diseño partió de croquis paramétricos con operaciones de extrusión, vaciado y nervaduras de apoyo interno. Se incorporaron aberturas alineadas para el conector USB-C, los botones frontales y la salida acústica del buzzer, además de ranuras de ventilación próximas al sensor `U1` y una zona libre de obstrucciones sobre la antena Wi-Fi. La tapa permite abrir el conjunto para mantenimiento sin comprometer la sujeción de los cables.

<img src="../recursos/imgs/pulsar_carcasa_solidworks.png" alt="Modelo 3D y cotas principales de la carcasa del reloj en SolidWorks" width="800">

<img src="../recursos/imgs/pulsar_carcasa_solidworks1.png" alt="Modelo 3D y cotas principales de la carcasa del reloj en SolidWorks" width="800">

*Figura 10. Modelado paramétrico en SolidWorks mostrando el alojamiento interno de la PCB, la batería y los accesos externos.*

### Parámetros de fabricación aditiva (impresión 3D)

| Parámetro del montaje final | Especificación / Valor real |
|---|---|
| **Dimensiones exteriores** | **[Completar: largo × ancho × alto en mm]** |
| **Material de impresión** | **[Completar: ej. PLA / PETG]** |
| **Altura de capa y relleno** | **[Completar: ej. 0.20 mm / 20 %]** |
| **Sistema de cierre y fijación** | **[Completar: ej. tornillos M2/M3 o ajuste a presión]** |

<img src="../recursos/imgs/pulsar_montaje_final.jpeg" alt="Reloj PULSAR ensamblado dentro de la carcasa impresa en 3D" width="600">

*Figura 11. Ensamble final del reloj dentro de la carcasa fabricada mediante impresión 3D.*

---

## 8. Pruebas y dificultades del desarrollo

La validación se ejecutó de forma escalonada para aislar fallos de hardware antes de probar la lógica completa de software:

| Etapa | Verificación realizada | Resultado |
|---|---|---|
| **Comunicación USB** | Detección del puerto serial y carga de programa mínimo (*blink* / serial). | Aprobada |
| **Periféricos en PCB** | Lectura de `SW1`–`SW3`, activación de `LS1` vía `Q1` y lectura I²C de `U1`. | Aprobada |
| **Pantalla OLED** | Inicialización de U8g2 y refresco sin parpadeos en el conector `J1`. | Aprobada |
| **Lógica de reloj** | Sincronización NTP, cambio de formato 12/24 h y disparo de alarmas. | Aprobada |
| **Autonomía** | Encendido y operación estable alimentado únicamente con la batería LiPo. | Aprobada |
| **Pruebas en PC** | Validación de algoritmos de calendario, fase lunar y colisiones de juegos. | Aprobada |

### Dificultades encontradas y soluciones aplicadas

| Problema detectado | Causa raíz | Solución aplicada |
|---|---|---|
| **Conexión USB intermitente al programar** | Sensibilidad en el cable/puerto USB y secuencia de arranque del ESP32-C6 en la PC principal. | Se identificó una combinación estable de cable de datos y puerto, se aplicó la secuencia manual de `BOOT` y se preparó un paquete portátil con `arduino-cli` y `esptool`. |
| **Desviación en la temperatura medida** | Transferencia de calor desde la PULSAR y los componentes activos hacia la PCB. | Se implementó un parámetro de compensación (*offset*) configurable desde el menú para calibrar contra un termómetro ambiental estable. |
| **Fallas silenciosas al consultar el clima** | El dispositivo contaba con enlace Wi-Fi activo, pero la petición HTTP a la API podía fallar o llegar incompleta. | Se separó la verificación del estado de red de la validación de respuesta JSON antes de actualizar las variables meteorológicas en pantalla. |

---

## 9. Archivos del proyecto y conclusiones

### Repositorio de entregables

| Recurso | Ruta en el repositorio | Contenido |
|---|---|---|
| **Firmware / Código fuente (V3)** | [`pulsar_codigo_v3.zip`](../recursos/archivos/pulsar_codigo_v3.zip) | Código fuente completo (`.ino`, `.cpp`, `.h`) documentado. |
| **Archivos de fabricación (JLCPCB)** | [`pulsar_jlcpcb_fabricacion.zip`](../recursos/archivos/pulsar_jlcpcb_fabricacion.zip) | Archivos Gerber, taladros NC Drill, BOM y posicionamiento CPL listos para fabricar en JLCPCB. |
| **Proyecto de PCB (Altium Designer)** | [`pulsar_altium_proyecto.zip`](../recursos/archivos/pulsar_altium_proyecto.zip) | Proyecto editable en Altium Designer (`.PrjPcb`, esquemático `.SchDoc`, placa `.PcbDoc` y librerías). |
| **Carcasa 3D (STL)** | [`pulsar_carcasa_stl.zip`](../recursos/archivos/pulsar_carcasa_stl.zip) | Mallas `.stl` (base y tapa) listas para laminar e imprimir en 3D. |
| **Carcasa 3D editable (SolidWorks)** | [`pulsar_carcasa_solidworks.zip`](../recursos/archivos/pulsar_carcasa_solidworks.zip) | Piezas nativas `.SLDPRT` y ensamble paramétrico `.SLDASM`. |

### Conclusiones

El desarrollo permitió integrar en un mismo prototipo funcional las etapas principales de un producto mecatrónico: diseño de circuito y trazado de PCB, soldadura y validación eléctrica, programación estructurada de un microcontrolador con conectividad inalámbrica y diseño de una carcasa a medida.

La metodología de validación por bloques redujo el tiempo de diagnóstico al aislar fallos físicos de errores de programación. Asimismo, la experiencia confirmó que la fiabilidad de un sistema embebido depende tanto de la robustez del código —por ejemplo, al validar respuestas de red o compensar derivas térmicas— como de decisiones físicas en la placa, tales como el aislamiento del buzzer mediante transistor, la ubicación del sensor de temperatura y la accesibilidad de los controles.

### Demostración final del funcionamiento

<img src="../recursos/imgs/pulsar_funcionamiento_final.jpeg" alt="Prototipo final del reloj PULSAR terminado y funcionando dentro de su carcasa" width="650">

*Figura 12. Prototipo final del reloj PULSAR completamente ensamblado y operando.*

[Ver video final mostrando el funcionamiento completo del reloj PULSAR](../recursos/imgs/pulsar_funcionamiento_final.mp4)
