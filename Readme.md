

\# README: Análisis de Segmentación de Vendedores en MercadoLibre



Este documento consolida el análisis de clusterización y sub-clusterización de vendedores, proporcionando una visión detallada de los diferentes segmentos identificados y sus características clave. El objetivo es permitir una comprensión más profunda del ecosistema de vendedores y facilitar la toma de decisiones estratégicas.



\## 1. Preprocesamiento y Creación de Características de Vendedor



Inicialmente, los datos de productos (`df\_challenge\_meli\_base.csv`) fueron preprocesados para crear un perfil consolidado para cada vendedor (`sellers\_df`). Esto incluyó:



\*   \*\*Manejo de Valores Faltantes:\*\* Imputación de `seller\_reputation` y `price`.

\*   \*\*Eliminación de Duplicados.\*\*

\*   \*\*Eliminación de Columnas Irrelevantes:\*\* `tim\_day`, `category\_id`, `titulo`, `url`.

\*   \*\*Ingeniería de Características:\*\* Creación de `price\_higher\_than\_regular`.

\*   \*\*Agregación a Nivel de Vendedor:\*\* Cálculo de estadísticas (`min`, `mean`, `max`) para variables numéricas (`stock`, `price`), conteo de productos por `categoria`, `seller\_reputation`, `logistic\_type`, `condition`, `is\_refurbished` (utilizando One-Hot Encoding y sumatoria), y métricas de diversidad (`total\_products`, `unique\_categories\_count`).



El DataFrame `sellers\_df` resultante contiene una representación rica de cada vendedor.



\## 2. Reducción de Dimensionalidad con PCA



Para manejar la alta dimensionalidad de `sellers\_df` y facilitar el clustering, se aplicó un Análisis de Componentes Principales (PCA) a todas las variables estandarizadas de `sellers\_df`.



\### Análisis de Cargas de PCA (Top 20 Componentes Principales)



Se seleccionaron 20 componentes principales, que en conjunto capturan aproximadamente el \*\*52.67% de la varianza total\*\*. Las cargas de PCA revelaron las variables originales más influyentes en cada componente:



\*   \*\*PC\_1 (11.67% de varianza explicada):\*\* Asociado a \*\*volumen de ventas, buena reputación, productos nuevos y logística avanzada (XD)\*\*. Variables clave: `is\_refurbished\_False`, `total\_products`, `condition\_new`, `seller\_reputation\_green\_platinum`, `logistic\_type\_XD`.

\*   \*\*PC\_2 (4.45% de varianza explicada):\*\* Captura la \*\*especialización en categorías de cuidado personal\*\* (`CPG PERSONAL CARE`, `BEAUTY PERSONAL CARE`, `HAIR`) y `logistic\_type\_FBM`.

\*   \*\*PC\_3 (3.66% de varianza explicada):\*\* Define el \*\*nivel de precios\*\* (`price\_mean`, `price\_min`, `price\_max`).

\*   \*\*PC\_4 (3.14% de varianza explicada):\*\* Relacionado con el \*\*nivel de stock\*\* (`stock\_mean`, `stock\_max`, `stock\_min`).

\*   \*\*PC\_5 (3.06% de varianza explicada):\*\* Combina \*\*logística (`logistic\_type\_XD` positiva, `logistic\_type\_DS` negativa) y stock\*\* (cargas negativas para `stock\_mean`, `stock\_min`).



Los componentes restantes capturan varianza adicional, a menudo asociada con categorías de productos más específicas, tipos de reputación o combinaciones de logística y condición.



\## 3. Clustering Principal con DBSCAN



Se aplicó DBSCAN a los 20 componentes principales de todas las variables estandarizadas, identificando 5 clusters principales (0 a 4) y un cluster de ruido (-1).



\### Caracterización de Clusters DBSCAN



\#### Cluster -1: Vendedores de Ruido (Outliers Generales)

\*   \*\*Tamaño:\*\* 25489 vendedores (54.7% del total). El grupo más grande y heterogéneo.

