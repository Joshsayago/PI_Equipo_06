
# TR5 – VALIDACIÓN TECNOLÓGICA EN ENTORNO DE LABORATORIO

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

---

# 1. Objetivo de la validación

Evaluar el funcionamiento del prototipo integrado CrackScan mediante pruebas experimentales en un entorno de laboratorio cercano a condiciones de uso, verificando la captura de imágenes, el procesamiento para detectar grietas, la estimación de sus dimensiones, el registro de ubicación geográfica y la presentación de resultados.

La validación comprende tanto el funcionamiento del dispositivo físico como la plataforma digital desarrollada para el ingreso de información, procesamiento de fotografías, visualización de resultados y almacenamiento de registros históricos.

Asimismo, se busca comprobar que las principales funcionalidades del sistema puedan ejecutarse de manera conjunta, identificando sus limitaciones técnicas y los aspectos que requieren mejoras antes de avanzar hacia pruebas en condiciones reales de inspección.

# 2. Descripción del prototipo integrado

CrackScan es un sistema inteligente portátil orientado a apoyar la inspección preliminar de grietas en superficies de concreto. Su funcionamiento contempla la adquisición de información visual y geográfica, el procesamiento de imágenes y la generación de resultados que permitan contribuir a la priorización de inspecciones técnicas.

En esta etapa, el proyecto cuenta con un prototipo físico integrado y una plataforma digital funcional que permite realizar el análisis preliminar de fotografías de superficies con grietas.

## 2.1. Componentes principales

El prototipo de CrackScan integra los siguientes elementos:

| Componente | Función dentro del sistema |
|---|---|
| Microcontrolador | Control y comunicación de los componentes electrónicos. |
| Cámara XIAO ESP32-S3 Sense | Captura de imágenes de superficies de concreto. |
| Pantalla OLED | Visualización de información del dispositivo. |
| Módulo GPS | Adquisición de coordenadas geográficas. |
| Anillo LED RGB | Señalización visual de los estados del dispositivo. |
| Botón de control | Permite la interacción física con el prototipo. |
| Batería | Proporciona alimentación energética al dispositivo. |
| Plataforma digital | Permite ingresar fotografías, procesarlas y consultar resultados. |

## 2.2. Arquitectura funcional

El funcionamiento general de CrackScan comprende las siguientes etapas:

1. **Captura de imágenes:** adquisición de fotografías de superficies de concreto mediante la cámara o carga de imágenes en la plataforma.
2. **Configuración de parámetros:** ingreso de la distancia entre la cámara y la superficie para realizar las estimaciones geométricas.
3. **Geolocalización:** registro de la ubicación geográfica mediante el GPS o una fuente de ubicación disponible.
4. **Procesamiento digital:** análisis de la fotografía mediante los procedimientos de visión artificial implementados.
5. **Caracterización:** estimación de dimensiones y presentación de información relacionada con la grieta.
6. **Visualización:** presentación de los resultados y su ubicación geográfica.
7. **Almacenamiento:** registro de las evaluaciones para su posterior consulta y exportación.

La información visual y geográfica permite complementar el registro de cada inspección. Sin embargo, la clasificación obtenida constituye una evaluación preliminar y no reemplaza una inspección estructural realizada por un especialista.

# 3. Metodología de validación experimental

## 3.1. Entorno de pruebas

Las pruebas se realizaron en un entorno de laboratorio utilizando el prototipo físico integrado y la plataforma digital de CrackScan.

Se emplearon fotografías de superficies con grietas visibles para comprobar el funcionamiento del procesamiento de imágenes y la generación de resultados.

La validación se organizó considerando los siguientes aspectos:

- Funcionamiento conjunto del prototipo físico y la plataforma.
- Captura y carga de fotografías.
- Configuración de la distancia de captura.
- Registro de ubicación geográfica.
- Procesamiento de imágenes.
- Detección visual de grietas.
- Estimación de dimensiones.
- Presentación de la clasificación obtenida.
- Almacenamiento y consulta de registros históricos.

