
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

# 1. Estado de desarrollo del prototipo

CrackScan cuenta con un prototipo físico integrado y una plataforma de software funcional para realizar la captura, el procesamiento y la caracterización preliminar de grietas en superficies de concreto.

El dispositivo incorpora una cámara para adquirir imágenes, una pantalla OLED para mostrar información y un botón de control. El sistema se complementa con una plataforma que permite revisar imágenes, configurar la distancia de captura, registrar la ubicación geográfica y consultar los resultados del análisis.

Actualmente, se han realizado pruebas iniciales en laboratorio para comprobar el funcionamiento conjunto del prototipo y la plataforma.

<img width="560" alt="Prototipo físico CrackScan" src="https://github.com/user-attachments/assets/003e47f4-2916-4570-bef4-5d09d405e99b" />

**Figura 1.** Uso del prototipo físico CrackScan durante una prueba en laboratorio.

<img width="547" alt="Integración hardware y software" src="https://github.com/user-attachments/assets/e05319f3-1200-479e-9e42-425c3c1b20ac" />

**Figura 2.** Integración del hardware y software de CrackScan.

# 2. Objetivo de la validación

Evaluar el funcionamiento del prototipo integrado CrackScan mediante pruebas experimentales en un entorno de laboratorio cercano a condiciones de uso, verificando la captura de imágenes, el procesamiento para detectar grietas, la estimación de sus dimensiones, el registro de ubicación y la presentación de resultados.

# 3. Entorno y procedimiento de pruebas

Las pruebas se realizaron en un entorno de laboratorio utilizando imágenes de superficies con grietas visibles.

El procedimiento de funcionamiento comprende las siguientes etapas:

1. Captura o carga de una fotografía de la superficie con la grieta.
2. Configuración de la distancia entre la cámara y la superficie.
3. Selección o lectura del método de ubicación geográfica.
4. Ejecución del análisis de la imagen.
5. Visualización de la detección, las medidas estimadas y la clasificación de riesgo.
6. Consulta del historial de análisis y exportación de los registros.

## 3.1. Captura de imágenes

La plataforma permite subir fotografías, utilizar una cámara o conectarse con la cámara XIAO.

<img width="555" alt="Captura de imágenes" src="https://github.com/user-attachments/assets/15d9e98e-fb90-46dd-809f-9a04dde79f62" />

**Figura 3.** Etapa de captura de imágenes.

## 3.2. Configuración de distancia y ubicación geográfica

Se muestra la opción para introducir la distancia entre la cámara y la grieta, así como seleccionar la fuente de ubicación.

<img width="555" alt="Configuración de distancia y ubicación" src="https://github.com/user-attachments/assets/ca32ca46-2fad-4626-af20-2b347508dd6e" />

**Figura 4.** Configuración de distancia y ubicación geográfica.

# 4. Resultados de validación

Durante las pruebas iniciales, la plataforma permitió procesar imágenes e identificar visualmente las zonas correspondientes a las grietas mediante un resaltado sobre la fotografía original.

En una de las ejecuciones documentadas, el sistema presentó una clasificación de riesgo muy alto, junto con las siguientes estimaciones:

| Parámetro | Resultado |
|---|---:|
| Ancho estimado | 7.1 mm |
| Longitud estimada | 216.3 mm |
| Profundidad aproximada | 26.5 mm |
| Clasificación | Riesgo muy alto |
| Confianza del modelo | 3.5 % |

Asimismo, la plataforma permitió visualizar la ubicación geográfica asociada al análisis mediante un mapa.

<img width="552" alt="Resultado del análisis de grieta" src="https://github.com/user-attachments/assets/c3363ca0-2329-47b1-8fa1-c43f826bee50" />

**Figura 5.** Resultado del análisis de una grieta.

Se observa la detección resaltada, la clasificación de riesgo, las dimensiones estimadas y la ubicación geográfica.

<img width="100%" alt="Confirmación de análisis completado" src="https://github.com/user-attachments/assets/5f820df6-fa80-4749-a1b6-ff8f2b75cc94" />

**Figura 6.** Confirmación de análisis completado.

La interfaz muestra que el procesamiento finalizó correctamente y presenta la clasificación obtenida.

Los resultados corresponden a estimaciones generadas por el sistema y deben considerarse preliminares. La confianza del modelo registrada fue de 3.5 %, por lo que es necesario realizar una revisión visual y nuevas pruebas para comprobar la confiabilidad de la detección y las mediciones.

# 5. Historial y registro de resultados

La plataforma dispone de un historial que permite almacenar los análisis realizados, registrando información como:

