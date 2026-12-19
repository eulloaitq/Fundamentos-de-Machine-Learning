# Inspección de poros en superficies metálicas

## Información académica

- Institución: Instituto Superior Tecnológico Quito
- Carrera: Inteligencia Artificial
- Nivel: Segundo nivel
- Asignatura: Fundamentos de Machine Learning
- Docente: M.Sc. Elvis Pachacama
- Estudiante: Edgar Ulloa
- Actividad: Examen del tercer parcial
- Año: 2026

## Descripción del proyecto

Este proyecto tiene como finalidad analizar dos imágenes de superficies metálicas mediante técnicas de visión por computadora, con el propósito de identificar sus poros, estudiar sus características geométricas y determinar cuál de las dos muestras requiere una segunda inspección.

Durante el desarrollo se utilizaron diferentes técnicas de procesamiento digital de imágenes para separar los poros del fondo y eliminar elementos que pueden afectar los resultados, como el polvo, las rayaduras y las regiones que mantienen contacto con los bordes.

## Objetivos

- Identificar los poros válidos de las muestras A y B.
- Comparar los métodos de segmentación Otsu y adaptativo.
- Evaluar los resultados mediante una referencia manual.
- Analizar las características geométricas de los poros.
- Comprobar el comportamiento del método ante cambios de iluminación.
- Determinar qué muestra requiere una segunda inspección.

## Herramientas utilizadas

- Python
- JupyterLab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- PolygonSelector
- ipywidgets

## Metodología

1. Carga y visualización de las imágenes originales.
2. Análisis de los espacios de color.
3. Elaboración de histogramas y perfiles de intensidad.
4. Selección manual de 12 poros de referencia.
5. Segmentación mediante Otsu y umbral adaptativo.
6. Aplicación de operaciones de apertura y cierre.
7. Eliminación de componentes no válidos.
8. Detección y comparación de bordes mediante Canny.
9. Validación de los métodos mediante IoU.
10. Extracción de descriptores geométricos.
11. Análisis estadístico de los resultados.
12. Pruebas ante cambios de iluminación.
13. Interpretación de resultados y conclusiones.

## Resultados de la validación

| Método | IoU |
|---|---:|
| Otsu | 86,18 % |
| Adaptativo | 85,93 % |

Se seleccionó el método Otsu debido a que presentó una mayor coincidencia con la referencia elaborada manualmente.

## Resultados finales

| Indicador | Muestra A | Muestra B |
|---|---:|---:|
| Poros válidos | 48 | 48 |
| Poros alargados | 9 | 37 |
| Porcentaje de poros alargados | 18,75 % | 77,08 % |
| Cobertura | 9,3920 % | 8,8532 % |
| Mediana de circularidad | 0,8614 | 0,5897 |
| Mediana de solidez | 0,9765 | 0,9085 |
| Mediana de razón de ejes | 1,1716 | 2,1881 |
| Decisión | No revisar | Revisar |

## Pruebas de iluminación

Se realizaron seis pruebas utilizando tres factores de iluminación:

- 0,8: reducción de iluminación del 20 %.
- 1,0: iluminación original.
- 1,2: incremento de iluminación del 20 %.

En las seis pruebas se mantuvo la decisión final correspondiente a cada muestra.

## Evidencias del procesamiento

### Referencia manual

![Referencia manual](Evidencias/A_Referencia_Manual.png)

### Validación de los métodos

![Validación IoU](Evidencias/A_Validacion_IoU.png)

### Identificación de poros

![Identificación de poros](Evidencias/Identificacion_Poros.png)

### Comparación estadística

![Diagramas de caja](Evidencias/Diagramas_Caja.png)

## Estructura del proyecto

- Examen3Parcial.ipynb: notebook principal.
- A.png y B.png: imágenes originales.
- Referencias/: polígonos y máscaras de referencia manual.
- Mascaras/: máscaras generadas durante la segmentación.
- Resultados/: archivos CSV con los resultados obtenidos.
- Evidencias/: imágenes y gráficos del procesamiento.
- Documentos PDF y Word: notebook exportado e informe académico.

## Instalación de dependencias

```bash
pip install jupyterlab opencv-python numpy pandas matplotlib seaborn ipywidgets
```

## Instrucciones de ejecución

1. Descargar o clonar el repositorio.
2. Instalar las dependencias necesarias.
3. Abrir una terminal en la carpeta del proyecto.
4. Ejecutar el comando:

```bash
jupyter lab
```

5. Abrir el archivo Examen3Parcial.ipynb.
6. Seleccionar Kernel > Restart Kernel and Run All Cells.

La selección manual de los poros se encuentra almacenada en archivos JSON y PNG, por lo que no es necesario repetir este procedimiento.

## Limitaciones

La validación manual se realizó únicamente sobre una región de la muestra A. Por esta razón, los resultados de IoU no garantizan el mismo nivel de precisión para la muestra B.

También pueden existir errores relacionados con la iluminación, las rayaduras y las partículas de polvo próximas a los poros.

## Conclusiones

Mediante este proyecto se pudo comprobar que no es suficiente conocer la cantidad de poros de una superficie metálica, sino que también es necesario analizar sus formas y características geométricas.

Aunque ambas muestras presentaron 48 poros válidos, la muestra B presentó una mayor cantidad de poros alargados, superando el límite del 40 % establecido en el examen.

Por esta razón, se determinó que la muestra B requiere una segunda inspección, mientras que la muestra A no requiere revisión adicional bajo los criterios establecidos.

## Autor

Edgar Ulloa

Estudiante de Inteligencia Artificial

Instituto Superior Tecnológico Quito - 2026

Proyecto desarrollado con fines académicos.