## 3.2. Procedimiento de pruebas

El procedimiento general de funcionamiento comprende las siguientes etapas:

1. Encender y preparar el prototipo físico.
2. Capturar o cargar una fotografía de una superficie con una grieta.
3. Configurar la distancia entre la cámara y la superficie.
4. Seleccionar o registrar la fuente de ubicación geográfica.
5. Ejecutar el análisis de la imagen.
6. Visualizar la detección y las estimaciones generadas.
7. Consultar el historial y verificar el almacenamiento del resultado.

# 4. Ensayos y resultados experimentales

## 4.1. Ensayo 1: Verificación del funcionamiento del prototipo físico

### Objetivo

Comprobar el funcionamiento del prototipo físico CrackScan y verificar su utilización durante las pruebas de laboratorio.

### Procedimiento

1. Encender el dispositivo.
2. Verificar la disponibilidad de sus componentes electrónicos.
3. Manipular el prototipo y orientarlo hacia una superficie de concreto.
4. Comprobar su utilización durante el procedimiento de captura.
5. Registrar la evidencia fotográfica.

### Resultados

Se cuenta con un prototipo físico integrado que permite realizar pruebas de captura y funcionamiento en laboratorio. Asimismo, se verificó su utilización junto con la plataforma digital desarrollada para el análisis de grietas.

<img width="560" alt="Prototipo físico CrackScan" src="https://github.com/user-attachments/assets/003e47f4-2916-4570-bef4-5d09d405e99b" />

**Figura 1.** Uso del prototipo físico CrackScan durante una prueba en laboratorio.

<img width="547" alt="Integración del prototipo y plataforma" src="https://github.com/user-attachments/assets/e05319f3-1200-479e-9e42-425c3c1b20ac" />

**Figura 2.** Integración del hardware y software de CrackScan durante las pruebas experimentales.

### Análisis

La evidencia permite observar el prototipo físico y su utilización conjunta con la plataforma digital. Esta integración constituye una condición necesaria para evaluar el funcionamiento general del sistema y comprobar la comunicación entre sus componentes.

## 4.2. Ensayo 2: Verificación de la captura e ingreso de imágenes

### Objetivo

Comprobar que la plataforma digital permite ingresar fotografías de superficies de concreto para realizar el procedimiento de detección y caracterización de grietas.

### Procedimiento

1. Acceder a la plataforma digital CrackScan.
2. Ingresar al módulo de nuevo análisis.
3. Seleccionar la opción de carga de fotografías o captura mediante cámara.
4. Adjuntar una imagen de una superficie con una grieta.
5. Verificar que la fotografía sea reconocida por la interfaz.

### Resultados

Durante la prueba se comprobó que la plataforma permite ingresar fotografías mediante diferentes opciones de adquisición, incluyendo la carga de archivos y la utilización de una cámara.

<img width="555" alt="Interfaz de captura de imágenes" src="https://github.com/user-attachments/assets/15d9e98e-fb90-46dd-809f-9a04dde79f62" />

**Figura 3.** Interfaz de captura e ingreso de fotografías en la plataforma digital CrackScan.

### Análisis

La disponibilidad de diferentes métodos de ingreso permite incorporar información visual para realizar las evaluaciones. Esta funcionalidad representa la etapa inicial del procesamiento digital y permite utilizar fotografías obtenidas durante las inspecciones.

## 4.3. Ensayo 3: Configuración de distancia y ubicación geográfica

### Objetivo

Comprobar que la plataforma permite configurar la distancia entre la cámara y la superficie evaluada, así como seleccionar una fuente de ubicación geográfica para asociarla al análisis.

### Procedimiento

