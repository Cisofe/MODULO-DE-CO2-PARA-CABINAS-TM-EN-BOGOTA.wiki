## Cambios en la PCB

El fabricante escogido para la PCB fue Yahiko. Cuando se recogió la PCB, todos los agujeros tenían tamaños ligeramente menores a los especificados, por lo que se requirió volver a taladrarlos para ajustar su tamaño al correcto y permitir que los componentes THT entraran. El agujero del switch pulsador B3F-4055 tuvo que modificarse en el footprint y en la PCB debido a que 1.2 mm de diámetro no fueron adecuados; hicieron falta 0.3 mm. 

## Ensamble y case

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/Evidencia_soldadura1.jpeg" width="50%">

<img src="https://github.com/Cisofe/MODULO-DE-CO2-PARA-CABINAS-TM-EN-BOGOTA/blob/main/Evidencias/Evidencia_soldadura2.jpeg" width="20%">

Durante el proceso de soldadura en el laboratorio de Mecatrónica de la UNAL, se encontró un error en la construcción de la PCB. Probando la conexión de los pads, se determinó que la causa no se encontraba en el diseño, pues hubiera sido algo encontrado durante las pruebas DRC y ERC; el error se encontró en un pad mal construido, pues pertenece a la Net "VDD" y está en conexión con la Net "GND", generando un cortocircuito. El proceso de soldadura se interrumpió, pues se trata de un problema significativo que impide completamente el funcionamiento de la placa PCB.

## Construccion del case

![Imagen de WhatsApp 2025-07-23 a las 05 15 11_61f49255](https://github.com/user-attachments/assets/648b9cf6-d7df-4778-93aa-b1a7d4518135)


Razón por la cual no se finalizó completamente:
Debido a limitaciones de tiempo y recursos, no se logró implementar el sistema de aire que se había planteado en el diseño inicial.

Qué se logró:
Se construyó el vagón del case a escala, utilizando acetato como material principal y silicona para el ensamblaje.

Qué faltó:

Integrar el sistema de aire.

Completar detalles funcionales del diseño final.