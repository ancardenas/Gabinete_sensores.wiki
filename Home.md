
# Gabinete de Cultivo Interactivo

## Objetivo General

Desarrollar un sistema embebido que permita generar un ambiente controlado para cultivo de plantas de difícil cuidado o que no sean endémicas de Bogotá DC, Colombia.

## Objetivos Específicos

- Diseñar un sistema embebido que permita la medición y el control de variables ambientales como la humedad del suelo, la humedad del aire, la temperatura  y la iluminación sobre varios tipos de cultivo.
- Desarrollar una placa electrónica que permita integrar los sistemas de sensores y actuadores involucrados en el funcionamiento del sistema embebido.
- Construir un gabinete que contenga el cultivo y el sistema embebido integrándolo en un producto terminado.
- Proporcionar al usuario una interfaz intuitiva que le permita interactuar con el dispositivo, teniendo la posibilidad de modificar su configuración y obtener datos de interés relacionados con el cultivo.
- Propiciar una relación pedagógica entre el dispositivo y el usuario, dando información e indicaciones de interés relacionados con el proceso de cultivo.
- Reconocer visualmente la insuficiencia de algunos nutrientes en el cultivo.
- Aplicar algunos nutrientes al cultivo integrando fertilizantes al sistema de riego automático.

## Alcance

Se espera que a partir de un prototipo desarrollado con la planta c**annabis sativa**, se puedan expandir las funcionalidades del producto hacia varios tipos de plantas como ornamentales, medicinales y de consumo.

## Prototipo General

Este prototipo es pensado para un planta mediana o pequeña, cuyas dimensiones no superen un metro de largo, 50 cm de profundidad y 50 cm de ancho. El gabinete permitirá tener un control de variables ambientales usando sensores de humedad del suelo, del aire y temperatura integrados con un subsistema de riego, ventilación e iluminación. Además tiene integrado un sistema de comunicación con una app interactiva con el usuario para monitorear y configurar las variables ambientales de la planta.