1. Ingresar al módulo de configuración de la evaluación.
2. Introducir la distancia entre la cámara y la grieta.
3. Seleccionar el método de ubicación geográfica.
4. Comprobar la visualización de las coordenadas o ubicación disponible.
5. Verificar que la información pueda utilizarse durante el análisis.

### Resultados

Se verificó que la plataforma dispone de campos para introducir la distancia de captura y seleccionar la fuente de ubicación geográfica.

<img width="555" alt="Configuración de distancia y ubicación" src="https://github.com/user-attachments/assets/ca32ca46-2fad-4626-af20-2b347508dd6e" />

**Figura 4.** Configuración de distancia entre la cámara y la superficie, y selección de la fuente de ubicación geográfica.

### Análisis

La configuración de distancia es importante para realizar estimaciones geométricas de las grietas a partir de las imágenes.

Por otro lado, la geolocalización permite asociar cada evaluación con una ubicación geográfica, facilitando la organización de los registros y su posterior contextualización territorial.

## 4.4. Ensayo 4: Verificación del procesamiento y caracterización de grietas

### Objetivo

Comprobar que la plataforma digital puede procesar fotografías de superficies con grietas, identificar visualmente las regiones correspondientes y presentar estimaciones sobre sus características.

### Procedimiento

1. Ingresar una fotografía de una superficie con una grieta.
2. Configurar la distancia de captura.
3. Registrar o seleccionar la ubicación geográfica.
4. Ejecutar el procedimiento de análisis.
5. Esperar la respuesta del sistema.
6. Revisar la detección visual y las estimaciones generadas.
7. Registrar los resultados obtenidos.

### Resultados

Durante las pruebas iniciales, la plataforma permitió procesar imágenes e identificar visualmente las zonas correspondientes a las grietas mediante un resaltado sobre la fotografía original.

En una de las ejecuciones documentadas, el sistema presentó los siguientes resultados:

| Parámetro | Resultado |
|---|---:|
| Ancho estimado | 7.1 mm |
| Longitud estimada | 216.3 mm |
| Profundidad aproximada | 26.5 mm |
| Clasificación | Riesgo muy alto |
| Confianza del modelo | 3.5 % |

Asimismo, la plataforma permitió visualizar la ubicación geográfica asociada al análisis mediante un mapa.

<img width="552" alt="Resultado del análisis de grieta" src="https://github.com/user-attachments/assets/c3363ca0-2329-47b1-8fa1-c43f826bee50" />

**Figura 5.** Resultado del análisis de una grieta, incluyendo su detección visual, dimensiones estimadas y ubicación geográfica.

### Análisis

La prueba permite comprobar que la plataforma ejecuta el procedimiento de procesamiento de imágenes y presenta información relacionada con las características de la grieta.

Sin embargo, los valores obtenidos corresponden a estimaciones preliminares. La confianza del modelo registrada fue de 3.5 %, por lo que se requiere realizar nuevas pruebas y contrastar los resultados con mediciones de referencia.

La clasificación generada tampoco debe interpretarse como un diagnóstico estructural definitivo.

## 4.5. Ensayo 5: Verificación de la finalización del análisis

### Objetivo

Comprobar que la plataforma digital puede completar el procedimiento de análisis y presentar una confirmación de procesamiento finalizado.

### Procedimiento

1. Ingresar una fotografía a la plataforma.
2. Completar la información solicitada.
3. Ejecutar el análisis de la imagen.
4. Esperar la respuesta del sistema.
5. Comprobar la aparición de la confirmación de análisis completado.

### Resultados

Se verificó que la plataforma presenta una confirmación visual cuando finaliza el procesamiento de la información ingresada.

<img width="100%" alt="Confirmación de análisis completado" src="https://github.com/user-attachments/assets/5f820df6-fa80-4749-a1b6-ff8f2b75cc94" />

**Figura 6.** Confirmación de análisis completado en la plataforma digital CrackScan.

### Análisis

La confirmación visual permite identificar que el procedimiento de análisis ha finalizado y que la plataforma ha generado una respuesta.

