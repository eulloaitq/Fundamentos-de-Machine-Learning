

\# Trabajo Final – Fundamentos de Machine Learning



\## Preparación de datos para la segmentación de clientes mediante la metodología CRISP-DM



\*\*Instituto Superior Tecnológico Quito (ITQ)\*\*



\*\*Asignatura:\*\* Fundamentos de Machine Learning  

\*\*Proyecto:\*\* Online Retail  

\*\*Metodología:\*\* CRISP-DM  

\*\*Lenguaje de programación:\*\* Python  



\---



\## 1. Descripción del proyecto



El presente proyecto tiene como finalidad aplicar la metodología CRISP-DM para realizar un proceso de comprensión, limpieza, transformación y preparación de datos comerciales, utilizando el conjunto de datos Online Retail.



El trabajo se enfoca en mejorar la calidad de los datos y generar una base de información adecuada para una futura segmentación de clientes mediante el análisis RFM y el algoritmo de aprendizaje no supervisado K-Means.



\---



\## 2. Objetivo general



Aplicar la metodología CRISP-DM para preparar y transformar un conjunto de datos comerciales, mejorando su calidad y generando variables que permitan una futura segmentación de clientes mediante técnicas de Machine Learning.



\### Objetivos específicos



\- Comprender el contexto comercial del conjunto de datos.

\- Identificar valores ausentes, duplicados e inconsistencias.

\- Aplicar procedimientos automatizados de limpieza de datos.

\- Transformar los datos mediante el análisis RFM.

\- Estandarizar las variables para su posterior utilización.

\- Proponer un algoritmo de aprendizaje no supervisado.

\- Evaluar la calidad de los datos antes y después de su preparación.

\- Documentar el proceso para garantizar su reproducibilidad.



\---



\## 3. Conjunto de datos



Se utiliza el dataset Online Retail, que contiene transacciones comerciales de una empresa minorista del Reino Unido, correspondientes al período comprendido entre diciembre de 2010 y diciembre de 2011.



\### Características originales



| Característica | Valor |

|---|---:|

| Registros originales | 541.909 |

| Variables originales | 8 |

| Clientes identificados | 4.372 |

| Países registrados | 38 |



\### Variables originales



| Variable | Descripción |

|---|---|

| InvoiceNo | Número de factura |

| StockCode | Código del producto |

| Description | Descripción del producto |

| Quantity | Cantidad de productos |

| InvoiceDate | Fecha y hora de la transacción |

| UnitPrice | Precio unitario |

| CustomerID | Identificador del cliente |

| Country | País del cliente |



Fuente de referencia:



\[Online Retail – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)



\---



\## 4. Metodología CRISP-DM



El proyecto se desarrolla mediante las seis fases de la metodología CRISP-DM.



| Fase | Actividades realizadas |

|---|---|

| 1. Comprensión del negocio | Definición del problema, objetivos y alcance del proyecto. |

| 2. Comprensión de los datos | Exploración, estadísticas descriptivas, visualizaciones y diagnóstico de calidad. |

| 3. Preparación de los datos | Limpieza, transformación, generación de variables RFM y estandarización. |

| 4. Modelado | Propuesta del algoritmo K-Means para la segmentación de clientes. |

| 5. Evaluación | Comparación de la calidad de los datos antes y después del procesamiento. |

| 6. Despliegue | Exportación de resultados, documentación y publicación del proyecto. |



\---



\## 5. Resultados de la limpieza de datos



El proceso de limpieza se realizó de manera secuencial, conservando el conjunto de datos original.



| Etapa | Registros eliminados | Registros restantes |

|---|---:|---:|

| Dataset original | 0 | 541.909 |

| Eliminación de duplicados | 5.268 | 536.641 |

| Eliminación de registros sin cliente | 135.037 | 401.604 |

| Eliminación de transacciones canceladas | 8.872 | 392.732 |

| Eliminación de cantidades no positivas | 0 | 392.732 |

| Eliminación de precios no positivos | 40 | 392.692 |



\### Resultados finales



| Indicador | Resultado |

|---|---:|

| Registros originales | 541.909 |

| Registros conservados | 392.692 |

| Registros eliminados | 149.217 |

| Porcentaje conservado | 72,46 % |

| Porcentaje eliminado | 27,54 % |

| Clientes finales | 4.338 |

| Valores ausentes finales | 0 |

| Registros duplicados finales | 0 |



Los valores atípicos identificados mediante el método IQR fueron conservados, debido a que pueden representar comportamientos comerciales reales.



\### Conciliación de importes



| Concepto | Importe |

|---|---:|

| Importe original con signo | £9.747.747,93 |

| Importe de compras positivas conservadas | £8.887.208,89 |

| Diferencia neta por registros excluidos | £860.539,04 |



El importe final representa compras positivas conservadas para el análisis RFM y no debe interpretarse como ventas netas contables.



\---



\## 6. Transformación de datos mediante RFM



El análisis RFM permite representar el comportamiento comercial de cada cliente mediante tres variables.



| Variable | Significado | Descripción |

|---|---|---|

| Recency | Recencia | Días transcurridos desde la última compra. |

| Frequency | Frecuencia | Número de facturas distintas realizadas por el cliente. |

| Monetary | Valor monetario | Importe acumulado de las compras conservadas. |



Como resultado, se obtuvo un conjunto de datos con 4.338 clientes.



