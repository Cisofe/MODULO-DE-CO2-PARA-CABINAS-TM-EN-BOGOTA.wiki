## Imágenes sobre los diseños creados (papel/tablero) sobre las tecnologías a usar

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/PCB%20boceto.jpeg" alt="Boceto" width="40%">

## Diseño de PCB en KiCad

**Parte frontal:**

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB_Front_Modulo_CO2_de_bus_TM.png" alt="PCB_parte frontal" width="60%">

<a href="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB_Front_Modulo_CO2_de_bus_TM.pdf" target="_blank" title="PCB_parte frontal.pdf">PCB_parte frontal</a>

<br>

**Parte trasera:**

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB_Back_Modulo_CO2_de_bus_TM.png" width="60%">

<a href="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB_Back_Modulo_CO2_de_bus_TM.pdf" target="_blank" title="PCB_parte trasera.pdf">PCB_parte trasera</a>

<br>

Para el diseño de KiCad, se hizo uso de la herramienta "Saturn PCB Design Toolkit Version 8.41" específicamente para determinar con precisión el ancho de las trazas encargadas de llevar la corriente al circuito, como lo es la que conecta al jack barrel con el buck regulador, y la que conecta al condensador "bulk" electrolítico. El estandar empleado para la configuración de la herramienta fue “Standard for Determining Current-Carrying Capacity in Printed Board Design”, más conocido como IPC-2152. La corriente se determinó utilizando los valores máximos que cada componente podría alcanzar, lo cual resultó en una estimación de 1.2295 A para la salida del Buck regulador, aunque se terminó usando el valor de salida continua del buck, 1.5A. Para 1.5A, parámetros generales y un "Aumento de temperatura" de 15°C, un peso de base de cobre de 1 oz y un espesor de recubrimiento o chapado de 18 um, se obtuvo que el ancho del conductor debería ser 0.7058 mm. En el caso de la corriente proveniente del adaptador, 2A, bajo los mismos parámetros, se obtuvo que el ancho de la pista debería ser de 1.0496 mm. 

El cálculo de la corriente máxima utilizada en el circuito se hizo de acuerdo a los siguientes:

* **Sistema de control de ventilador:** Cada ventilador consumme 0.26A, por lo tanto: 0.26*2=0.58 A
* **Módulo SD:** No es exactamente conocido, pero una estimación de 200 mA proporciona un rango de seguridad suficiente, sobre todo durante los procesos de escritura y lectura. <a href="https://electronics.stackexchange.com/questions/33472/how-much-current-does-a-microsd-card-use" target="_Blank" title="electronics.stackexchange.com"> Foro de ingeniería</>
* **Módulo Adafruit SCD-40:** De acuerdo al datasheet, el sensor máximo puede consumir 137 mA con un VDD=5V. <a href="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/Datasheets_lib/Sensirion_CO2_Sensors_SCD4x_Datasheet.pdf" target="_Blank" title="SCD4x"> Sensirion Datasheet </>
* **ESP32-WROOM:** Por su parte, la esp puede requerir grandes valores de corriente, especialmente al enviar y recibir datos por Wi-Fi. En el proyecto se usan modo "AP + STA", para dar un margen de seguridad se consideran 300 mA.



* **Led Rojo:** (3.3 V - 1.8 V)/120=12.5 mA De acuerdo al mínimo voltaje que consume el led.



## Diseño esquemático del circuito

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/Schematic_Modulo_CO2_de_bus_TM.jpg" width="60%">

<a href="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/Schematic_Modulo_CO2_de_bus_TM.pdf" target="_blank" title="Schematic.pdf">Schemathic</a>

## Diseño 3D de la PCB

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB-3D-Images/3D-Modulo%20CO2%20de%20bus%20TM-Front.png" width="60%" title="Parte frontal">

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/PCB-3D-Images/3D-Modulo%20CO2%20de%20bus%20TM-Back.png" width="60%" title="Parte trasera">

**Archivos Gerber**

<a href="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/PCB/Gerbers_Modulo_CO2_de_bus_TM.pdf" target="_blank" title="Gerbers.pdf">Gerbers y mapa de perforaciones</a>

## Diseño de PCB layout


## Fotografías de la PCB fabricada

**Parte frontal**

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/pcb_layout_Front.jpeg" width="50%" title="Parte frontal">

**Parte trasera**

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/pcb_layout_Back.jpeg" width="50%" title="Parte trasera">

## Imagen de la PCB con componentes soldados

**Parte frontal**

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/Evidencia_soldadura_smd.jpeg" width="40%" title="Parte frontal">

## Imagen de la PCB con los sensores, actuadores y demás componentes interconectados

**Diríjase al apartado de Evidencias para más información.**