Esta funcionalidad facilita la interacción con el usuario y permite continuar con la consulta de los resultados obtenidos.

## 4.6. Ensayo 6: Verificación del historial y almacenamiento de resultados

### Objetivo

Comprobar que la plataforma permite almacenar los análisis realizados y consultar posteriormente la información registrada.

### Procedimiento

1. Acceder a la plataforma digital.
2. Realizar una evaluación mediante el ingreso de una fotografía.
3. Ejecutar el procesamiento correspondiente.
4. Acceder al módulo de historial.
5. Identificar los registros almacenados.
6. Comprobar la disponibilidad de la información de las evaluaciones anteriores.

### Resultados

Se verificó que la plataforma dispone de un módulo de historial en el que se almacenan los análisis realizados.

Entre los datos disponibles se encuentran:

- Fecha y hora del análisis.
- Clasificación de riesgo.
- Ancho estimado.
- Longitud estimada.
- Ubicación geográfica.

Además, se dispone de una opción para descargar los registros en formato Excel.

<img width="100%" alt="Historial de análisis CrackScan" src="https://github.com/user-attachments/assets/90d9f297-f6f9-4a8f-8613-769abcff7052" />

**Figura 7.** Historial de análisis de CrackScan, donde se muestran los registros de evaluaciones anteriores.

### Análisis

El almacenamiento de los resultados permite mantener la trazabilidad de las evaluaciones realizadas y facilita la consulta posterior de la información.

Esta funcionalidad complementa el procesamiento de imágenes, ya que permite conservar los resultados obtenidos durante las inspecciones.

# 5. Evaluación frente a los indicadores TRL 5

De acuerdo con los criterios de Technology Readiness Levels (TRL), el nivel TRL 5 corresponde a la validación de componentes o prototipos en un entorno relevante, utilizando elementos de soporte suficientemente representativos para evaluar su funcionamiento.

En el caso de CrackScan, se consideran los siguientes indicadores:

| Indicador TRL 5 | Evidencia de CrackScan | Estado |
|---|---|---|
| Prototipo con componentes integrados | Dispositivo físico integrado y conectado a la plataforma digital. | Evidenciado |
| Resultados de ensayos | Capturas de pruebas y resultados generados por la plataforma. | Evidencia inicial |
| Verificación de características esperadas | Captura, detección, estimación de dimensiones y geolocalización. | Evidenciado inicialmente |
| Entorno de pruebas representativo | Evaluaciones sobre imágenes de superficies con grietas visibles. | Evidencia inicial |
| Integración de hardware y software | Utilización conjunta del dispositivo y la plataforma. | Evidenciado |
| Paquete tecnológico | Documentación técnica, procedimientos y manuales. | Por consolidar |

La evidencia obtenida permite documentar avances importantes en la validación tecnológica de CrackScan. Sin embargo, es necesario fortalecer las pruebas de desempeño y confiabilidad para demostrar de manera más completa los criterios de validación correspondientes al nivel TRL 5.

# 6. Aspectos por mejorar y siguientes pruebas

Para fortalecer la validación tecnológica de CrackScan, se consideran los siguientes aspectos:

- **Precisión de medición:** comparar el ancho y la longitud estimados por el sistema con mediciones tomadas mediante instrumentos de referencia.
- **Repetibilidad:** analizar varias veces una misma grieta para comprobar si se obtienen resultados similares.
- **Condiciones de captura:** realizar pruebas con diferentes distancias, condiciones de iluminación y tipos de grietas.
- **Confiabilidad del modelo:** evaluar el comportamiento del sistema cuando presenta niveles bajos de confianza.
- **Geolocalización:** verificar el funcionamiento de la lectura GPS y diferenciarla de la ubicación aproximada del navegador.
- **Calibración:** establecer una relación confiable entre las dimensiones en píxeles y las dimensiones físicas de la grieta.
- **Documentación técnica:** consolidar la arquitectura del sistema, lista de componentes, procedimiento de ensamblaje, manual de usuario y mantenimiento.

