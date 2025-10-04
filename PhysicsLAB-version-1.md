<img width="859" height="320" alt="image" src="https://github.com/user-attachments/assets/dfcdaf61-3c62-4e2b-b6b6-cb9a81243819" />

# Sistema de adquisición de datos para los laboratorios de Física de la Universidad de Antioquia.

**Guía de inicio rápido.**
Por: Luis Felipe Ramírez. 2025

## CONFIGURACIÓN INICIAL

**1.** Conecte el sistema al computador a través del cable USB incluído como se muestra en la Figura 1.

<img width="397" height="400" alt="image" src="https://github.com/user-attachments/assets/cd1da0fa-7dd1-4026-a2e2-5985885c93ec" />

`Figura 1. Sistema de adquisición de datos. Puertos accesibles al usuario. En el puerto USB se conecta el cable USB-mini que vincula el sistema con un computador.`

**2.** Descargue y descomprima la carpeta con el software PhysicsLAB:
https://sourceforge.net/projects/physicslab/files/PHYSICSLAB_V1_0.zip

**3.** Ejecute el archivo PhysicsLab_V1_0.exe que se encuentra en la carpeta descargada en el punto anterior.

**4.** Seleccione el puerto asociado al sistema de adquisición de datos y haga clic en el botón "CONECTAR". Aproximadamente 5 segundos después, este botón pasará a llamarse "DESCONECTAR", confirmando así la conexión exitosa con el sistema de adquisición de datos. Ver Figura 2.

**5.** El software PhysicsLAB contiene las funciones "Sensores analógicos", "Sensores SPI", "Fotocompuertas" y "Salidas digitales" que se acceden desde las pestañas superiores. Asímismo, en las pestañas inferiores se pueden escoger tres tipos de visualización de los datos (ver Figura 2):

* Gráfica: Muestra gráficamente y en tiempo real la serie de datos provenientes de los sensores.
* Histograma: Muestra gráficamente y en tiempo real el histograma de frecuencias de la serie de datos proveniente de los sensores.
* Consola: Muestra en texto plano la información sin procesar proveniente del sistema de adquisición de datos.

<img width="541" height="365" alt="PhysicsLAB_puerto_small" src="https://github.com/user-attachments/assets/e2d6f582-8305-442f-b128-104ce811d06d" />

`Figura 2. Software PhysicsLAB desarrollado específicamente por el autor para el sistema de adquisición de datos. Se muestra el proceso de conexión y las pestañas con las distintas funciones y opcines de visualización.`

A continuación se muestran los tipos de mediciones que se pueden hacer con los distintos sensores que integran el sistema de adquisición de datos.


## DESCRIPCIÓN DE LAS FUNCIONES.

### 1. Sensores analógicos en los puertos AN0, AN1, AN2 y AN3

Los sensores analógicos entregan un voltaje entre 0 y 3.3 V relacionado con la variable física a medir. A su vez este voltaje es digitalizado por el ADC interno de cada puerto analógico del sistema de adquisición de datos. El ADC interno es de 10 bits y genera un número N que está relacionado con la variable física como se muestra en la Tabla 1.

<img width="944" height="251" alt="image" src="https://github.com/user-attachments/assets/e4e34e1c-c947-45e0-937d-a69f3c06d9c9" />

`Tabla 1. Relación entre la variable física de cada sensor y el número N de 10 bits arrojado por el ADC interno del sistema de adquisición de datos. Basado en las hojas de datos del sensor. Para más información, favor buscar en la hoja de datos respectiva.`

Cuando las tarjetas de sensores analógicos se conectan a los puertos AN0, AN1, AN2 ó AN3 (ver Figura 1), el programa PhysicsLAB nos puede arrojar tres tipos de datos:
* El valor de 10 bits arrojado por el ADC interno del puerto.
* El voltaje de salida del sensor.
* El valor de la variable física asociada al sensor.

Para escoger entre estos tres tipos de dato, por favor selecciona la opción deseada en cada puerto como se muestra en la Figura 3.

Luego de escoger la opción para cada puerto, se debe seleccionar el tiempo entre datos, es decir, el tiempo que transcurre entre dos mediciones consecutivas (ver Figura 3). Finalmente haces clic en el botón INICIAR para comenzar el registro de los datos.

<img width="540" height="178" alt="PhysicsLAB_seleccion_sensor_small" src="https://github.com/user-attachments/assets/d7594215-1ec5-4c87-b9f7-ff34c6a12485" />