- Fecha y hora del análisis.
- Clasificación del riesgo.
- Ancho estimado.
- Longitud estimada.
- Ubicación geográfica.

Además, incorpora una opción para descargar los registros en formato Excel, facilitando su almacenamiento y posterior análisis.

<img width="100%" alt="Historial de análisis CrackScan" src="https://github.com/user-attachments/assets/90d9f297-f6f9-4a8f-8613-769abcff7052" />

**Figura 7.** Historial de análisis de CrackScan.

# 6. Evaluación frente a los indicadores TRL 5

De acuerdo con la presentación de clase *TRL 5, 6 y 7: Desarrollo tecnológico*, el nivel TRL 5 corresponde a la validación tecnológica en un entorno de laboratorio mediante pruebas de alta fidelidad.

Los principales indicadores y su relación con CrackScan son:

| Indicador TRL 5 | Evidencia de CrackScan | Estado |
|---|---|---|
| Prototipo estandarizado con componentes integrados | Dispositivo físico integrado y conectado al software. | Evidenciado |
| Resultados de ensayos de laboratorio | Capturas de pruebas y resultados generados. | Evidencia inicial |
| Pruebas de características esperadas | Captura, detección, medición y geolocalización. | Evidenciado inicialmente |
| Entorno simulado cercano al real | Pruebas sobre superficies con grietas visibles. | Evidencia inicial |
| Paquete tecnológico | Documentación técnica y manuales. | Por consolidar |

# 7. Aspectos por mejorar y siguientes pruebas

Para fortalecer la validación tecnológica de CrackScan, se recomienda completar los siguientes ensayos:

- **Precisión de medición:** comparar el ancho y la longitud estimados por el sistema con mediciones tomadas mediante instrumentos de referencia.
- **Repetibilidad:** analizar varias veces una misma grieta para comprobar si se obtienen resultados similares.
- **Condiciones de captura:** realizar pruebas con diferentes distancias, iluminación y tipos de grietas.
- **Confiabilidad del modelo:** revisar el comportamiento del sistema cuando presenta niveles bajos de confianza.
- **Geolocalización:** verificar el funcionamiento de la lectura GPS y diferenciarla de la ubicación aproximada del navegador.
- **Documentación técnica:** consolidar la arquitectura del sistema, lista de componentes, procedimiento de ensamblaje, manual de usuario y mantenimiento.

También se recomienda repetir la prueba de medición utilizando una distancia dentro del rango sugerido por la propia plataforma (20 a 50 cm), debido a que la prueba documentada se realizó a 10 cm.

# 8. Conclusiones

CrackScan presenta avances correspondientes a la etapa de validación tecnológica en entorno de laboratorio, al contar con un prototipo físico integrado y una plataforma de software funcional que permite capturar imágenes, procesarlas, identificar grietas y presentar información preliminar sobre sus características.

Las pruebas iniciales evidencian el funcionamiento de las principales funcionalidades del sistema, incluyendo la estimación de dimensiones, clasificación de riesgo, geolocalización y almacenamiento de resultados en un historial.

Sin embargo, es necesario continuar con los ensayos experimentales para comprobar la precisión y repetibilidad de las mediciones, así como consolidar la documentación del paquete tecnológico.

De esta manera, CrackScan continúa avanzando en su proceso de validación tecnológica, buscando convertirse en una herramienta de evaluación preliminar que permita identificar grietas y contribuir a priorizar inspecciones técnicas en edificaciones.

---

# 9. Referencias bibliográficas

[1] NASA Earth Science and Technology Office. *Technology Readiness Levels (TRLs).*  
https://esto.nasa.gov/trl/

[2] Vashpanov, Y., Son, J.-Y., Heo, G., Podousova, T., & Kim, Y. S. (2019). Determination of Geometric Parameters of Cracks in Concrete by Image Processing. *Advances in Civil Engineering*, 2019, 2398124.  
https://doi.org/10.1155/2019/2398124

[3] Sreedhara, S., Sorensen, T. J., Poursaee, A., & Ross, B. E. (2023). Practical Application of Digital Image Processing in Measuring Concrete Crack Widths in Field Studies. *Practice Periodical on Structural Design and Construction*, 28(1).  
https://doi.org/10.1061/(ASCE)SC.1943-5576.0000735

[4] OpenCV. *Camera Calibration.* OpenCV Documentation.  
https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html

[5] Centro Nacional de Estimación, Prevención y Reducción del Riesgo de Desastres (CENEPRED). *Sistema de Información para la Gestión del Riesgo de Desastres (SIGRID).*  
https://sigrid.cenepred.gob.pe/sigridv3/