![proto](https://user-images.githubusercontent.com/43111878/198854605-61e3b4ce-93d3-44c0-b652-8f27cc02da34.png)
![proto2](https://user-images.githubusercontent.com/43111878/198854609-dfcb051c-76a3-4b56-9053-4fa9e6669214.png)

A continuación se presenta un diagrama detallado de las partes que componen el gabinete.

![proto3](https://user-images.githubusercontent.com/43111878/198854618-a749c7e1-5f11-4e3c-8ab5-1f0fc23fef40.png)
![proto4](https://user-images.githubusercontent.com/43111878/198854710-31c7943b-5f1b-4c02-9282-46b1c502842f.png)


## Diseño del montaje Físico del Gabinete
El prototipo del montaje real del gabinete será construido principalmente con tubos de PBC que estarán forrados por capas de una tela especial que permitirá el aislamiento de la temperatura y humedad del aire. La estructura interna se muestra a continuación.
![imagen_2022-11-08_015931221](https://user-images.githubusercontent.com/43111878/204813030-b5071482-e026-4525-9853-673c2b2a0b6b.png)
![imagen_2022-11-08_020037346](https://user-images.githubusercontent.com/43111878/204813065-48a28185-2a63-4fec-80f6-216dee84fd0b.png)
![imagen_2022-11-08_020129121](https://user-images.githubusercontent.com/43111878/204813238-15286fcb-cb25-4a3d-bf27-65cb80a71070.png)
![imagen_2022-11-08_020159635](https://user-images.githubusercontent.com/43111878/204813109-b3b95b4b-175e-43f8-93a8-59195f45e41a.png)

Link: https://www.tinkercad.com/things/6LdH1dYGvoj-smashing-kieran/edit?sharecode=nSovXMU90_n3xCjWqnNu4kP3t_8Dn3nVBmQDefa91Ts
## Construcción del gabinete Físico

El diseño de la estructura del gabinete físico se desarrollo en base a las simulaciones en thinkercad que se realizaron previamente pensando en el tamaño de las cajas en donde estarán las placas de cada uno de los subsistemas de proyecto. Adicionalmente se tuvo muy en cuenta la ubicación teniendo en cuenta la función que tendrá cada módulo y periférico.

En primer lugar la cámara debe estar ubicada a la altura de la s hojas de la planta para así hacer un buen reconocimiento y posteriormente el diagnostico de la planta adecuado. En segundo lugar se debe tener en cuenta que el gabinete eléctrico y el tanque de agua que debe ser mucho más alto que la altura de la matera.  Por último se ubicaron las placas teniendo en cuenta las longitudes de los cables y protocolos de comunicación para evitar ruido o fallos en la comunicación entre placas.

![imagen_2022-11-27_123729429](https://user-images.githubusercontent.com/43111878/204816226-397c4b67-b4f4-4295-a6f6-2a8a1596f2ac.png)

![imagen_2022-11-27_123637821](https://user-images.githubusercontent.com/43111878/204816586-db7a8fc1-a524-41fe-a5e0-9a660b5d0ec6.png)


La construcción física se realizo usando tubos de PVC de media pulgada y distintas conexiones para los tubos, adicionalmente se implemento una cubierta de una tela especial de dos capas para el aislamiento térmico y de luminosidad y así poder controlar mejor las variables ambientales.
## Requerimientos Funcionales

El sistema debe ser capaz como mínimo de satisfacer los siguientes requisitos funcionales:

- Medir y controlar variables ambientales como humedad del suelo, humedad, temperatura e iluminación para diferentes tipos de cultivos.
- Permitir el uso de configuraciones diferenciadas para distintas plantas y sus necesidades.
- Comunicarse con el usuario por medio de una interfaz intuitiva que le permita interactuar con el dispositivo y modificar su configuración.
- Reconocer visualmente la sintomatología presente en la planta por falta de nutrientes (nitrógeno, potasio y fósforo).
- Controlar la insuficiencia de nutrientes integrando distintos fertilizantes al riego automático del sistema por medio de bombas peristálticas y electroválvulas.

## Requerimientos No Funcionales

De igual forma, el sistema debe cumplir los siguientes requerimientos no funcionales:

- Garantizar el funcionamiento estable del sistema bajo diversas condiciones climáticas.
- Cumplir las regulaciones y parámetros de seguridad establecidos.
- Ser claro e intuitivo en cuanto al uso del dispositivo.
- Tener un apropiado manejo de la información y datos personales de los usuarios.
- Utilizar únicamente bandas del espectro que sean permitidas y no representen un riesgo para la salud (bandas ISM).
- Funcionar correctamente estando conectado en la red eléctrica colombiana.

## Proceso de diseño

Inicialmente se dividió el problema en 5 grandes bloques, entre los cuales destacan 1) El bloque de sensores (dividido a su vez en 2 grupos de trabajo, sensores ambientales y cámara), 2) El bloque de actuadores (dividido de igual forma en 2 grupos trabajo, sistema de riego y actuadores en general) y por último el bloque de comunicación y aplicación, asignado a un único grupo.

![grup1](https://user-images.githubusercontent.com/43111878/198854736-3d69c7e7-807d-4ee8-b99b-5e86f9360b01.png)

Link del drawio: [https://app.diagrams.net/#G1b3OF5PxyppTek-gCP5kSNSraNXScLcmR](https://app.diagrams.net/#G1b3OF5PxyppTek-gCP5kSNSraNXScLcmR)

Posteriormente, luego de varias modificaciones se decidió dividir el hardware y las funcionalidades del dispositivo en 5 PCB’s, asignadas cada un grupo. La placa #1 es la placa principal  , esta asignada al grupo de sensores ambientales y tiene por función coordinar el resto de placas, haciendo el sensado de distintas variables y enviando señales de control hacia los sistemas de actuadores. ****

La placa #2 o placa secundaria, corresponde a la encargada del proceso de reconocimiento visual y su función es detectar la deficiencia de alguno de los nutrientes principales (nitrógeno, fósforo y potasio) por medio del análisis de la sintomatología de la planta. Esta placa recibe el comando de activación y envía el estado de la planta por medio de bluetooth a la placa principal. 

La placa número 3, se encarga de la transmisión de las señales de control que permiten la activación y correcto funcionamiento del los sistemas de iluminación, temperatura y control de humedad al interior de gabinete de cultivo; se presenta el esquema de conexión de la iluminación que favorece el crecimiento de la plantas y la iluminación requerida para la captura de imágenes, así como como la activación tanto del humidificador (requerido para el control de humedad) como de los ventiladores de control de temperatura.       

La placa 4, encargada de activar y controlar el sistema de riego y fertilizantes,  recibe 5 señales de control dadas por la ESP32  de la placa 1 por medio de un conector RJ45. Estas señales de control activan las 3 bombas peristálticas que dosifican el fertilizante al tanque general.  Las 2 señales restantes activan y desactivan las electroválvulas de llenado y descarga de tanque general. Por lo tanto, la PCB posee 5 relés que se activan por medio de 5 transistores BT2222. 

![grup2](https://user-images.githubusercontent.com/43111878/198854855-d69f5304-53aa-4ff8-b6b1-fff8cc973224.png)

Link del drawio: [https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1](https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1)

**Diagrama de flujo**

![grup3](https://user-images.githubusercontent.com/43111878/198854988-826444a2-5acf-4f6d-bb17-9f396a110ffa.png)

Link del drawio:[https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1](https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1)

En la siguiente sección se presenta información del trabajo desarrollado por cada subgrupo y su aporte al producto final.

## Diagrama de flujo interactivo: [[Diagrama de flujo](https://prezi.com/view/4d9pep3KKW4OjUml6vt5/)]
## Manual de usuario: [[Manual de usuario](https://www.notion.so/Manual-de-usuario-3a8f7d40c86f41afb9b18857a9a5306c)]
## Otros grupos: [[Teams](https://www.notion.so/2ee2490e79494423be8359d6bdf6a2ad)]

<html>
<body>
<!--StartFragment--><h1>Grupo de Sensores</h1>

<h1>Introducción</h1>
<p>El grupo de sensores ambientales esta encargado del diseño y fabricación de la placa principal (PCB #1), es por tanto que el presente documento muestra una interacción completa con el resto de equipos.  A lo largo del texto se explican con detalle los diferentes sensores a usar con sus respectivos especificaciones técnicas y eléctricas.</p>
<p>Adicionalmente se explica en un diagrama de flujo como los diferentes sensores van gobernando el funcionamiento de todo el sistema y como la unidad central de procesamiento a través del tiempo va tomando decisiones con el fin de habilitar o deshabilitar procesos en el resto de las de placas.</p>
<h1>Diagrama flujo</h1>
<hr>
<p>En el siguiente diagrama se muestra a detalle el flujo lógico de operaciones e instrucciones que desarrolla en sistema en general. Por medio de distintos colores se representa cada subsistema del gabinete que se describen más claramente en la parte superior izquierda.</p>
<p>Como podemos notar el sistema requiere de un pequeño proceso de configuración e instalación del gabinete previo a su funcionamiento autónomo en el cual debe ubicar la planta, el sensor de humedad de suelo y además ingresar la configuración inicial del ambiente (la información más detallada de este paso se presenta en el manual de usuario), una vez se acaba este proceso lo ideal es que el usuario mantenga la puerta cerrada para que le sistema sea controlable, puesto que como se logra ver en el diagrama una vez se detecte que la puerta está abierta el sistema se detiene mediante una interrupción (a excepción del ciclo lumínico) en la cual solo se le notifica al usuario por medio de la interfaz de usuario que se debe cerrar la puerta para que el sistema funcione normalmente.</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198855325-a27922b6-c507-4260-8098-660a699f558e.png" alt="flujo.PNG"></p>
<p><a href="https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1"> Link del drawio: (Click aquí)</a></p>

<p>Una vez el sistema se asegure de que la puerta está cerrada el sistema continua con su ciclo habitual. Cada 24 horas la cámara hará el reconocimiento visual en el cual obtendrá una serie de datos a partir de los colores y aspecto general de la planta con los cuales se hará un diagnóstico del estado de la planta y con ello se determinará la insuficiencia de algunos minerales y nutrientes que necesite la planta, en caso tal de necesitar dicho nutrientes se enviaran dichas señales al subsistema de riego, el cual tendrá integrado distintos fertilizantes líquidos los cuales se incluirán en el tanque de riego del sistema. Por otro lado el nivel del agua requerido para cada riego se determina a partir del sensor de humedad del suelo el cual enviará información al subsistema de riego para determinar la cantidad de agua por cada riego. Cuando se inicia el proceso de riego este subsistema será retroalimentado con los datos de un sensor ultrasonido que estará midiendo el nivel de agua en el tanque principal de agua.</p>
<p>Por otro lado si ya pasaron las 11:00 horas del día empezara otro pequeño ciclo de cada 30 minutos que estará midiendo constantemente la temperatura y humedad del aire, una vez obtenido estos datos se registran y envían a la interfaz para que el usuario pueda llevar un registro que estas variables, seguido de esto se procede a activar el subsistema de ventilación que estará compuesto por dos ventiladores y una resistencia térmica con las cuales se busca controlar y regular el ambiente teniendo en cuenta la configuración dada por el usuario.</p>


<h1>Ubicación de la placa en el gabinete</h1>
<p>A continuación se muestra la ubicación de la placa con su correspondiente caja de protección entre las paredes del gabinete.</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198855850-3013fd5c-639e-42cd-9b38-4f38974f9256.png" alt="ubi.PNG"></p>
<p><a href="https://www.tinkercad.com/things/cttwaSxydF5-tremendous-elzing/edit?sharecode=U4ZYGnbRZeJ7xzlDoMFKzkQm_rfIW2C9nGhcFig4zmA"> Link del tinkerkad: (Click aquí)</a></p>

<h1>Caja de protección</h1>
<p>Ahora se presenta la caja de protección de la PCB, con las siguientes dimensiones:</p>
<p>100[mm]x100[mm]x22[mm]. (AnchoxLargoxAlto)</p>
<p>La caja contará con 2 orificios laterales (señalados con el color blanco), el primero de 80[mm]*18[mm] (Alimentación + señales de control a otras placas) y el segundo de  70[mm]*18[mm] (Sensores + Programación).</p>


<p><img src="https://user-images.githubusercontent.com/43111878/204840411-9ed0c9f8-0b35-4f57-9f4c-47a43c52aae4.png" alt="flujo.PNG"></p>
<p><img src="https://user-images.githubusercontent.com/43111878/204839997-7c466b7d-472f-482f-8c13-b1cf45a6bebc.png" alt="flujo.PNG"></p>
<p><a href="https://www.tinkercad.com/things/9OYOvPRxmuu-grand-lappi/edit?sharecode=AvIzJ8wpMZNgX7FEJ70_fcVpYY7IL9QEZONVrfTU7A8"> Link del tinkerkad: (Click aquí)</a></p>

<h1>System On Chip</h1>
<hr>
<p>El siguiente diagrama representa los diferentes periféricos de la SP32 que serán usados para el desarrollo de nuestra solución (el diagrama incluye parcialmente el hardware usado para todo el sistema, puesto que el énfasis del grupo radica inicialmente en el sensado de variables ambientales):</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198856047-1774955a-19c7-4b92-9e3c-67b1a7a1ba1e.png" alt="flujo.PNG"></p>
<p><a href="https://app.diagrams.net/#G1AdPZs84_6RqN8Ow9WrRI5wnvGkqUJpMU"> Link del drawio: (Click aquí)</a></p>

<h1>Tiempos de Activación de Sensores</h1>
<hr>
<p>En la siguiente tabla se muestra un diagrama de Gantt en el cual se muestra detalladamente el ciclo del sistema y las actividades que se realizan en cada parte del ciclo, así como su tiempo de muestre incluido entre paréntesis en la descripción de cada actividad).</p>
<p><img src="https://user-images.githubusercontent.com/43111878/198856146-37d539af-2166-434f-a7b0-8ff4e8d382ec.png" alt="timepos.PNG"></p>
<h1>Potencia</h1>
<p>Potencia total consumida: 2604 [mW]</p>
<p>En la siguiente tabla se muestra los datos detallados de la potencia requerida para el subsistema.</p>

Periférico | Corriente (mA) | Voltaje (V) | Potencia (mW)
-- | -- | -- | --
Humedad del suelo (LM393) | 35 | 3.3 | 155,5
Humedad del aire y temperatura (DHT11) | 1 | 3.3 | 3,3
Ultrasonido (HC-SR04) | 60 | 5 | 300
ESP (WROOM-32) | 650 | 3.3 | 2145


<h1>Descripción de Sensores</h1>
<h2>1. Sensor de temperatura y humedad (DHT11):</h2>
<h3>1.1 ¿Cómo funciona?</h3>
<p>El sensor de humedad cuenta con dos microsensores calibrados en función de la humedad relativa del área o la zona. Las magnitudes medidas por el sensor de humedad se transforman en una señal eléctrica normalizada, cuya intensidad suele estar comprendida entre 4 y 20 mA. Un material semiconductor es el encargado de determinar con precisión los valores de humedad y temperatura que se corresponden con la señal emitida [2].
</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198856337-ddba7fc3-2492-4116-9d02-47bbf5c4afec.PNG"></p>

<h3>1.2 Especificaciones técnicas</h3>
<ul>
<li>Voltaje de Operación: 3V - 5.5V DC</li>
<li>Rango de medición de humedad: De 20 a 90% RH</li>
<li>Precisión de medición de humedad: 2% RH</li>
<li>Resolución Humedad: 1%RH</li>
<li>Tiempo de sensado: 30 seg</li>
</ul>
<h3>1.3  Especificaciones ambientales</h3>
<ul>
<li>Rango de medición de temperatura: 0°C a 50 °C</li>
<li>Precisión de medición de temperatura: &lt;±2 °C</li>
<li>Resolución Temperatura: 1°C</li>
</ul>
<h3>1.4  Ubicación del sensor en el gabinete</h3>
<p>Como se muestra en la imagen este se usarán dos sensores dentro del gabinete para medir la humedad del aire y la temperatura, debido a que esta medida varia respecto a la ubicación espacial del sistema, razón por la cual se decidió utilizar dos sensores distanciados uno del otro como se muestra en la siguiente imagen.</p>
<p><img src="https://user-images.githubusercontent.com/43111878/198856405-b582cc6b-0ed5-42a1-bc7b-ce647be21649.png"></p>
<h2>2. Sensor de humedad del suelo (LM393):</h2>
<p><img src="https://user-images.githubusercontent.com/43111878/198856421-037844ad-86ea-43a5-bfc6-ffa3a1fd3196.png"></p>
<h3>2.1 ¿Cómo funciona?</h3>
<p>El sensor se compone de dos partes fundamentales, un comparador lm393 y una sonda con dos conductores que se introduce en la tierra y se comporta como una resistencia variable cuya resistencia varía dependiendo del contenido de humedad del suelo, a mayor humedad en la tierra menor será la resistencia del sensor, esto se explica debido a que la conductividad del sensor aumenta en medida que el medio en más húmedo y al aumentar la conductividad se disminuye la resistencia [3].</p>
<p>Usando la resistencia del sensor tenemos una salida analógica de la medición y usando un módulo comparador LM393 podemos obtener una salida digital de la humedad, adicionalmente este módulo presenta un potenciómetro variable con el cual se puede regular la sensibilidad de la medición.</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198856453-cf547b45-bc04-4676-8f3f-f97d475343db.jpg"></p>

<h3>2.2 Especificaciones técnicas</h3>
<ul>
<li>Voltaje de funcionamiento: 3.3 V a 5 V.</li>
<li>Salida de voltaje: Análoga (0-Vcc) y digital (0, 1).</li>
<li>Conexión: 4 pines (Vcc, GND, A0, D0).</li>
<li>Dimensiones: 32 mm x 14 mm x 7 mm.</li>
</ul>
<h3>2.3  Ubicación del sensor en el gabinete</h3>
<p><img src="https://user-images.githubusercontent.com/43111878/198856613-24b83034-1963-4572-ba6e-e39bce7bd7f8.png"></p>
<h2>3. Sensor de nivel de agua (Ultrasonido - HC-SR04):</h2>
<p><img src="https://user-images.githubusercontent.com/43111878/198856534-b0320e19-fef1-44a7-a582-ad4714ba0161.jpg"</p>
<h3>3.1 ¿Cómo funciona?</h3>
<p>Su función principal será medir la distancia entre el sensor y el agua permitiendo saber la cantidad de agua contenida en el tanque, así como en los tanques de fertilizante, así como la cantidad de fertilizante que se agrega a este.</p>
<p>Dimensiones del producto: 60mmx20mmx8mmM393</p>
<h3>3.2 Especificaciones técnicas</h3>
<ul>
<li>Voltaje de Operación: 5V DC</li>
<li>Corriente de reposo: &lt; 2mA</li>
<li>Corriente de trabajo: 15mA</li>
<li>Rango de medición: 2cm a 450cm</li>
<li>Precisión: +- 3mm</li>
<li>Ángulo de apertura: 15°</li>
<li>Frecuencia de ultrasonido: 40KHz</li>
<li>Duración mínima del pulso de disparo TRIG (nivel TTL): 10 μS</li>
<li>Duración del pulso ECO de salida (nivel TTL): 100-25000 μS</li>
<li>Dimensiones: 45<em>20</em>15 mm</li>
<li>Tiempo mínimo de espera entre una medida y el inicio de otra 20ms (recomendable 50ms) [4]</li>
</ul>
<h3>3.3  Ubicación del sensor en el gabinete</h3>
<p><img src="https://user-images.githubusercontent.com/43111878/198856550-0b93f5dc-b88e-4b94-94eb-58bcd7ac7063.png"></p>
<h2>4. Sensor de puerta abierta (Switch Contact):</h2>
<h3>4.1 ¿Cómo funciona?</h3>
<p>Su función es responder en el momento que la puerta sea abierta con el fin de poder monitorizar el tiempo que esta, permanece en este estado, y dar los avisos cuando la puerta dure demasiado tiempo abierta.</p>
<p><img src="https://user-images.githubusercontent.com/43111878/198856664-ca690750-2b30-487b-a14f-15df28a59b8b.png"></p>

<p>Básicamente este periférico es un interruptor controlado eléctricamente que cuando se cierre la puerta permite el flujo de corriente y cerrara el circuito eléctrico.</p>
<h3>4.2 Ubicación del sensor en el gabinete</h3>
<p><img src="https://user-images.githubusercontent.com/43111878/198856677-67b7f416-ca4a-4c58-9bb5-83c69e93293a.png"></p>

<h2>5. Reloj de tiempo real (RTC - DS3132N):</h2>
<h3>5.1 ¿Cómo funciona?</h3>
El Módulo de Reloj RTC de Alta Precisión DS3231 es un reloj I2C de tiempo real (RTC) extremadamente preciso y de bajo costo con un oscilador de cristal integrado de temperatura compensada (TCXO) y cristal. El dispositivo incorpora una entrada de batería y mantiene la hora exacta cuando se interrumpe la alimentación principal al dispositivo. La integración del resonador de cristal mejora la precisión a largo plazo del dispositivo y reduce el recuento de piezas en una línea de fabricación. El RTC mantiene información de segundos, minutos, horas, días, fechas, meses y años. 

<p><img src="https://user-images.githubusercontent.com/43111878/204837345-aad9ccef-6e17-41c1-b1de-e1d2ee9413cb.PNG"></p>
<h3>5.2 Ubicación del sensor en el gabinete</h3>
<p><img src="https://user-images.githubusercontent.com/43111878/204837386-d0f95203-306e-400b-8c56-060f773782af.PNG"></p>
<h1>Esquemáticos general en Kicad</h1>
<p>A continuación se presentan los esquemáticos usados para la placa principal, en la cuál destacan las conexiones de los sensores, el programadoación con otros grupos a través de los conectores RJ45.</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198856735-75bad59c-3f69-468d-9eea-aca00cb258ad.png"></p>
<p><img src="https://user-images.githubusercontent.com/43111878/198856739-771eed86-24fb-4e52-92bb-b4ee9cb29885.png"></p>
<p><img src="https://user-images.githubusercontent.com/43111878/198856742-cc6ba577-e363-4a13-9454-ef77688e1f3d.png"></p>
<h1>Fabricación PCB</h1>
<p>A continuación se presentan la visualización en Kikad de la PCB, desde diferentes perspectivas:</p>
<p><img src="https://user-images.githubusercontent.com/42346348/199138326-19277c3c-a823-431e-846e-9e0ac32631ca.PNG"></p>
<p><img src="https://user-images.githubusercontent.com/42346348/199138375-942d2c7c-02fc-4331-9676-15c9b683a56e.PNG"></p>
![Captura](https://user-images.githubusercontent.com/42346348/199138326-19277c3c-a823-431e-846e-9e0ac32631ca.PNG)
![pcb](https://user-images.githubusercontent.com/42346348/199138375-942d2c7c-02fc-4331-9676-15c9b683a56e.PNG)


<h1>Normas</h1>
<p>Teniendo en cuenta las normas internacionales IEC (Comisión electrotécnica internacional) nos tenemos que regir principalmente por las normas IEC 62061 del 2021 (Seguridad funcional de los sistemas de control relacionados con la seguridad), las cuales indican las normas de por de diseño de sistemas eléctricos y electrónicos y su fabricación para poder ser comercializados. Estas normas de dividen en dos grandes partes por una parte son las normas para el diseño en hardware y por otra partes están las normas para el diseño de los software. Debido a que nuestro producto integra un sistema en el cual se utilizan distintos sistemas de hardware, también integra un parte de software para el desarrollo de la aplicación con la que el usuario estará interactuando [5].</p>
<p>Adicionalmente el proyecto se debe diseñar bajo las normas IEC 61061 del 2017 llamadas “Requisitos de seguridad de los equipos eléctricos de medición, control y uso en laboratorio”. Aunque nuestro proyecto no es esencialmente diseñado para uso en laboratorio, es importante seguir algunos apartados de dicha norma, puesto que capítulos 3 y 4  se indican los estándares a tener en cuenta para el desarrollo de un sistema para uso con escenarios de ambientes variables y relacionados al ambiente en general.</p>

<p><img src="https://user-images.githubusercontent.com/43111878/198856784-6b445dae-4197-4bb6-9c0e-07a1f12f68ba.png"></p>

<p>Finalmente también nos regimos a la norma IEC 61508 del 2017 llamada “Seguridad funcional de los sistemas eléctricos o electrónicos programables”. La cual indica algunos parámetros de compatibilidad electromagnética y seguridad eléctrica para la producción y desarrollo de sistemas electrónicos programables como el que nosotros proponemos para el gabinete.</p>
<p>Por otro lado debemos tener en cuenta la norma IEC 60529 la cual indica las protecciones que se deben tener en cuenta para la protección del sistema ante derrame de líquidos, así como otras restricciones necesarias para la protección del sistema en general [5].</p>

<h1>Pruebas de periféricos (Individual)</h1>
En primer lugar se presenta la caja de protección con los respectivos periféricos, conectados a la placa central que gobierna todo el sistema.
<p><img src="https://drive.google.com/file/d/1q4rxWp37u4uDGUceFN91NJvwbao0Dh-w/view?usp=drivesdk"></p>
[[Cajatapaba.jpg](https://drive.google.com/file/d/1q4rxWp37u4uDGUceFN91NJvwbao0Dh-w/view?usp=drivesdk)](https://drive.google.com/file/d/1q4rxWp37u4uDGUceFN91NJvwbao0Dh-w/view?usp=drivesdk)

[[Cajadestapada.jpg](https://drive.google.com/file/d/1SSWz19cNSdj2xjTtNkidNO1kxaXuEyaT/view?usp=drivesdk)](https://drive.google.com/file/d/1SSWz19cNSdj2xjTtNkidNO1kxaXuEyaT/view?usp=drivesdk)

[[Indicacionescaja.mp4](https://drive.google.com/file/d/1D-j7vfQlzJEGoFjBjsuVVEq6LQzAr620/view?usp=drivesdk)](https://drive.google.com/file/d/1D-j7vfQlzJEGoFjBjsuVVEq6LQzAr620/view?usp=drivesdk)

## 1. Sensor de temperatura y humedad (DHT11):

[[dht11_funcional.jpg](https://drive.google.com/file/d/1-64JaKp14EEVj9fA03WH21DRTwFrvBwe/view?usp=drivesdk)](https://drive.google.com/file/d/1-64JaKp14EEVj9fA03WH21DRTwFrvBwe/view?usp=drivesdk)

**a) Observaciones:** Ninguna, todo es acorde a sus especificaciones técnicas.

**b) Video funcional:** 

[[dht11_funcional.jpg](https://drive.google.com/file/d/1-64JaKp14EEVj9fA03WH21DRTwFrvBwe/view?usp=drivesdk)](https://drive.google.com/file/d/1-64JaKp14EEVj9fA03WH21DRTwFrvBwe/view?usp=drivesdk)

## 2. Sensor de humedad del suelo (LM393):

[[lm393_funcional.jpg](https://drive.google.com/file/d/1P2nrcLgKksMCyiOvES187R3fP8P-drMN/view?usp=drivesdk)](https://drive.google.com/file/d/1P2nrcLgKksMCyiOvES187R3fP8P-drMN/view?usp=drivesdk)

**a) Observaciones:**

Una de las principales restricciones que presenta el sensor esta relacionada con la profundidad en la que se situé el sensor, es por ello que para que el sensor funcione correctamente se debe enterrar a una profundidad de más de 5 cm sobre el nivel del suelo de la matera. Adicionalmente es importante mencionar que se deben enterrar los dos resistores del sensor en la tierra.

Por otro lado no es posible usar un cable demasiado largo, ya que el sensor ya tiene un cable integrado al comparador del sensor de una distancia de poco menos de un metro, por lo tanto si para la comunicación con la placa se adiciona un cable de la misma distancia o más, entonces podrían existir problemas de comunicación.

**b) Video funcional:**

[[lm393-funcional.mp4](https://drive.google.com/file/d/1w4HcvV_jL2EYtVZPL6WXa3SaeqhN1oiQ/view?usp=drivesdk)](https://drive.google.com/file/d/1w4HcvV_jL2EYtVZPL6WXa3SaeqhN1oiQ/view?usp=drivesdk)

## 3. Sensor de nivel de agua (Ultrasonido - HC-SR04):

[[hcr04_funcional.jpg](https://drive.google.com/file/d/1dm_UEYX5cK4kj2eOKKFUKvUE-OqVYtG6/view?usp=drivesdk)](https://drive.google.com/file/d/1dm_UEYX5cK4kj2eOKKFUKvUE-OqVYtG6/view?usp=drivesdk)

**a) Observaciones:** Ninguna, todo es acorde a sus especificaciones técnicas.

**b) Video funcional:**

[[hcr04-funcional.mp4](https://drive.google.com/file/d/1zSpS6L6b_tnvbVtZnJCiDoPOOsiCNirM/view?usp=drivesdk)](https://drive.google.com/file/d/1zSpS6L6b_tnvbVtZnJCiDoPOOsiCNirM/view?usp=drivesdk)

## 4. Sensor de puerta abierta (Switch Contact): :

**Observaciones:** Este sensor no se tuvo en cuenta en la entrega final por cambios en el diseño físico del producto.

## 5. Reloj de tiempo real (RTC DS3132N):

[[foto_rtc.jpg](https://drive.google.com/file/d/13mdTZFAnXJMP11k4ztVzOetBfgwNaavj/view?usp=drivesdk)](https://drive.google.com/file/d/13mdTZFAnXJMP11k4ztVzOetBfgwNaavj/view?usp=drivesdk)

**a) Observaciones:** Ninguna, todo es acorde a sus especificaciones técnicas.

**b) Video funcional:** 

[[RTC_funcional.mp4](https://drive.google.com/file/d/1bgBmHDsXLEGIYYlAadBKLvL5IovVHphf/view?usp=drivesdk)](https://drive.google.com/file/d/1bgBmHDsXLEGIYYlAadBKLvL5IovVHphf/view?usp=drivesdk)

<h1>Pruebas del sistema embebido (Integración)</h1>
(Pendiente)
<h1>Referencias</h1>
<p>[1] ESPRESSIF, &quot;ESP32-WROOM-32&quot;. [Online] Disponible: <a href="https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf"><a href="https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf">https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf</a></a></p>
<p>[2] OSEPP Electronics, &quot;DHT11&quot;. [Online] Disponible: <a href="https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf"><a href="https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf">https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf</a></a></p>
<p>[3] ONSEMI, &quot;Low Offset Voltage Dual Comparators - LM393&quot;. [Online] Disponible:</p>
<p><a href="https://www.onsemi.com/pdf/datasheet/lm393-d.pdf"><a href="https://www.onsemi.com/pdf/datasheet/lm393-d.pdf">https://www.onsemi.com/pdf/datasheet/lm393-d.pdf</a></a></p>
<p>[4] ELECFREAKS, &quot;Ultrasonic Ranging Module HC - SR04&quot;. [Online] Disponible:</p>
<p><a href="https://www.electroschematics.com/wp-content/uploads/2013/07/HCSR04-datasheet-version-1.pdf"><a href="https://www.electroschematics.com/wp-content/uploads/2013/07/HCSR04-datasheet-version-1.pdf">https://www.electroschematics.com/wp-content/uploads/2013/07/HCSR04-datasheet-version-1.pdf</a></a></p>
<p>[5] Gt- engeneering, “IEC 62061: FUNCTIONAL SAFETY OF MACHINERY”. [Online] Disponible:</p>
<p><a href="https://www.gt-engineering.it/en/en-iec-standards/iec-62061-functional-safety-of-machineries469677178"><a href="https://www.gt-engineering.it/en/en-iec-standards/iec-62061-functional-safety-of-machineries469677178">https://www.gt-engineering.it/en/en-iec-standards/iec-62061-functional-safety-of-machineries469677178</a></a></p>
<p>[6] Calt-sensor, “What is Soil Humidity Sensor | How does it work?”. [Online] Disponible:</p>
<p><a href="https://caltsensor.com/what-is-soil-humidity-sensor-how-does-it-work/"><a href="https://caltsensor.com/what-is-soil-humidity-sensor-how-does-it-work/">https://caltsensor.com/what-is-soil-humidity-sensor-how-does-it-work/</a></a></p>
<p>[7]  DALLAS [Dallas Semiconductor], “DS3132N”. [Online] Disponible:</p>
<p><a href="https://pdf1.alldatasheet.es/datasheet-pdf/view/112132/DALLAS/DS3231.html">https://pdf1.alldatasheet.es/datasheet-pdf/view/112132/DALLAS/DS3231.html</a></p>

<!--EndFragment-->
</body>
</html>

