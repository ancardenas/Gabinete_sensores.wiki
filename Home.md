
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

![proto.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9e41d73e-258c-4f46-a80f-d23067fb9c93/proto.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a45abfbe-433f-4f72-84d6-aaedef0b625f/Untitled.png)

A continuación se presenta un diagrama detallado de las partes que componen el gabinete.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ab795654-8955-46aa-9412-503fc6c7ddd8/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8230dcec-63e1-4d53-927b-1578552b61d9/Untitled.png)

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

![div.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8092a4ad-bd63-435d-8c82-63e4369bff48/div.png)

[https://app.diagrams.net/#G1b3OF5PxyppTek-gCP5kSNSraNXScLcmR](https://app.diagrams.net/#G1b3OF5PxyppTek-gCP5kSNSraNXScLcmR)

Posteriormente, luego de varias modificaciones se decidió dividir el hardware y las funcionalidades del dispositivo en 5 PCB’s, asignadas cada un grupo. La placa #1 es la placa principal  , esta asignada al grupo de sensores ambientales y tiene por función coordinar el resto de placas, haciendo el sensado de distintas variables y enviando señales de control hacia los sistemas de actuadores. ****

La placa #2 o placa secundaria, corresponde a la encargada del proceso de reconocimiento visual y su función es detectar la deficiencia de alguno de los nutrientes principales (nitrógeno, fósforo y potasio) por medio del análisis de la sintomatología de la planta. Esta placa recibe el comando de activación y envía el estado de la planta por medio de bluetooth a la placa principal. 

La placa número 3, se encarga de la transmisión de las señales de control que permiten la activación y correcto funcionamiento del los sistemas de iluminación, temperatura y control de humedad al interior de gabinete de cultivo; se presenta el esquema de conexión de la iluminación que favorece el crecimiento de la plantas y la iluminación requerida para la captura de imágenes, así como como la activación tanto del humidificador (requerido para el control de humedad) como de los ventiladores de control de temperatura.       

La placa 4, encargada de activar y controlar el sistema de riego y fertilizantes,  recibe 5 señales de control dadas por la ESP32  de la placa 1 por medio de un conector RJ45. Estas señales de control activan las 3 bombas peristálticas que dosifican el fertilizante al tanque general.  Las 2 señales restantes activan y desactivan las electroválvulas de llenado y descarga de tanque general. Por lo tanto, la PCB posee 5 relés que se activan por medio de 5 transistores BT2222. 

![placas.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2745ec5b-cce2-4263-96b7-332d44de5577/placas.png)

[https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1](https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1)

**Diagrama de flujo**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dd42f9c5-99b1-4e9d-a9b9-c484739213ff/Untitled.png)

[https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1](https://app.diagrams.net/#G1zDub-rjTPOlv3me5BuEUyfGaEcH6v8I1)

En la siguiente sección se presenta información del trabajo desarrollado por cada subgrupo y su aporte al producto final.

Presentación de prezi:

[https://prezi.com/view/4d9pep3KKW4OjUml6vt5/](https://prezi.com/view/4d9pep3KKW4OjUml6vt5/)

[[Teams](https://www.notion.so/2ee2490e79494423be8359d6bdf6a2ad)](https://www.notion.so/2ee2490e79494423be8359d6bdf6a2ad)

---

[[Manual de usuario](https://www.notion.so/Manual-de-usuario-3a8f7d40c86f41afb9b18857a9a5306c)](https://www.notion.so/Manual-de-usuario-3a8f7d40c86f41afb9b18857a9a5306c)