\*   \*\*Características:\*\* Niveles promedio de stock y precios. `total\_products` (6.30) y `unique\_categories\_count` (2.24) promedio. Alta proporción de `seller\_reputation\_Desconocido` (0.03) o `newbie` (0.17). Menor uso de logística `FBM` (1.09) y `XD` (3.96), pero alta `DS` (0.83). Principalmente productos `condition\_new` (5.90).

\*   \*\*Interpretación:\*\* Vendedores con patrones menos consistentes, a menudo más pequeños o nuevos, sin una especialización clara.



\#### Cluster 0: Vendedores Estándar/Medianos

\*   \*\*Tamaño:\*\* 16104 vendedores (34.6% del total). Segundo grupo más grande.

\*   \*\*Características:\*\* Valores promedio de stock (`stock\_mean`: 44.63) y precios (`price\_mean`: 5593.54). `total\_products` (1.21) y `unique\_categories\_count` (1.05) moderados. Baja `seller\_reputation\_Desconocido` (0.00) o `newbie` (0.27), y moderada `green\_platinum` (0.07). Frecuente uso de `logistic\_type\_FBM` (0.19) y `XD` (0.80). Muy alta proporción de `condition\_new` (0.97).

\*   \*\*Interpretación:\*\* Vendedores que operan de manera estándar o mediana, con productos nuevos y énfasis en la eficiencia logística.



\#### Cluster 1: Vendedores de Volumen Moderado, Buena Reputación, Logística XD

\*   \*\*Tamaño:\*\* 1375 vendedores (3.0% del total).

\*   \*\*Características:\*\* Stock (`stock\_mean`: 93.14) y precios (`price\_mean`: 915.10) ligeramente superiores. Mayores `total\_products` (1.09) y `unique\_categories\_count` (1.05). Muy alta `seller\_reputation\_green\_platinum` (0.10). Alta dependencia de `logistic\_type\_XD` (0.75). Predominantemente `condition\_new` (0.90).

\*   \*\*Interpretación:\*\* Vendedores con buen rendimiento, alto volumen de productos nuevos, excelente reputación y fuerte apoyo en logística XD.



\#### Cluster 2: Vendedores con Precios Bajos y Mucho Stock

\*   \*\*Tamaño:\*\* 1045 vendedores (2.2% del total).

\*   \*\*Características:\*\* Altos niveles de stock (`stock\_mean`: 48.72), pero precios bajos (`price\_mean`: 2766.20). `total\_products` (1.13) alto, `unique\_categories\_count` (1.12) moderado. Baja `seller\_reputation\_green\_platinum` (0.06), más `newbie` (0.16). Uso moderado de `logistic\_type\_FBM` (0.23). Principalmente `condition\_new` (0.98).

\*   \*\*Interpretación:\*\* Vendedores con estrategia de precios bajos y grandes volúmenes de stock, posiblemente en productos de alta rotación.



\#### Cluster 3: Vendedores de Reputación Desconocida/Baja, Uso de FBM

\*   \*\*Tamaño:\*\* 1014 vendedores (2.2% del total).

\*   \*\*Características:\*\* Stock (`stock\_mean`: 45.72) y precios (`price\_mean`: 2049.66) promedio. `total\_products` (1.02) y `unique\_categories\_count` (1.02) por debajo del promedio. Alta `seller\_reputation\_Desconocido` (0.00 en promedio, pero más prevalente) y `newbie` (0.21), baja `green\_platinum` (0.06). Mayor uso de `logistic\_type\_FBM` (0.14).

\*   \*\*Interpretación:\*\* Vendedores con menor reputación, oferta limitada de productos y que a menudo utilizan FBM.



\#### Cluster 4: Vendedores con Productos Usados/Reacondicionados y Mayor Diversidad

\*   \*\*Tamaño:\*\* 1559 vendedores (3.3% del total).