Para preparar estas variables se aplicaron:



\- Transformación logarítmica mediante log1p.

\- Estandarización mediante StandardScaler.

\- Verificación de valores ausentes.

\- Validación de identificadores únicos.

\- Comprobación de la correspondencia entre los datos originales RFM y los datos escalados.



El identificador CustomerID se conserva para identificar a los clientes, pero no se considera una variable de entrada para el algoritmo.



\---



\## 7. Propuesta de modelado



Se propone utilizar el algoritmo K-Means, perteneciente al aprendizaje no supervisado, para identificar grupos de clientes con características comerciales similares.



Las variables de entrada propuestas son:



\- Recency.

\- Frequency.

\- Monetary.



Para determinar una cantidad adecuada de grupos se propone utilizar:



\- Método del codo.

\- Coeficiente de silueta.

\- Evaluación de estabilidad mediante remuestreo y particiones de validación.



Los posibles segmentos comerciales podrían incluir clientes frecuentes, clientes de alto valor, clientes ocasionales y clientes con riesgo de abandono.



En esta etapa no se realiza el entrenamiento del algoritmo. Los segmentos mencionados son ejemplos de posibles resultados y no corresponden a grupos obtenidos experimentalmente.



\---



\## 8. Estructura del proyecto



```text

TrabajoFinalMachineLearning/

│

├── DatosOriginales/

│   └── dataset.csv

│

├── DatosProcesados/

│   ├── Online\_Retail\_Limpio.csv

│   ├── Clientes\_RFM.csv

│   └── Clientes\_RFM\_Escalado.csv

│

├── Documentacion/

│   ├── Comparacion\_Calidad.csv

│   ├── Diccionario\_Datos\_Originales.csv

│   ├── Diccionario\_Datos\_RFM.csv

│   └── Registro\_Limpieza.csv

│

├── Imagenes/

│   └── ITQ.png

│

├── Notebooks/

│   └── Trabajo\_Final\_Online\_Retail.ipynb

│

├── .gitignore

├── README.md

└── Trabajo\_Final\_Online\_Retail.pdf

```



\---



\## 9. Tecnologías utilizadas



\- Python

\- Anaconda

\- Jupyter Notebook

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Git

\- GitHub



\---



\## 10. Instrucciones de ejecución



\### Paso 1. Clonar el repositorio



```bash

git clone https://github.com/eulloaitq/Fundamentos-de-Machine-Learning.git

```



\### Paso 2. Ingresar a la carpeta del proyecto



```bash

cd Fundamentos-de-Machine-Learning/TrabajoFinalMachineLearning

```



\### Paso 3. Crear un entorno de trabajo



```bash

conda create -n OnlineRetailML python=3.11 -y

conda activate OnlineRetailML

```



\### Paso 4. Instalar las librerías



```bash

pip install pandas numpy matplotlib seaborn scikit-learn notebook

```



\### Paso 5. Iniciar Jupyter Notebook



```bash

jupyter notebook

```



\### Paso 6. Abrir el notebook



Ingresar a la carpeta Notebooks y abrir:



Trabajo\_Final\_Online\_Retail.ipynb



Ejecutar las celdas secuencialmente desde el inicio para reproducir el proceso de preparación de datos.



\---



\## 11. Archivos de resultados



| Archivo | Registros | Variables |

|---|---:|---:|

| dataset.csv | 541.909 | 8 |

| Online\_Retail\_Limpio.csv | 392.692 | 9 |

| Clientes\_RFM.csv | 4.338 | 4 |

| Clientes\_RFM\_Escalado.csv | 4.338 | 4 |



Los archivos procesados se encuentran disponibles en la carpeta DatosProcesados.



La documentación de las variables, el registro de limpieza y la comparación de calidad se encuentran disponibles en la carpeta Documentacion.



\---



\## 12. Limitaciones



\- La eliminación de registros sin identificador de cliente reduce la cantidad de información disponible.

\- Algunos registros duplicados podrían corresponder a operaciones comerciales legítimas.

\- Los valores atípicos pueden influir en los resultados de un futuro modelo.

\- Algunos códigos especiales representan conceptos comerciales distintos de productos físicos.

\- Los datos corresponden a un período histórico.

\- El algoritmo K-Means se presenta como propuesta y no como modelo entrenado.



\---



\## 13. Conclusiones



La aplicación de la metodología CRISP-DM permitió desarrollar un proceso organizado y reproducible para la preparación de datos comerciales.



Mediante los procedimientos de limpieza y transformación se conservaron 392.692 registros, eliminando valores ausentes, duplicados y transacciones que no cumplían con los criterios establecidos.



El análisis RFM permitió generar información consolidada de 4.338 clientes, proporcionando una base adecuada para una futura segmentación mediante técnicas de aprendizaje no supervisado.



El proyecto demuestra la importancia de la calidad y preparación de los datos como etapas fundamentales para el desarrollo de soluciones de Machine Learning.



\---



\## 14. Referencias bibliográficas



Chapman, P., Clinton, J., Kerber, R., Khabaza, T., Reinartz, T., Shearer, C., \& Wirth, R. (2000). \*CRISP-DM 1.0: Step-by-step data mining guide\*.



Chen, D. (2015). \*Online Retail\* \[Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33



\---



\*\*Proyecto académico – Fundamentos de Machine Learning – 2026\*\*



