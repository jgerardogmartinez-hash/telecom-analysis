# telecom-analysis

## Descripción

Análisis estadístico del comportamiento de clientes de **ConnectaTel**, empresa de telecomunicaciones con operaciones en México y Colombia (datos registrados hasta 2024).

El objetivo de este reporte es identificar patrones de uso, detectar comportamientos atípicos (outliers) y segmentar a los clientes según su edad y nivel de consumo, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

## Preguntas de negocio

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos intensivos, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado (Básico vs. Premium)?
- ¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la retención de clientes?

## Datos utilizados

- `plans.csv`: información de los planes actuales (precio mensual, minutos incluidos, mensajes incluidos, GB incluidos y costo por excedente).
  - **Básico:** $12 USD/mes (100 min, 100 mensajes, 5 GB).
  - **Premium:** $25 USD/mes (600 min, 500 mensajes, 20 GB).
- `users_latam.csv`: información de 4,000 clientes (edad, ciudad, fecha de registro, plan contratado y fecha de baja/`churn_date`).
- `usage.csv`: detalle de 40,000 eventos de uso real en 2024 — llamadas (`duration`) y mensajes (`length`).

## Metodología

1. **Carga y exploración inicial** (`shape`, `info()`, vista rápida de los tres datasets).
2. **Identificación de problemas de calidad** (valores nulos, sentinels numéricos y de texto, fechas fuera de rango).
3. **Limpieza básica** (imputación de sentinels de edad con la mediana, conversión de sentinels de ciudad y fechas futuras a nulos, validación MAR por tipo de evento).
4. **Resumen estadístico por usuario** (agregación filtrando `type == 'call'` para minutos de llamada, `left merge` con `users` e imputación con `0` para usuarios sin actividad).
5. **Visualización y detección de outliers** (histogramas comparativos por plan con `hue='plan'`, boxplots y cálculo de límites IQR).
6. **Segmentación de clientes** (por nivel de uso y por grupo de edad, más cruce entre ambas variables).
7. **Conclusiones y recomendaciones** (análisis ejecutivo con hallazgos cuantitativos e implicaciones de negocio).

## Cómo ejecutar el proyecto

1. **Dependencias:** Python 3.9+, `pandas`, `numpy`, `matplotlib`, `seaborn` y Jupyter Notebook (o Google Colab).
2. **Ubicación de los datos:** Asegúrate de colocar los archivos `plans.csv`, `users_latam.csv` y `usage.csv` en la ruta `/datasets/` (si ejecutas localmente o en Google Colab, ajusta las rutas en la celda de carga del Paso 1).
3. **Orden de ejecución:** Abre el notebook (`S7 Version-Estudiante-Project-ConnectaTel.ipynb`) en Jupyter o Google Colab y ejecuta todas las celdas en orden secuencial (`Kernel → Restart & Run All` o `Entorno de ejecución → Ejecutar todas`) para reproducir los gráficos, límites IQR, segmentaciones y resultados del Paso 1 al Paso 7.

## Principales hallazgos

### Calidad de datos y limpieza
- **`users.city`:** 469 nulos reales (11.725%) y 96 sentinels `"?"` (65 en Básico y 31 en Premium). Los `"?"` se convirtieron a `NA`, quedando 565 valores faltantes sin imputar para no distorsionar la distribución geográfica.
- **`users.age`:** 55 sentinels `-999` (1.375%) que afectaban la media (`33.74`) y la desviación estándar (`123.23`). Se imputaron con la mediana calculada sin sentinels (`48` años).
- **`users.reg_date`:** 40 fechas fuera de rango (año 2026) convertidas a `NaT` para conservar al cliente.
- **`usage.date`:** 50 nulos (0.125%) ya presentes antes de convertir a formato fecha (`0` nulos nuevos).
- **`usage.duration` y `usage.length` (MAR):** 22,076 nulos en `duration` (99.93% de los mensajes `text`) y 17,896 en `length` (99.93% de las llamadas `call`), conservados sin imputar. Se identificaron 16 eventos `text` con `duration` y 12 `call` con `length`; se filtró `type == 'call'` antes de sumar minutos (total exacto: **91,324.9 min**).

### Comparación por plan y segmentación (4,000 usuarios)
- **Planes Básico vs. Premium:** Aunque Básico concentra el **64.88%** de la base y Premium el **35.13%**, el consumo individual es casi idéntico en ambos planes: mensajes (**5.53** vs. **5.52**), llamadas (**4.45** vs. **4.52**), edad (**48.04** vs. **48.31**) y minutos totales (**22.57** vs. **23.31**). Esto sugiere que la elección del plan Premium ($25 vs. $12) responde probablemente a beneficios no observados aquí (como los 20 GB vs. 5 GB incluidos).
- **Segmentación por edad:** Predominan los **Adultos** (**50.45%**), seguidos de **Adultos mayores** (**30.55%**) y **Jóvenes** (**19.00%**).
- **Segmentación por nivel de uso:** Predomina **Uso medio** (**73.58%**), seguido de **Bajo uso** (**19.48%**, incluyendo al usuario `11082` sin actividad) y **Alto uso** (**6.95%**).
- **Cruce Edad × Uso:** El nivel de uso se mantiene casi constante en los tres grupos etarios (`Uso medio` entre **72.63%** y **74.33%**, y `Alto uso` entre **6.06%** y **7.58%**).

### Valores extremos (Outliers IQR)
- **`cant_mensajes`:** límite superior IQR = **11.5** (máx. 17).
- **`cant_llamadas`:** límite superior IQR = **10.5** (máx. 15).
- **`cant_minutos_llamada`:** límite superior IQR = **61.33** (máx. 155.69).
- Se conservaron porque podrían reflejar consumo intensivo real; se recomienda validar los registros de origen/facturación para descartar errores de captura.

## Recomendaciones (hipótesis a validar)

> *Nota: mayor uso no equivale automáticamente a mayor rentabilidad neta; se sugiere validar cada iniciativa con pruebas piloto (A/B) y medir su impacto en retención (churn) e ingreso neto (ARPU).*

- **Usuarios de Alto uso y outliers:** Validar primero qué plan tienen y si generan excedentes antes de ofrecer beneficios adicionales sin subir el precio; enfocar paquetes de fidelización en clientes con riesgo de baja.
- **Segmento de Uso medio (especialmente en Básico):** Probar mediante test A/B un descuento temporal de migración al plan Premium, priorizando a los usuarios que se acercan a los límites de su plan actual.
- **Usuarios de Bajo uso e inactivos (como el usuario `11082`):** Implementar primero campañas de adopción y diagnóstico (recordatorio de beneficios o encuesta breve) antes de ofrecer pruebas gratuitas de Premium, reservando estas últimas para clientes con riesgo de churn.

## Herramientas utilizadas
- Python
- pandas
- numpy
- seaborn / matplotlib
- Jupyter Notebook

## Autor
Juan Gerardo García Martínez