\*   \*\*Características:\*\* Stock (`stock\_mean`: 11.05) promedio, precios (`price\_mean`: 107756.14) ligeramente más altos. `total\_products` (1.00) y `unique\_categories\_count` (1.00). Mezcla de reputaciones. Mayor proporción de `condition\_used` (0.59) y `is\_refurbished\_True` (0.00), y menor `condition\_new` (0.41).

\*   \*\*Interpretación:\*\* Especializados en productos usados o reacondicionados, con una gama de productos más diversa. La reputación es variada.



\## 4. Sub-clustering por Categorías para Clusters -1 y 0



Para una mayor granularidad, se realizó un sub-clustering basado solo en las categorías de productos para los clusters -1 y 0, que eran los más grandes y mostraban mayor heterogeneidad.



\### Sub-clustering del Cluster -1 (Vendedores de Ruido / Outliers Generales)



Se aplicó PCA a las variables de categoría del Cluster -1 (10 componentes principales que capturan ~81.32% de la varianza) y luego DBSCAN, identificando 4 sub-clusters principales y un sub-cluster de ruido (-1).



\#### Sub-Cluster -1 (Ruido del Sub-Clustering de Categorías)

\*   \*\*Tamaño:\*\* 8899 vendedores.

\*   \*\*Características:\*\* Representan eloriginal sin especialización clara. `stock\_mean` (335.78), `price\_mean` (230752.19). Alta `seller\_reputation\_Desconocido` (0.03) y `newbie` (0.16). Alto uso de `logistic\_type\_DS` (0.82).

\*   \*\*Interpretación:\*\* Vendedores sin un foco de categoría discernible, posiblemente con catálogos muy amplios y poca profundidad.



\#### Sub-Cluster 0 (Vendedores de Categorías Diversas / Baja Especialización)

\*   \*\*Tamaño:\*\* 15661 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (592.69), `price\_mean` (239999.04). Proporciones similares de reputación al sub-cluster de ruido. Frecuente `logistic\_type\_DS` (0.84). Las medias de las categorías son bajas y distribuidas.

\*   \*\*Interpretación:\*\* Generalistas con una oferta variada sin una categoría predominante.



\#### Sub-Cluster 1: Especialistas en "ACC CARS \& VANS"

\*   \*\*Tamaño:\*\* 412 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (1353.20) y `price\_mean` (272844.75) altos. Alta media en `categoria\_ACC CARS \& VANS` (1.47).

\*   \*\*Interpretación:\*\* Nicho de accesorios para automóviles y vehículos, con productos de mayor valor.



\#### Sub-Cluster 2: Especialistas en "DECOR"

\*   \*\*Tamaño:\*\* 262 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (940.75), `price\_mean` (237463.15) moderados. Alta media en `categoria\_DECOR` (1.28).

\*   \*\*Interpretación:\*\* Vendedores enfocados en productos de decoración para el hogar.



\#### Sub-Cluster 3: Especialistas en "TOOLS" y "CONSTRUCTION"

\*   \*\*Tamaño:\*\* 255 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (784.91), `price\_mean` (250325.32) promedio. Altas medias en `categoria\_TOOLS` (0.97) y `categoria\_CONSTRUCTION` (0.10).

\*   \*\*Interpretación:\*\* Vendedores centrados en herramientas y materiales de construcción.



\### Sub-clustering del Cluster 0 (Vendedores Estándar/Medianos)



Se aplicó PCA a las variables de categoría del Cluster 0 (15 componentes principales que capturan ~91.50% de la varianza) y luego DBSCAN, identificando 6 sub-clusters principales y un sub-cluster de ruido (-1).



\#### Sub-Cluster -1 (Ruido del Sub-Clustering de Categorías)

\*   \*\*Tamaño:\*\* 8973 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (43.94), `price\_mean` (5370.07). `seller\_reputation\_newbie` (0.28). Fuerte `logistic\_type\_XD` (0.80) y `FBM` (0.19).

\*   \*\*Interpretación:\*\* Vendedores generalistas dentro del Cluster 0, sin una especialización categórica clara.