También se recomienda repetir las pruebas de medición utilizando una distancia dentro del rango sugerido por la plataforma (20 a 50 cm), debido a que la prueba documentada se realizó a 10 cm.

# 7. Resultados generales de la validación

A partir de las pruebas iniciales realizadas, se identificaron las siguientes funcionalidades operativas:

1. Disponibilidad de un prototipo físico integrado.
2. Utilización conjunta del hardware y la plataforma digital.
3. Captura e ingreso de fotografías.
4. Configuración de distancia y ubicación geográfica.
5. Procesamiento de imágenes para identificar grietas.
6. Generación de estimaciones de dimensiones.
7. Presentación de una clasificación preliminar.
8. Visualización de resultados y ubicación geográfica.
9. Almacenamiento y consulta de evaluaciones anteriores.
10. Exportación de registros en formato Excel.

Estos resultados constituyen evidencia del funcionamiento inicial de las principales funcionalidades de CrackScan. No obstante, todavía se requiere realizar ensayos adicionales para comprobar la precisión y confiabilidad de las estimaciones generadas.

# 8. Conclusiones

El desarrollo de las pruebas experimentales del TR5 permitió evaluar el funcionamiento del prototipo integrado CrackScan y su plataforma digital en un entorno de laboratorio.

Las pruebas realizadas evidenciaron que el sistema permite ingresar fotografías, configurar parámetros de captura, registrar información geográfica, ejecutar el procesamiento de imágenes y presentar resultados preliminares sobre las características de las grietas.

Asimismo, se comprobó la disponibilidad de un historial que permite almacenar y consultar las evaluaciones realizadas, facilitando la trazabilidad de los registros.

Sin embargo, los resultados obtenidos todavía requieren una validación más profunda, especialmente en lo relacionado con la precisión de las mediciones, la repetibilidad de los resultados y la confiabilidad del modelo de detección.

De esta manera, CrackScan presenta avances en su proceso de validación tecnológica y continúa desarrollándose como una herramienta de evaluación preliminar que busca contribuir a la identificación de grietas y a la priorización de inspecciones técnicas en edificaciones.

---

# 9. Referencias bibliográficas

[1] NASA Earth Science and Technology Office. (2024). *Technology Readiness Levels (TRLs).*  
https://esto.nasa.gov/trl/

[2] U.S. Department of Energy. (2026). *Technology Readiness Levels (TRLs).*  
https://www.energy.gov/cmei/technology-readiness-levels-trls

[3] Sreedhara, S., Sorensen, T. J., Poursaee, A., & Ross, B. E. (2023). Practical Application of Digital Image Processing in Measuring Concrete Crack Widths in Field Studies. *Practice Periodical on Structural Design and Construction, 28*(1).  
https://doi.org/10.1061/(ASCE)SC.1943-5576.0000735

[4] Nyathi, M. A., Bai, J., & Wilson, I. D. (2023). Concrete Crack Width Measurement Using a Laser Beam and Image Processing Algorithms. *Applied Sciences, 13*(8), 4981.  
https://doi.org/10.3390/app13084981

[5] Khan, M. A. M., Kee, S.-H., Pathan, A.-S. K., & Nahid, A.-A. (2023). Image Processing Techniques for Concrete Crack Detection: A Scientometrics Literature Review. *Remote Sensing, 15*(9), 2400.  
https://doi.org/10.3390/rs15092400

[6] OpenCV. *Camera Calibration.* OpenCV Documentation.  
https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html

[7] Centro Nacional de Estimación, Prevención y Reducción del Riesgo de Desastres (CENEPRED). *Sistema de Información para la Gestión del Riesgo de Desastres (SIGRID).*  
https://sigrid.cenepred.gob.pe/sigridv3/

