 #  TRL 4 – VALIDACIÓN TECNOLÓGICA EN ENTORNO DE LABORATORIO
<div align="center">

**Equipo:** Equipo 06  
**Proyecto:** CrackScan  
**Universidad:** Universidad Peruana Cayetano Heredia   

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-000000?style=for-the-badge&logo=opencv&logoColor=white)
![GIS](https://img.shields.io/badge/GIS-5C8A3C?style=for-the-badge&logo=qgis&logoColor=white)
![Hardware](https://img.shields.io/badge/Hardware-555555?style=for-the-badge&logo=arduino&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

</div>

# 1. Objetivo

Validar el funcionamiento experimental de los principales componentes de CrackScan mediante su integración y evaluación en un entorno controlado de laboratorio, con la finalidad de comprobar la operación de los módulos de adquisición de información, geolocalización, señalización visual y procesamiento digital.

La validación comprende tanto los componentes electrónicos del dispositivo portátil como la plataforma digital desarrollada para el ingreso de información, procesamiento de fotografías, visualización de resultados y almacenamiento de registros históricos.

Asimismo, se busca comprobar que las funciones principales del sistema puedan ejecutarse de manera conjunta, identificando sus limitaciones técnicas y los aspectos que requieren mejoras antes de avanzar hacia pruebas en condiciones reales de inspección.

# 2. Descripción del prototipo experimental

CrackScan es un sistema inteligente portátil orientado a apoyar la inspección preliminar de grietas en viviendas de concreto de Lima Metropolitana. Su funcionamiento contempla la adquisición de información visual y geográfica, su procesamiento y la generación de resultados que permitan apoyar la priorización de inspecciones.

Para esta etapa se dispone de componentes electrónicos y una plataforma digital que permiten comprobar experimentalmente diferentes funciones del sistema.

## 2.1. Componentes del prototipo

El prototipo experimental de CrackScan considera los siguientes componentes electrónicos y elementos de interacción:

| Componente | Especificaciones | Función dentro del sistema |
|---|---|---|
| XIAO ESP32-S3 Sense | Microcontrolador con conectividad Wi-Fi y Bluetooth, cámara y micrófono digital. | Unidad de control y adquisición de imágenes del dispositivo. |
| Pantalla OLED | 2.4 pulgadas, resolución 128 × 64, color blanco, interfaz I2C, controlador SSD1309 y alimentación de 3.3 V. | Visualización de información del dispositivo. |
| Módulo MT3608 | Convertidor elevador de tensión DC-DC (Boost). | Adecuación de tensión para la alimentación de los componentes. |
| Portapilas para batería 18650 | Compatible con batería de litio de 3.7 V. | Soporte para la alimentación energética del dispositivo. |
| Switch de encendido | Interruptor de 2 pines. | Control de encendido y apagado del dispositivo. |
| Botón pulsador | Redondo, con cuerpo roscado y tuerca de ajuste. | Permite la interacción física con el dispositivo. |
| Anillo de LED RGB | Tipo 5050 WS2812, de 16 LED. | Señalización visual de los estados de funcionamiento. |
| Extensión USB tipo C | Conector macho a hembra. | Facilita la conexión USB del dispositivo. |

Los conectores para PCB y los tornillos M3 de diferentes longitudes corresponden a elementos auxiliares de conexión y fijación mecánica. Por ello, no se consideran módulos funcionales independientes en esta descripción.

## 2.2. Arquitectura funcional del prototipo

El funcionamiento general de CrackScan considera las siguientes etapas:

1. **Adquisición de información:** se obtiene la fotografía de la superficie de concreto y la información complementaria de la inspección.
2. **Geolocalización:** se obtienen las coordenadas geográficas mediante el módulo GPS, cuando se encuentra disponible la señal de posicionamiento.
3. **Ingreso de información:** se introducen los datos requeridos y se adjunta la fotografía correspondiente en la plataforma digital.
4. **Procesamiento:** la plataforma ejecuta el procedimiento de análisis implementado y genera un resultado.
5. **Visualización:** se presenta el resultado del análisis para su consulta.
6. **Almacenamiento:** se conserva el registro de la evaluación para permitir su consulta posterior mediante el historial.

La información visual y geográfica permite complementar el registro de cada inspección. La contextualización geográfica mediante información territorial de SIGRID/CENEPRED constituye un componente de análisis que debe diferenciarse de la detección visual de grietas.

El resultado generado por CrackScan tiene carácter preliminar y está destinado a apoyar la inspección y priorización de evaluaciones técnicas. No constituye un diagnóstico definitivo de la integridad estructural de una vivienda ni predice su colapso.

# 3. Metodología de validación experimental

## 3.1. Entorno de pruebas

Las pruebas se desarrollaron en un entorno de laboratorio, utilizando los componentes electrónicos disponibles y la plataforma digital del proyecto.

La validación se organizó mediante ensayos funcionales independientes y pruebas de operación de la plataforma, con el propósito de identificar el comportamiento de cada módulo y comprobar las funciones implementadas.

Se consideraron los siguientes aspectos:
- Funcionamiento de los componentes electrónicos.
- Adquisición de información mediante el módulo GPS.
- Respuesta del anillo LED.
- Adquisición de imágenes mediante la cámara del XIAO ESP32-S3 Sense.
- Funcionamiento de la pantalla OLED.
- Ingreso de datos y fotografías en la plataforma digital.
- Generación y visualización de resultados.
- Almacenamiento y recuperación de registros históricos.

## 3.2. Materiales y equipos

Para realizar las pruebas se consideraron los siguientes materiales y recursos:

- Placa de desarrollo XIAO ESP32-S3 Sense.
- Módulo GPS.
- Anillo LED RGB WS2812.
- Cámara del sistema.
- Fuente de alimentación o batería del prototipo.
- Computadora para acceder a la plataforma digital.
- Plataforma web de CrackScan.
- Fotografías de superficies de concreto con grietas.
- Conexiones y accesorios electrónicos necesarios para los ensayos.

# 4. Ensayos experimentales

## 4.1. Ensayo 1: Verificación del funcionamiento del módulo GPS

### Objetivo

Comprobar el funcionamiento del módulo GPS como componente encargado de obtener información de posicionamiento geográfico para su utilización en los registros de inspección de CrackScan.

### Procedimiento

1. Conectar el módulo GPS a la configuración electrónica del prototipo.
2. Encender el sistema y verificar la alimentación del módulo.
3. Esperar la adquisición de señal de los satélites.
4. Comprobar si el módulo obtiene información de posicionamiento.
5. Registrar las coordenadas geográficas obtenidas, cuando exista fijación de posición.
6. Documentar el funcionamiento mediante fotografías y registros.

### Resultados

Durante el ensayo se verificó el funcionamiento del módulo GPS y su capacidad de obtener información de posicionamiento, de acuerdo con las condiciones de recepción de señal disponibles.

Los resultados específicos de la prueba se registrarán en la siguiente tabla:

| Parámetro | Resultado |
|---|---|
| Módulo evaluado | GPS |
| Obtención de coordenadas | Sí|
| Latitud obtenida | -12,02|
| Longitud obtenida |-77,05|
| Número de pruebas realizadas | 3 |
| Observaciones | ninguna |
 
<img width="357" height="362" alt="image" src="https://github.com/user-attachments/assets/500234d2-ca46-4ac0-a64d-4114fe802a06" />

**Figura 1.** Funcionamiento experimental del módulo GPS empleado para la adquisición de coordenadas geográficas en CrackScan.

### Análisis

El ensayo permite verificar la disponibilidad de información de posicionamiento como entrada complementaria del sistema. La obtención de coordenadas constituye un requisito para asociar espacialmente los registros de inspección.

La precisión de posicionamiento deberá evaluarse mediante la comparación de las coordenadas obtenidas con una ubicación de referencia, considerando las condiciones de recepción de señal.

## 4.2. Ensayo 2: Verificación del funcionamiento del anillo LED RGB

### Objetivo

Comprobar el funcionamiento del anillo LED RGB WS2812 como elemento de señalización visual del dispositivo CrackScan.

### Procedimiento

1. Conectar el anillo LED al circuito de control correspondiente.
2. Verificar la alimentación eléctrica y las conexiones.
3. Ejecutar el programa de control del anillo LED.
4. Activar los estados luminosos configurados en el sistema.
5. Observar la respuesta de los LED ante las instrucciones enviadas.
6. Registrar los estados de funcionamiento mediante fotografías.

<img width="352" height="322" alt="image" src="https://github.com/user-attachments/assets/30d0a85a-350e-4a41-82c4-46327894b179" />


**Figura 2.** Funcionamiento del anillo LED RGB WS2812 integrado al sistema CrackScan durante las pruebas de laboratorio.

### Análisis

El funcionamiento del anillo LED permite disponer de un mecanismo de señalización visual en el dispositivo. Su respuesta ante las instrucciones programadas demuestra el funcionamiento del componente de salida correspondiente.


## 4.3. Ensayo 3: Verificación del funcionamiento de la cámara del XIAO ESP32-S3 Sense

### Objetivo

Comprobar el funcionamiento de la cámara integrada en la placa XIAO ESP32-S3 Sense mediante la adquisición de imágenes y su visualización en una computadora portátil.

### Procedimiento

1. Conectar la placa XIAO ESP32-S3 Sense a la computadora portátil.
2. Ejecutar el programa configurado para activar la cámara.
3. Orientar la cámara hacia el objeto o superficie que se desea visualizar.
4. Comprobar que la imagen obtenida por la cámara se visualice correctamente en la computadora.
5. Registrar el funcionamiento mediante evidencia fotográfica.

### Resultados

Durante el ensayo se comprobó el funcionamiento de la cámara integrada en la placa XIAO ESP32-S3 Sense. Al conectar la placa a la computadora portátil y orientar la cámara hacia una superficie, fue posible visualizar la imagen obtenida en la pantalla de la computadora.

<img width="380" height="396" alt="image" src="https://github.com/user-attachments/assets/48f77e7e-5757-491c-aed4-f7972b026f67" />

**Figura 3.** Verificación del funcionamiento de la cámara integrada en la placa XIAO ESP32-S3 Sense mediante su visualización en una computadora portátil.

### Análisis

La prueba permitió comprobar que el módulo de cámara del XIAO ESP32-S3 Sense puede adquirir información visual y transmitirla para su visualización en una computadora. Esta función constituye una etapa fundamental para CrackScan, debido a que las imágenes de las superficies de concreto representan la información de entrada para el posterior análisis de grietas.

## 4.4. Ensayo 4: Verificación del funcionamiento de la pantalla OLED

### Objetivo

Comprobar el funcionamiento de la pantalla OLED del prototipo, verificando que pueda encenderse y mostrar información mediante la configuración implementada.

### Procedimiento

1. Conectar la pantalla OLED al circuito del prototipo.
2. Verificar las conexiones de alimentación y comunicación.
3. Ejecutar el programa configurado para controlar la pantalla.
4. Comprobar que la pantalla encienda y muestre la información programada.
5. Registrar el funcionamiento mediante evidencia fotográfica.

### Resultados

Durante el ensayo se verificó el funcionamiento de la pantalla OLED, comprobándose que enciende y permite visualizar la información programada.

<img width="370" height="327" alt="image" src="https://github.com/user-attachments/assets/8f8cd0a9-da30-40ea-b422-ce7fa183956c" />


**Figura 4.** Verificación experimental del funcionamiento de la pantalla OLED del prototipo CrackScan.

### Análisis

El funcionamiento de la pantalla OLED permite comprobar la disponibilidad de un medio de visualización integrado en el dispositivo. Este componente puede facilitar la presentación de información relacionada con el estado de funcionamiento del prototipo y los datos obtenidos durante su operación.

## 4.5. Ensayo 5: Verificación del ingreso de información en la plataforma digital

### Objetivo

Comprobar que la plataforma digital de CrackScan permite ingresar la información requerida para realizar una evaluación preliminar, incluyendo los datos de inspección y la fotografía de una superficie de concreto.

### Procedimiento

1. Acceder a la plataforma digital de CrackScan.
2. Ingresar al módulo destinado al registro de una nueva evaluación.
3. Completar los campos de información solicitados por la plataforma.
4. Seleccionar y adjuntar una fotografía de una superficie de concreto.
5. Verificar que la información ingresada y la imagen sean reconocidas por la interfaz.
6. Ejecutar la acción correspondiente para iniciar el procesamiento.

### Resultados

Se verificó la disponibilidad de una interfaz digital que permite introducir la información requerida y adjuntar fotografías para iniciar el procedimiento de evaluación.

<img width="682" height="501" alt="image" src="https://github.com/user-attachments/assets/91159031-93c3-41c8-98cc-d6a97a9dc382" />
 
**Figura 5.** Interfaz de ingreso de información de la plataforma digital de CrackScan.

<img width="1052" height="618" alt="image" src="https://github.com/user-attachments/assets/2e1bd1fc-7849-4363-9fbc-3a7b0a966e1d" />

**Figura 6.** Selección y carga de una fotografía como entrada para el análisis.

### Análisis

La interfaz de ingreso permite organizar la información necesaria para cada evaluación y facilita la incorporación de evidencia fotográfica al proceso de análisis.

Esta función constituye la etapa inicial del flujo digital de CrackScan, debido a que permite proporcionar los datos de entrada que serán utilizados por los módulos de procesamiento.

## 4.6. Ensayo 6: Verificación del procesamiento y generación de resultados

### Objetivo

Comprobar que la plataforma digital puede procesar la información ingresada y presentar un resultado correspondiente a la evaluación realizada.

### Procedimiento

1. Ingresar a la plataforma digital.
2. Completar los campos de información requeridos.
3. Adjuntar la fotografía de la superficie de concreto.
4. Ejecutar el procedimiento de análisis.
5. Esperar la respuesta de la plataforma.
6. Verificar que se genere y visualice un resultado.
7. Registrar la información presentada por el sistema.

### Resultados

Durante la prueba se verificó que, después del ingreso de los datos y de la fotografía, la plataforma ejecuta el procedimiento de análisis implementado y presenta un resultado en pantalla.

El resultado mostrado corresponde a la valoración preliminar generada por la versión experimental de CrackScan.
<img width="575" height="497" alt="image" src="https://github.com/user-attachments/assets/92aed937-63df-4441-99bc-8bf7cd0c13c4" />

**Figura 7.** Visualización del resultado generado por la plataforma digital de CrackScan después del ingreso y procesamiento de la información.

### Análisis

La prueba permite comprobar el funcionamiento del flujo de procesamiento digital desde el ingreso de información hasta la presentación del resultado.

La interpretación del resultado debe realizarse considerando el procedimiento efectivamente implementado en la plataforma. La visualización de una respuesta no demuestra por sí sola la precisión del modelo de inteligencia artificial; para ello se requieren pruebas con una grieta real  .

## 4.7. Ensayo 7: Verificación del almacenamiento y consulta del historial

### Objetivo

Comprobar que la plataforma digital permite almacenar los resultados de las evaluaciones realizadas y recuperar posteriormente los registros mediante un módulo de historial.

### Procedimiento

1. Ingresar a la plataforma digital.
2. Realizar una evaluación mediante el ingreso de información y una fotografía.
3. Ejecutar el procesamiento correspondiente.
4. Verificar que el resultado se registre en el sistema.
5. Acceder al módulo de historial.
6. Identificar el registro generado.
7. Seleccionar el registro y comprobar la disponibilidad de la información almacenada.

### Resultados

Se verificó el funcionamiento del módulo de historial de la plataforma, mediante el cual se pueden consultar los registros de evaluaciones anteriores.

Esta funcionalidad permite conservar información de las inspecciones realizadas y facilita la revisión posterior de los resultados generados por el sistema.

<img width="812" height="616" alt="image" src="https://github.com/user-attachments/assets/c257c96f-1485-4b67-8544-493e1856be00" />

**Figura 8.** Consulta de un registro de evaluación almacenado previamente en la plataforma digital.

### Análisis

El almacenamiento de los registros permite mantener la trazabilidad de las evaluaciones efectuadas y facilita la consulta de información previamente procesada.

La verificación de esta función contribuye a comprobar que la plataforma no se limita a generar resultados individuales, sino que también dispone de una función de registro y recuperación de información.


## 4.8. Evidencia de integración física del prototipo

Se registró la configuración física del prototipo CrackScan ensamblado, en el que se integran los componentes electrónicos y elementos de interacción considerados para su funcionamiento experimental.

<img width="366" height="373" alt="image" src="https://github.com/user-attachments/assets/cf821197-cc05-4630-9744-9ec889cadd1d" />
<img width="377" height="418" alt="image" src="https://github.com/user-attachments/assets/1aad1b94-6516-4cf6-be8f-f39234aa9370" />

**Figura 9.** Vista general del prototipo físico CrackScan ensamblado para las pruebas experimentales.

# 5. Evaluación de la integración funcional

Los ensayos anteriores permiten analizar el funcionamiento de los módulos electrónicos y digitales de CrackScan.

La evaluación de integración considera la disponibilidad de las funciones principales y la relación entre las etapas del flujo de trabajo.

| Módulo | Función evaluada | Evidencia | Estado |
|---|---|---|---|
| GPS | Adquisición de coordenadas | Figura 1 | Verificado|
| Anillo LED | Señalización visual | Figura 2 | Verificado |
| Cámara del XIAO ESP32-S3 Sense | Adquisición y visualización de imágenes en laptop | Figura 3 | Verificado |
| Pantalla OLED | Encendido y visualización de información programada | Figura 4 | Verificado |
| Ingreso de información | Registro de datos y fotografías | Figuras 5 y 6 | Verificado |
| Procesamiento | Generación de resultados | Figura 7 | Verificado |
| Historial | Almacenamiento y consulta de registros | Figura 8 | Verificado |
| Integración física | Ensamblaje de los componentes del prototipo | Figura 9 | Verificado |


# 6. Registro y trazabilidad de las pruebas

Para garantizar la trazabilidad de los resultados, se propone mantener un registro de cada ensayo realizado.

| Código de ensayo | Módulo | Fecha | Número de repeticiones | Resultado | Evidencia |
|---|---|---|---|---|---|
| E-01 | GPS | 24/11/26 | 2 | funciona | Figura 1 |
| E-02 | Anillo LED | 24/11/26| 1| funciona| Figura 2 |
| E-03 | Cámara del XIAO ESP32-S3 Sense |24/11/26 | 2 | funciona | Figura 3 |
| E-04 | Pantalla OLED | 24/11/26 |1 | funciona | Figura 4 |
| E-05 | Ingreso de información | 24/11/26 | 1 | funciona | Figuras 5 y 6 |
| E-06 | Procesamiento | 26/11/26 | 1| funciona | Figura 7 |
| E-07 | Historial | 26/11/26 | 1| funciona | Figura 8 |
| — | Integración física del prototipo | 30/11/26 | No aplica | Ensamblaje documentado | Figura 9 |

# 7. Limitaciones identificadas y aspectos por mejorar

Durante esta etapa experimental se consideran los siguientes aspectos como puntos de evaluación y mejora:

- **Geolocalización:** evaluar la estabilidad de la adquisición de coordenadas y su precisión respecto de una ubicación de referencia.
- **Señalización visual:** comprobar la respuesta del anillo LED ante todos los estados de funcionamiento definidos.
- **Análisis de imágenes:** evaluar el desempeño del procedimiento de detección y caracterización de grietas mediante imágenes con información de referencia.
- **Mediciones geométricas:** establecer un procedimiento de calibración para convertir las dimensiones expresadas en píxeles a unidades físicas.
- **Integración de módulos:** comprobar la transferencia de información entre los componentes electrónicos y la plataforma digital.
- **Almacenamiento:** verificar que los registros conserven correctamente la información necesaria para su consulta posterior.
- **Contextualización geográfica:** comprobar la asociación entre las coordenadas de inspección y la información territorial seleccionada de SIGRID/CENEPRED.

Estas limitaciones permiten establecer los aspectos que deberán fortalecerse antes de realizar pruebas en entornos de mayor complejidad.

# 8. Resultados generales del TRL 4

A partir de las pruebas funcionales realizadas, se busca demostrar el funcionamiento de los principales componentes del prototipo experimental CrackScan.

Los ensayos permiten documentar las siguientes capacidades:

1. Adquisición de información de posicionamiento mediante el módulo GPS.
2. Respuesta del anillo LED RGB como elemento de señalización visual.
3. Adquisición de imágenes mediante la cámara del XIAO ESP32-S3 Sense.
4. Visualización de información mediante la pantalla OLED.
5. Ingreso de datos y fotografías mediante la plataforma digital.
6. Ejecución del procedimiento de procesamiento y visualización de resultados.
7. Almacenamiento y consulta de evaluaciones anteriores mediante el historial.
8. Integración física de los componentes electrónicos del prototipo.

# 9. Conclusiones

El desarrollo de las pruebas experimentales del TRL 4 permitió evaluar diferentes componentes de CrackScan en un entorno de laboratorio, considerando tanto el hardware como las funciones de la plataforma digital.

La verificación del módulo GPS y del anillo LED permitió examinar el funcionamiento de elementos electrónicos asociados a la adquisición de información geográfica y a la señalización visual del dispositivo.

Por otro lado, las pruebas realizadas en la plataforma digital permitieron evaluar el ingreso de datos y fotografías, la generación de resultados y la consulta de registros históricos.

En conjunto, estas actividades proporcionan evidencia experimental sobre el funcionamiento de las funciones implementadas y permiten identificar los aspectos que requieren una validación más profunda, especialmente en lo relacionado con la precisión del análisis visual, la calibración de mediciones y la integración entre los módulos electrónicos y digitales.

De esta manera, el TRL 4 constituye una etapa de validación tecnológica en laboratorio que permite establecer las capacidades alcanzadas por el prototipo experimental y orientar las siguientes actividades de desarrollo de CrackScan.

---

# 10. Referencias bibliográficas

[1] NASA Earth Science and Technology Office, "Technology Readiness Levels (TRLs)," NASA. Disponible en: https://esto.nasa.gov/trl/

[2] M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *arXiv preprint arXiv:2304.07193*, 2023. Disponible en: https://arxiv.org/abs/2304.07193

[3] Y. Vashpanov, J.-Y. Son, G. Heo, T. Podousova y Y. S. Kim, "Determination of Geometric Parameters of Cracks in Concrete by Image Processing," *Advances in Civil Engineering*, vol. 2019, art. 2398124, 2019. https://doi.org/10.1155/2019/2398124

[4] S. Sreedhara, T. J. Sorensen, A. Poursaee y B. E. Ross, "Practical Application of Digital Image Processing in Measuring Concrete Crack Widths in Field Studies," *Practice Periodical on Structural Design and Construction*, vol. 28, no. 1, 2023. https://doi.org/10.1061/(ASCE)SC.1943-5576.0000735

[5] OpenCV, "Camera Calibration," *OpenCV Documentation*. Disponible en: https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html

[6] Centro Nacional de Estimación, Prevención y Reducción del Riesgo de Desastres (CENEPRED), "Sistema de Información para la Gestión del Riesgo de Desastres (SIGRID)." Disponible en: https://sigrid.cenepred.gob.pe/sigridv3/

---

**Nota metodológica:** La formulación de los procedimientos y la descripción de las funciones no sustituyen los resultados experimentales. Las afirmaciones sobre funcionamiento, integración, precisión y desempeño deberán sustentarse con las pruebas y evidencias efectivamente obtenidas.
