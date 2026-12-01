# PULSAR: Reloj inteligente con PCB propia, pantalla OLED y minijuegos

Este proyecto integra el diseño de una **tarjeta de circuito impreso**, la selección y soldadura de componentes, la programación de un sistema embebido y el diseño de una carcasa en **SolidWorks**. El resultado es un reloj de escritorio con alarmas, lectura de temperatura, conexión Wi-Fi y una interfaz controlada por tres botones.

La electrónica se desarrolló alrededor de la **PULSAR ESP32-C6**. El objetivo fue construir un dispositivo funcional y comprender el proceso completo: del circuito y su fabricación hasta el montaje, las pruebas y el uso cotidiano.

<img src="../recursos/imgs/pulsar_reloj_funcionando.png" alt="Reloj PULSAR mostrando hora en formato de 12 horas, fecha y temperatura durante las pruebas" width="600">

*Reloj funcionando sobre la PCB, antes de integrarlo en la carcasa.*

---

## Contenido

- [1. Objetivo y funcionamiento general](#1-objetivo-y-funcionamiento-general)
- [2. Selección de componentes](#2-selección-de-componentes)
- [3. Diseño del circuito y de la PCB](#3-diseño-del-circuito-y-de-la-pcb)
- [4. Fabricación y ensamblaje](#4-fabricación-y-ensamblaje)
- [5. Programación y carga del firmware](#5-programación-y-carga-del-firmware)
- [6. Funciones e instrucciones de uso](#6-funciones-e-instrucciones-de-uso)
- [7. Diseño y fabricación de la carcasa](#7-diseño-y-fabricación-de-la-carcasa)
- [8. Pruebas y dificultades del desarrollo](#8-pruebas-y-dificultades-del-desarrollo)
- [9. Archivos y conclusiones](#9-archivos-y-conclusiones)

---

## 1. Objetivo y funcionamiento general

Se buscó reunir electrónica, programación y fabricación digital en un reloj que pudiera utilizarse conectado por USB o con batería. La pantalla muestra información de forma permanente, mientras los botones permiten configurar alarmas, recorrer menús y jugar.

El sistema se organizó en cuatro bloques:

1. **Control:** la PULSAR ejecuta el programa, administra la hora y se conecta a la red.
2. **Entradas:** tres botones y un sensor digital de temperatura.
3. **Salidas:** una pantalla OLED y un buzzer para las alarmas.
4. **Alimentación y montaje:** batería, conexión USB, PCB y carcasa.

La pantalla y el sensor comparten el bus **I²C**, formado por las señales SDA y SCL. Cada dispositivo responde a una dirección diferente, por lo que ambos pueden comunicarse con el microcontrolador usando las mismas dos líneas.

---

## 2. Selección de componentes

La elección consideró compatibilidad eléctrica, tamaño, disponibilidad y facilidad de integración. La PULSAR ofrece conectividad inalámbrica, programación con Arduino y soporte para batería LiPo, características adecuadas para un reloj portátil. [Manual del fabricante](https://uelectronics.com/wp-content/uploads/2025/05/PULSAR-ESP32-C6-Manual.pdf).

| Componente | Cantidad | Función y motivo de selección |
|---|---:|---|
| PULSAR ESP32-C6 | 1 | Control del reloj, comunicación Wi-Fi y ejecución de la interfaz y los juegos. |
| OLED SH1106 de 128 × 64 píxeles, I²C | 1 | Visualización de texto y gráficos con pocas conexiones. |
| MCP9808, U1 | 1 | Medición digital de temperatura mediante I²C. |
| Pulsadores SW1–SW3 | 3 | Navegación, configuración y control de los juegos. |
| Buzzer activo KXG1203C, LS1 | 1 | Avisos sonoros y alarmas. |
| Transistor NPN MMBT3904, Q1 | 1 | Conmutación del buzzer sin alimentarlo directamente desde el GPIO. |
| R1: 680 Ω; R4: 100 kΩ | 1 de cada una | Limitación de corriente de base y resistencia de apagado del transistor. |
| R2 y R3: 4.7 kΩ | 2 | Resistencias de elevación, o *pull-up*, del bus I²C. |
| C1: 100 nF; C2: 10 µF | 1 de cada uno | Desacoplo y apoyo a la estabilidad de la alimentación. |
| Diodo SS12, D1 | 1 | Protección en la etapa del buzzer. |
| J1 de 4 contactos; J2 y J3 de 15 contactos | 1 y 2 | Conexión de la OLED y montaje desmontable de la PULSAR. |
| Batería LiPo de 1200 mAh | 1 | Funcionamiento sin mantener conectado el USB. |
| PCB y carcasa | 1 conjunto | Interconexión eléctrica, soporte y protección del montaje. |

Los valores corresponden al diseño del proyecto. La lista de compra debe coincidir con el valor, encapsulado y polaridad de cada componente, no solamente con su apariencia o nombre de biblioteca.

---

## 3. Diseño del circuito y de la PCB

El diseño de la placa se trabajó y revisó en **Altium Designer**. Se organizaron las conexiones del sensor, botones, pantalla y buzzer alrededor de los conectores de la PULSAR, manteniendo accesibles el USB y los elementos de uso frecuente.

### Conexiones principales

| Señal | Conexión en el programa |
|---|---|
| Botón MENU | GPIO0, activo en nivel bajo |
| Botón UP | GPIO1, activo en nivel bajo |
| Botón OK | GPIO3, activo en nivel bajo |
| Buzzer | GPIO19, mediante el transistor |
| SDA / SCL | GPIO22 / GPIO23 |
| OLED | J1: GND, 3V3, SCL y SDA |
| Sensor MCP9808 | Dirección I²C `0x18` |

El orden físico de los contactos de la pantalla no necesariamente coincide con el de J1; el cableado se realiza **por nombre de señal**. Los botones utilizan las resistencias internas de elevación del microcontrolador.

### Revisión del diseño

Se comprobaron las huellas, la numeración de conectores, el ruteo, los taladros y las separaciones mediante el verificador de reglas **DRC**. La revisión permitió identificar aspectos como textos de serigrafía cercanos a pads, asignación de polígonos y dimensiones de los anillos de cobre.

También se consideraron el acceso al USB, la zona de antena y la posición del sensor respecto de fuentes de calor. Estas comprobaciones complementan el DRC: una placa eléctricamente conectada también debe poder ensamblarse y utilizarse correctamente.

<!-- FOTO OPCIONAL: quitar este comentario cuando exista la captura del diseño final.
<img src="../recursos/imgs/pulsar_diseno_pcb.png" alt="Distribución y ruteo de la PCB del reloj en Altium Designer" width="800">
-->

---

## 4. Fabricación y ensamblaje

La etapa de fabricación convirtió el diseño digital en la tarjeta física. El flujo de preparación comprendió las capas de cobre, máscara y serigrafía, el contorno de la placa y los archivos de taladrado. Los **Gerber y taladros** deben corresponder a la misma revisión del diseño y revisarse antes de enviarlos a fabricación.

Con la tarjeta disponible, el ensamblaje se organizó de la siguiente manera:

1. Identificar componentes y referencias de la PCB.
2. Soldar los componentes pequeños, verificando especialmente la orientación del sensor, transistor y diodo.
3. Colocar botones, buzzer y conectores, manteniendo alineadas las hileras de la PULSAR.
4. Inspeccionar las uniones para detectar puentes de estaño o contactos deficientes.
5. Comprobar continuidad y posibles cortocircuitos **sin alimentación**.
6. Instalar la PULSAR y comenzar las pruebas por USB; después incorporar pantalla y batería.

La soldadura del conector de batería también requirió verificar polaridad y aislamiento. Para conectar o retirar módulos se desconectan tanto el USB como la batería.

<!-- FOTO OPCIONAL: puede tomarse hoy, aunque el montaje ya esté terminado.
<img src="../recursos/imgs/pulsar_pcb_ensamblada.jpg" alt="Vista superior de la PCB ensamblada con sensor, botones y etapa del buzzer" width="800">
-->

---

## 5. Programación y carga del firmware

El programa se desarrolló en **C/C++ con el entorno Arduino**, utilizando el paquete de placas de UNIT Electronics. La biblioteca **U8g2** controla la OLED; la conexión Wi-Fi, el almacenamiento de ajustes y la consulta de hora se apoyan en las herramientas del ESP32.

El desarrollo fue progresivo: primero comunicación USB, después botones, buzzer y temperatura; posteriormente la pantalla y, finalmente, el reloj con menús, alarmas y juegos. Esto permitió comprobar cada bloque antes de integrarlo.

<img src="../recursos/imgs/pulsar_prueba_oled.jpg" alt="Programa de prueba de la PCB mostrando temperatura y detección del botón en la OLED" width="600">

*Prueba intermedia de integración de la pantalla, el sensor y los botones.*

### Organización del código

| Archivo | Responsabilidad |
|---|---|
| `Pulsar_Reloj_V3.ino` | Inicio y ejecución del ciclo principal. |
| `Reloj.cpp` | Interfaz, botones, sensor, configuración y coordinación del sistema. |
| `Alarmas.h` | Horarios, repetición, silencio y posposición. |
| `Juegos.h` y `Extras.h` | Lógica de los minijuegos y funciones auxiliares. |
| `Tiempo.h` | Formato de hora, fechas y fase lunar aproximada. |
| `Clima.cpp`, `ClimaParse.cpp` y `Clima.h` | Consulta y validación de datos meteorológicos. |

### Procedimiento de carga

1. Instalar el paquete **Uelectronics ESP32** y la biblioteca **U8g2** en Arduino IDE.
2. Abrir la carpeta completa del programa; sus archivos `.cpp` y `.h` deben acompañar al `.ino`.
3. Seleccionar **PULSAR ESP32-C6**, **USB CDC On Boot: Enabled** y, para V3, **Huge APP: 3 MB, sin OTA**.
4. Compilar. En este proyecto también se utilizó un cargador preparado con Arduino CLI y esptool.
5. Con la placa sin batería y separada de la PCB, conectar un cable USB de datos y seleccionar el puerto reconocido por Windows. El cargador utilizado estaba configurado para **COM3**.
6. Seguir la secuencia de BOOT indicada por el cargador y esperar la confirmación de escritura verificada.
7. Desconectar la alimentación antes de volver a montar la PULSAR en la PCB.

Los ajustes se guardan en memoria no volátil. La carga utilizada conserva esa zona; no requiere borrar toda la memoria.

---

## 6. Funciones e instrucciones de uso

### Configuración inicial y hora

Si no hay una red guardada, la OLED muestra una red temporal `Pulsar-XXXX` y su contraseña. Desde un celular se establece conexión con ella y se abre **`http://192.168.4.1`** para introducir los datos de una red Wi-Fi de 2.4 GHz.

El reloj sincroniza fecha y hora para **Puebla, UTC−6**. Permite elegir formato de **12 horas con AM/PM o de 24 horas**. Si no consigue sincronizar, el menú permite introducir fecha y hora con los botones; al recuperar la sincronización, la hora automática sustituye ese ajuste temporal.

Mientras conserve alimentación puede seguir contando sin internet. Después de una pérdida total de energía puede necesitar sincronizarse o ajustarse nuevamente: no incorpora un reloj externo con pila de respaldo.

### Controles

| Situación | MENU | UP | OK |
|---|---|---|---|
| Pantalla principal | Abrir ajustes | Mostrar salvapantallas | Abrir información; si hay posposición, cancelarla |
| Menú | Volver | Recorrer opciones | Abrir o confirmar |
| Ajuste de alarma | Cancelar | Cambiar valor | Siguiente campo y guardar |
| Alarma sonando | Silenciar | Silenciar | Posponer 5 minutos |
| Información, en V3 | Volver | Siguiente vista | Siguiente vista |
| Juego | Pausa; mantener para salir | Primera acción | Segunda acción |

Hay **tres alarmas** configurables por hora, minutos y días de repetición. La pantalla permanece encendida, ofrece niveles de brillo y activa animaciones tras un periodo de inactividad.

### Temperatura e información adicional

El MCP9808 mide la temperatura cerca de la PCB. La ubicación del sensor y el calor del montaje pueden afectar su relación con la temperatura de la habitación; por ello se añadió una corrección ajustable. Para calibrarla se compara con un termómetro cercano y estable, no con una aplicación meteorológica. [Información del sensor MCP9808](https://www.microchip.com/en-us/product/MCP9808).

El programa incorpora vistas de humedad y temperatura **exteriores**, pronóstico, salida y puesta del Sol, ubicación configurada y fase lunar. Los datos meteorológicos proceden de **Open-Meteo** y dependen de recibir una respuesta válida del servicio; no son mediciones de humedad realizadas por la PCB. La fase lunar se calcula aproximadamente a partir de la fecha. [Documentación del servicio meteorológico](https://open-meteo.com/en/docs).

### Minijuegos

Mantener **OK durante 2 segundos en el salvapantallas** abre el selector; también se accede desde el menú. Los juegos adaptan sus gráficos a los 128 × 64 píxeles de la OLED.

| Juego | Control con UP y OK |
|---|---|
| Pong | Subir y bajar la paleta. |
| Snake | Girar a izquierda o derecha respecto al movimiento. |
| Rompebloques | Desplazar la paleta a izquierda o derecha. |
| Carreras | Cambiar entre los carriles. |
| Atrapa objetos | Mover la canasta para recoger círculos y evitar obstáculos. |

MENU pausa o continúa; mantenerlo aproximadamente 1.5 segundos sale al reloj. Las alarmas tienen prioridad sobre los juegos.

<!-- VIDEO OPCIONAL: activar el enlace cuando exista el archivo.
[Ver demostración del reloj, alarma y juegos](../recursos/videos/pulsar_demostracion.mp4)
-->

### Alimentación

Se comprobó el funcionamiento con la batería de **1200 mAh** sin USB. Su duración depende del brillo, la conectividad y el uso; no se presenta una autonomía medida porque no se realizó una prueba completa de descarga documentada.

El porcentaje de batería requiere un circuito adicional de medición y permanece deshabilitado en esta configuración. Tampoco se utiliza microSD: uno de sus pines comparte la función de control del buzzer en este proyecto.

---

## 7. Diseño y fabricación de la carcasa

<!-- BORRADOR DE CIERRE: esta sección está redactada en pasado por solicitud del autor.
La carcasa aún no se había fabricado al preparar este documento. Confirmar el
proceso real, completar los campos y añadir evidencias antes de publicarla como realizada.
-->

La carcasa se diseñó en **SolidWorks** tomando como referencia las medidas reales de la PCB, la altura de la PULSAR, la pantalla, los botones y la batería. Se distribuyó el volumen interior para sostener los componentes y permitir el acceso al USB, la visibilidad de la OLED y la salida del sonido del buzzer.

El modelado partió de croquis dimensionados y operaciones de extrusión y vaciado. Se incorporaron apoyos internos, aberturas para los controles y una solución de cierre que permite acceder al circuito para mantenimiento. También se consideró ventilación cerca del sensor, evitando presionar la batería o tapar la zona de antena.

El modelo se exportó a **STL**, se preparó en el laminador y se fabricó mediante impresión 3D. Después se realizó el montaje de la electrónica dentro de la carcasa, dejando los cables acomodados y sin tensión sobre sus conexiones.

| Dato del montaje final | Valor real |
|---|---|
| Dimensiones exteriores | **[Completar: largo × ancho × alto, mm]** |
| Material de impresión | **[Completar]** |
| Altura de capa | **[Completar: mm]** |
| Sistema de cierre y fijación | **[Completar: tornillos, encaje u otro]** |

<!-- FOTO OPCIONAL: captura de SolidWorks con el modelo y sus dimensiones.
<img src="../recursos/imgs/pulsar_carcasa_solidworks.png" alt="Modelo de la carcasa del reloj en SolidWorks" width="800">
-->

<!-- FOTO OPCIONAL: tomar únicamente cuando la carcasa exista físicamente.
<img src="../recursos/imgs/pulsar_montaje_final.jpg" alt="Reloj ensamblado dentro de la carcasa impresa en 3D" width="600">
-->

---

## 8. Pruebas y dificultades del desarrollo

Las pruebas se realizaron por etapas para localizar fallos sin cambiar simultáneamente todo el sistema.

| Etapa | Comprobación realizada |
|---|---|
| Comunicación | Reconocimiento del puerto y ejecución del programa mínimo USB. |
| PCB | Respuesta de los tres botones, activación del buzzer y lectura de temperatura. |
| OLED | Presentación de texto y actualización de datos con la pantalla en J1. |
| Reloj | Visualización de hora, fecha, formato AM/PM y navegación. |
| Alimentación | Encendido y funcionamiento con batería sin USB. |
| Software | Pruebas de lógica de alarmas, fechas, controles y juegos en PC. |

Una de las principales dificultades fue la **conexión USB intermitente** en la computadora de desarrollo. Se probaron cables de datos, puertos y otra computadora; finalmente se consiguió programar utilizando una combinación funcional y el modo de arranque adecuado. Se preparó además un paquete portátil para trasladar el programa compilado a la computadora que reconocía correctamente la placa.

Otra dificultad fue la diferencia entre la temperatura indicada y la referencia ambiental. Se incorporó un ajuste, manteniendo claro que una corrección fija no elimina todos los efectos del calor del montaje.

También se observó que **estar conectado al Wi-Fi no garantiza que la consulta del clima haya terminado correctamente**. Este caso destacó la importancia de distinguir el estado de red de la recepción de datos y de no confundir una función programada con una prueba física exitosa.

Para documentar la integración final deben conservarse evidencias de la alarma, los juegos y el montaje mecánico. Las pruebas en PC complementan, pero no sustituyen, la revisión del dispositivo real.

---

## 9. Archivos y conclusiones

- [Descargar el código fuente documentado, versión 3](../recursos/archivos/pulsar_codigo_v3.zip).
- El proyecto editable de PCB, los archivos finales de fabricación y los modelos de SolidWorks/STL deben conservarse junto con su revisión correspondiente.

<!-- Activar estos enlaces únicamente después de añadir los archivos FINALES.
- [Diseño electrónico y archivos de fabricación](../recursos/archivos/pulsar_pcb_final.zip).
- [Carcasa: SolidWorks y STL](../recursos/archivos/pulsar_carcasa.zip).
-->

El proyecto permitió integrar diseño electrónico, ensamblaje, programación y diseño mecánico en un mismo dispositivo. El desarrollo por etapas facilitó identificar problemas y avanzar desde una prueba mínima hasta una interfaz con funciones de reloj y entretenimiento.

La experiencia también mostró que el resultado depende tanto del código como del montaje: la calidad de las conexiones, la disposición del sensor, el acceso a los controles y la organización de los archivos son parte del funcionamiento y de la reproducibilidad del proyecto.