`Figura 3. Selección del tipo de dato en cada puerto y del tiempo entre medidas consecutivas. Se muestra además el botón de calibración del cero, que al presionarse, resta el valor de voltaje actual a todos los valores de voltaje que siguen.`

**_Ejemplo: Midiendo intensidad de luz._**

<img width="754" height="568" alt="image" src="https://github.com/user-attachments/assets/8d8c4ac1-aee3-4fd0-864c-da8ccd1eb93b" />
 
`Figura 4. Ejemplo de conexión entre los sensores análogos y la tarjeta de adquisición de datos. Puede observarse el 
sensor de luz conectado al puerto A1 y el sensor de temperatura (termocupla) conectado al puerto SPI. 
3`

En la Figura 4 se muestra el sensor de luz AMS104 conectado al puerto A1 usando uno de los cables incluídos. En este caso se ha seleccionado la opción Iluminancia (AMS104) en el programa PhysicsLAB, de modo que en el indicador respectivo, se tendrá el valor de la foto-corriente (μA). Este valor de foto-corriente puede luego ser convertido a iluminancia (lx) empleando la curva de la Figura 5.

<img width="608" height="431" alt="sensor_luz_temp" src="https://github.com/user-attachments/assets/f6600d14-3080-46f0-b630-2cae771663a5" />

`Figura 5.  Curva reportada en la hoja de datos del sensor que relaciona la fotocorriente con la iluminancia para el caso de dos iluminantes: una lámpara fluorescente y el estándar “CIE A”.`

### 2. Sensores SPI.

El sensor de temperatura solo debe ser conectado al puerto marcado como SPI. En este caso el 
sistema arroja la temperatura en grados centígrados, pudiéndose medir temperaturas entre 0°C y 
1024°C con una resolución de 0.25°C.







### 3. Tiempo de oscuridad para el sensor reflectivo conectado al puerto D7.

Cuando el sensor reflectivo es conectado al puerto D7 (ver figura 4), el sistema arroja el tiempo 
(us) que dura una interrupción del haz. Esta función es muy útil para la medida de velocidades.

3. Tiempos de transicion claridad -> oscuridad para el sensor reflectivo conectado al puerto D7. 
Cuando el sensor reflectivo es conectado al puerto D7 (ver figura 4), el sistema arroja los tiempos 
(ms) en que se produce una interrupción del haz. Esta función es útil en diversos experimentos de 
mecánica como el cálculo de velocidad en función del tiempo haciendo uso de una cinta o polea 
ranuradas perpendiculares al haz.

4. Tiempos de transicion claridad <-> oscuridad para el sensor reflectivo conectado al puerto D7. 
Cuando el sensor reflectivo es conectado al puerto D7 (ver figura 4), el sistema arroja los tiempos 
(ms) en que se produce un cambio de la luz incidente en el sensor. Esta función es útil en diversos 
experimentos de mecánica como el cálculo de la velocidad máxima de un péndulo en función del 
tiempo.

<img width="450" height="336" alt="image" src="https://github.com/user-attachments/assets/d3231d3e-dd62-43db-828b-3d8c9c1a2781" />
Figura 4. Conexión del sensor reflectivo (E3F-R2N1) al sistema de adquisición de datos.
 
La tarjeta usada en este sistema es la “ChipKIT Uno32” con la siguiente correspondencia entre los puertos del sistema:

<img width="1034" height="135" alt="image" src="https://github.com/user-attachments/assets/5fdbe440-ee42-4199-bca6-c42b2cbcf291" />

ENLACES DE LAS HOJAS DE DATOS

Sensor de luz AMS104W: 
http://pewa.panasonic.com/assets/pcsd/catalog/napica-catalog.pdf 

Sensor de humedad HIH4000: 
http://www.phanderson.com/hih-4000.pdf 

Sensores de presión MPXV5004DP y MPXV5100DP:
http://www.freescale.com/files/sensors/doc/data_sheet/MPXV5004G.pdf
http://cache.freescale.com/files/sensors/doc/data_sheet/MPX5100.pdf

Sensor de campo magnético: 
http://www.allegromicro.com/~/media/Files/Datasheets/A1301-2-Datasheet.ashx

Sensor de temperatura:
http://datasheets.maximintegrated.com/en/ds/MAX6675.pdf 

Instituto de Física, Universidad de Antioquia, 2025. 
Contacto: luisf.ramirez@udea.edu.co