\#### Sub-Cluster 0: Especialistas en "CELL PHONES \& TELEPHONES"

\*   \*\*Tamaño:\*\* 825 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (26.82), `price\_mean` (26798.09) altos. `categoria\_CELL PHONES \& TELEPHONES` (1.00). Uso exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores altamente especializados en telefonía móvil, con precios más altos.



\#### Sub-Cluster 1: Especialistas en "CPG FOOD \& BEVERAGES"

\*   \*\*Tamaño:\*\* 866 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (32.90), `price\_mean` (3083.29). `categoria\_CPG FOOD \& BEVERAGES` (1.00). Uso exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores de productos de alimentos y bebidas, con logística directa y precios competitivos.



\#### Sub-Cluster 2: Especialistas en "SPORTS \& FITNESS" y "CLOTHING \& ACCESSORIES"

\*   \*\*Tamaño:\*\* 1028 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (58.31), `price\_mean` (3842.34). Doble especialización: `categoria\_SPORTS \& FITNESS` (0.49) y `categoria\_CLOTHING \& ACCESSORIES` (0.51). Uso exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores con enfoque en deporte y moda, combinando artículos deportivos y de vestimenta.



\#### Sub-Cluster 3: Especialistas en "HOME \& FURNITURE" y "DECOR"

\*   \*\*Tamaño:\*\* 1476 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (49.33), `price\_mean` (10385.25). Especialización: `categoria\_HOME \& FURNITURE` (0.50) y `categoria\_DECOR` (0.50). Uso casi exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores centrados en productos para el hogar y decoración.



\#### Sub-Cluster 4: Especialistas en "CPG PERSONAL CARE" y "BEAUTY PERSONAL CARE"

\*   \*\*Tamaño:\*\* 1329 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (51.57), `price\_mean` (1362.59). Especialización: `categoria\_CPG PERSONAL CARE` (0.50) y `categoria\_BEAUTY PERSONAL CARE` (0.50). Uso casi exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores dedicados a productos de cuidado personal y belleza, con precios más bajos.



\#### Sub-Cluster 5: Especialistas en "CLOTHING \& ACCESSORIES" y "APPAREL"

\*   \*\*Tamaño:\*\* 1607 vendedores.

\*   \*\*Características:\*\* `stock\_mean` (44.82), `price\_mean` (6296.22). Especialización: `categoria\_CLOTHING \& ACCESSORIES` (0.50) y `categoria\_APPAREL` (0.50). Uso casi exclusivo de `logistic\_type\_DS` (1.00).

\*   \*\*Interpretación:\*\* Vendedores enfocados en ropa y accesorios de moda.



\## 5. Conclusión General y Próximos Pasos



El análisis de clusterización y sub-clusterización ha revelado la \*\*heterogeneidad\*\* del ecosistema de vendedores. Los "vendedores de ruido" (Cluster -1) no son un grupo amorfo, sino que contienen sub-grupos con \*\*especializaciones de nicho claras\*\*, mientras que los "vendedores estándar" (Cluster 0) también se diferencian en \*\*especializaciones categóricas específicas\*\*.



\### Insights Clave:



\*   \*\*Diferenciación de Estrategias:\*\* La plataforma no debería aplicar una estrategia "talla única" para todos los vendedores.

\*   \*\*Nicho de Mercado:\*\* Existe un potencial significativo para apoyar a vendedores de nicho (ej., automotriz, decoración, herramientas) a través de herramientas y promociones especializadas.

\*   \*\*Eficiencia Logística:\*\* Los clusters de alto rendimiento y los sub-clusters especializados en el Cluster 0 a menudo utilizan tipos de logística específicos (ej., XD, DS), lo que destaca la importancia de la logística en el éxito del vendedor.

\*   \*\*Reputación y Soporte:\*\* Los vendedores en clusters de "ruido" o con "baja reputación" pueden necesitar programas de apoyo más intensivos para mejorar su desempeño.



