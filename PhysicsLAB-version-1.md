<img width="859" height="320" alt="image" src="https://github.com/user-attachments/assets/dfcdaf61-3c62-4e2b-b6b6-cb9a81243819" />

## Sistema de adquisición de datos para los laboratorios de Física de la Universidad de Antioquia.

# Guía de inicio rápido.
Por: Luis Felipe Ramírez.

1. Antes de conectar el sistema al computador, por favor instale los siguientes programas:

* Drivers: [text](url) 
* Visualizador (HyperSerialPort2): http://www.hyperserialport.com/ccount/click.php?id=1

2. Conecte el sistema al computador a través de un cable USB y al adaptador de voltaje 
incluido (ver figura 1), ejecute el software HyperSerialPort instalado en el punto anterior y 
configúrelo haciendo clic en el botón “Properties”:
 
Los parámetros de configuración son los siguientes: 
* Select port to connect: Generalmente es aquel diferente a COM1. 
* Bits per second: 115200 
* Data bits: 8 (valor por defecto) 
* Parity: None (valor por defecto) 
* Stop bits: 1 (valor por defecto) 
* Flow Control: None 

2. En el software HyperSerialPort podrá visualizar un menú con cuatro opciones de medida 
(ver sección: “Descripción de las funciones”). Siga las instrucciones en pantalla para 
comenzar la medición deseada. Si no observa el menú ingrese la tecla “m” o revise la 
configuración.

4. Una vez terminada la toma de los datos, estos pueden ser seleccionados y copiados en una 
hoja de cálculo para su posterior análisis.

5. Cuando se muestre nuevamente el menú principal, puede ir de nuevo al paso 3 para 
comenzar otra medida. Puede serle útil limpiar la pantalla del HyperSerialPort con el botón 
“Clear screen”:


<img width="397" height="400" alt="image" src="https://github.com/user-attachments/assets/cd1da0fa-7dd1-4026-a2e2-5985885c93ec" />

Figura 1. Sistema de adquisición de datos. Puertos accesibles al usuario. En el puerto 12V DC conecte el adaptador de 
voltaje incluido.

 
# DESCRIPCIÓN DE LAS FUNCIONES.

### 1. Sensores análogos en AN0, AN1, AN2, AN3 y SPI (termocupla)

Cuando las tarjetas de sensores análogos se conectan a los puertos AN0, AN1, AN2 ó AN3 (ver 
figura 2), el sistema arroja para cada puerto un número entero N entre 0 y 1023 que está 
relacionado con la variable física asociada al sensor correspondiente. Antes de comenzar la 
medida, se le pide al usuario escoger el tiempo entre datos, es decir, el tiempo que transcurre 
entre dos mediciones consecutivas. 
El factor de conversión entre la variable física y el dato arrojado por el sistema está dado en la 
siguiente tabla:

<img width="944" height="251" alt="image" src="https://github.com/user-attachments/assets/e4e34e1c-c947-45e0-937d-a69f3c06d9c9" />

Cuando se usa el sensor de luz, puede calcularse la iluminancia (lx) a partir de la fotocorriente, 
empleando la curva de la figura 3.

El sensor de temperatura solo debe ser conectado al puerto marcado como SPI. En este caso el 
sistema arroja la temperatura en grados centígrados, pudiéndose medir temperaturas entre 0°C y 
1024°C con una resolución de 0.25°C.


<img width="754" height="568" alt="image" src="https://github.com/user-attachments/assets/8d8c4ac1-aee3-4fd0-864c-da8ccd1eb93b" />
 
Figura 2. Ejemplo de conexión entre los sensores análogos y la tarjeta de adquisición de datos. Puede observarse el 
sensor de luz conectado al puerto A1 y el sensor de temperatura (termocupla) conectado al puerto SPI. 
3Basado en las hojas de datos del sensor. Para más información, favor buscar en la hoja de datos respectiva.


<img width="646" height="619" alt="image" src="https://github.com/user-attachments/assets/11a81819-dd18-473d-99d6-ef744a5fc752" />

Figura 3.  Curva reportada en la hoja de datos del sensor que relaciona la fotocorriente con la iluminancia para el caso 
de dos iluminantes: una lámpara fluorescente y el estándar “CIE A”.

### 2. Tiempo de oscuridad para el sensor reflectivo conectado al puerto D7.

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