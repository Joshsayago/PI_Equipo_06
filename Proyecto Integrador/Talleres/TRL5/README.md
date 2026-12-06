## 1. Estado de desarrollo del prototipo

CrackScan cuenta con un prototipo físico integrado y una plataforma de software funcional para realizar la captura, el procesamiento y la caracterización preliminar de grietas en superficies de concreto.

El dispositivo incorpora una cámara para adquirir imágenes, una pantalla OLED para mostrar información y un botón de control. El sistema se complementa con una plataforma que permite revisar imágenes, configurar la distancia de captura, registrar la ubicación geográfica y consultar los resultados del análisis.

Actualmente, se han realizado pruebas iniciales en laboratorio para comprobar el funcionamiento conjunto del prototipo y la plataforma.

**Figura 1. Uso del prototipo físico CrackScan durante una prueba en laboratorio.**

<img width="560" src="https://github.com/user-attachments/assets/003e47f4-2916-4570-bef4-5d09d405e99b" />

**Figura 2. Integración del hardware y software de CrackScan.**

<img width="547" src="https://github.com/user-attachments/assets/e05319f3-1200-479e-9e42-425c3c1b20ac" />

## 2. Objetivo de la validación

Evaluar el funcionamiento del prototipo integrado CrackScan mediante pruebas experimentales en un entorno de laboratorio cercano a condiciones de uso, verificando la captura de imágenes, el procesamiento para detectar grietas, la estimación de sus dimensiones, el registro de ubicación y la presentación de resultados.

## 3. Entorno y procedimiento de pruebas

Las pruebas se realizaron en un entorno de laboratorio utilizando imágenes de superficies con grietas visibles.

El procedimiento de funcionamiento comprende las siguientes etapas:

1. Captura o carga de una fotografía de la superficie con la grieta.
2. Configuración de la distancia entre la cámara y la superficie.
3. Selección o lectura del método de ubicación geográfica.
4. Ejecución del análisis de la imagen.
5. Visualización de la detección, las medidas estimadas y la clasificación de riesgo.
6. Consulta del historial de análisis y exportación de los registros.

**Figura 3. Etapa de captura de imágenes.**

La plataforma permite subir fotografías, utilizar una cámara o conectarse con la cámara XIAO.

<img width="555" src="https://github.com/user-attachments/assets/15d9e98e-fb90-46dd-809f-9a04dde79f62" />

**Figura 4. Configuración de distancia y ubicación geográfica.**

Se muestra la opción para introducir la distancia entre la cámara y la grieta, así como seleccionar la fuente de ubicación.

<img width="555" src="https://github.com/user-attachments/assets/ca32ca46-2fad-4626-af20-2b347508dd6e" />

## 4. Resultados de validación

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

**Figura 5. Resultado del análisis de una grieta.**

Se observa la detección resaltada, la clasificación de riesgo, las dimensiones estimadas y la ubicación geográfica.

<img width="552" src="https://github.com/user-attachments/assets/c3363ca0-2329-47b1-8fa1-c43f826bee50" />

**Figura 6. Confirmación de análisis completado.**

La interfaz muestra que el procesamiento finalizó correctamente y presenta la clasificación obtenida.

<img width="100%" src="https://github.com/user-attachments/assets/5f820df6-fa80-4749-a1b6-ff8f2b75cc94" />

Los resultados corresponden a estimaciones generadas por el sistema y deben considerarse preliminares. La confianza del modelo registrada fue de 3.5 %, por lo que es necesario realizar una revisión visual y nuevas pruebas para comprobar la confiabilidad de la detección y las mediciones.

## 5. Historial y registro de resultados

La plataforma dispone de un historial que permite almacenar los análisis realizados, registrando información como:

- Fecha y hora del análisis.
- Clasificación del riesgo.
- Ancho estimado.
- Longitud estimada.
- Ubicación geográfica.

Además, incorpora una opción para descargar los registros en formato Excel, facilitando su almacenamiento y posterior análisis.

**Figura 7. Historial de análisis de CrackScan.**

<img width="100%" src="https://github.com/user-attachments/assets/90d9f297-f6f9-4a8f-8613-769abcff7052" />