\### Próximos Pasos:



1\.  \*\*Desarrollo de Estrategias Personalizadas:\*\* Utilizar estos segmentos para diseñar campañas de marketing, programas de incentivos y herramientas específicas para cada tipo de vendedor.

2\.  \*\*Monitoreo Continuo:\*\* Implementar un sistema para monitorear la evolución de los vendedores dentro de sus clusters y la eficacia de las estrategias aplicadas.

3\.  \*\*Refinamiento del Sub-clustering:\*\* Investigar sub-clusters adicionales en otros clusters principales (ej. 1, 2, 3, 4) para una comprensión aún más profunda.

4\.  \*\*Integración con un LLM:\*\* Como se ha demostrado con el prompt dinámico, utilizar un LLM para generar recomendaciones personalizadas y accionables para cada vendedor, basándose en su perfil y el de su cluster/sub-cluster.



Esta segmentación ofrece una base sólida para optimizar la relación con los vendedores, impulsar su crecimiento y, en última instancia, fortalecer el marketplace en su conjunto.





\# Resumen del Notebook: Ollama en Colab para Estrategias de Venta



Este notebook demuestra cómo configurar y utilizar \[Ollama](https://ollama.ai/) en Google Colab, junto con la librería \[Langchain](https://python.langchain.com/docs/integrations/llms/ollama) para generar estrategias comerciales personalizadas para vendedores.



\## Contenido



1\.  \*\*Configuración del Entorno\*\*

&nbsp;   \*   Instalación de `colab-xterm` para interacción con terminal.

&nbsp;   \*   Descarga e instalación de Ollama.

&nbsp;   \*   Inicio del servicio Ollama y descarga del modelo `mistral`.

&nbsp;   \*   Verificación de los modelos de Ollama instalados (`!ollama list`).

&nbsp;   \*   Instalación de la integración `langchain-ollama`.



2\.  \*\*Definición del Perfil y la Estrategia\*\*

&nbsp;   \*   Se define un `Perfil del Vendedor "Premium"` con características clave (stock, precio, reputación, logística, categorías de productos).

&nbsp;   \*   Se crea un `Output Requerido` que solicita una estrategia comercial detallada para un vendedor genérico que desee alcanzar el nivel "Premium". La estrategia debe incluir:

&nbsp;       \*   Recomendaciones Estratégicas (al menos 5): Estrategias de Precios, Gestión de Stock, Optimización de Logística, Diversificación de Categorías, Mejora de Reputación.

&nbsp;       \*   Métricas de Éxito Potenciales.



3\.  \*\*Implementación con Langchain y Ollama\*\*

&nbsp;   \*   Se utiliza `ChatPromptTemplate` de Langchain para estructurar la petición al modelo.

&nbsp;   \*   Se inicializa `OllamaLLM` con el modelo `mistral`.

&nbsp;   \*   Se construye una cadena (`chain`) que combina el prompt con el modelo Ollama.



4\.  \*\*Generación de Estrategias para Vendedores Específicos\*\*

&nbsp;   \*   El notebook incluye ejemplos de perfiles de vendedores (`seller\_1` a `seller\_5`).

&nbsp;   \*   Para cada vendedor, se invoca la cadena (`chain.invoke()`) para obtener recomendaciones personalizadas basadas en el `Perfil Premium` definido y las características del vendedor dado.



\## Cómo usar



1\.  Ejecuta las celdas de instalación y configuración de Ollama.

2\.  Asegúrate de que el modelo `mistral` esté correctamente cargado y el servicio Ollama esté activo.

3\.  Modifica el perfil del vendedor (`vendedor`) en la celda `chain.invoke()` para obtener una estrategia personalizada para cualquier vendedor que desees evaluar.



\## Resultados



El notebook genera recomendaciones estratégicas detalladas y métricas de éxito potenciales para diferentes perfiles de vendedores, ayudándolos a entender cómo pueden evolucionar para alinearse con el "Perfil Premium".

