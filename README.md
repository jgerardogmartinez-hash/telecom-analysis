# telecom-analysis

## Descripción

- ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia.
El objetivo de este reporte es identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

## Preguntas de negocio

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?

## Datos utilizados

- plans: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
- users_latam: información de clientes: edad, ciudad, fecha de registro, plan contratado.
- usage: el detalle de uso real: llamadas (duración) y mensajes (longitud).

## Metodología

- Cargar y explorar
- Identificacion de problemas de calidad
- Limpieza basica
- Summary statistics
- Visualizacion y outliers
- Segmentacion
- Conclusiones y recomendaciones

## Principales hallazgos

- En el data frame de users, se observaron 469 nulos en la columna de ciudad, representando el 11.725%. En el df usage, se presentaron 22,076 nulos en la columna de duration y 17896 en length, representando el 55.19% y el 44.74%, respectivamente. En todos los caso se optó por no imputar estos valores, manteniéndolos como NaN para no distorsionar las métricas.

- Se identificaron dos segmentaciones: una por nivel de uso (Alto, Medio, Bajo) y otra por edad (Joven, Adulto, Adulto mayor). En la segmentación por uso, la mayoría de los usuarios presenta un nivel medio, seguido de bajo uso y, en último lugar, alto uso. En la segmentación por edad, predominan los adultos, seguidos de los adultos mayores y, por último, los jóvenes. Al cruzar ambas variables, no se observan diferencias relevantes en el nivel de uso según la edad: 'Uso medio' se mantiene entre 72% y 74% en los tres grupos, y 'Alto uso' entre 6% y 8%.

## Recomendaciones

- Para el segmento de uso alto, se recomienda aplicar un plan premium con más beneficios manteniendo el costo actual, con el fin de capitalizar ese ingreso sin perderlo.

- Para los adultos de uso medio, ofrecer un descuento temporal en el plan premium, con el fin de incentivar la prueba del plan premium; con esto se busca que prueben el plan y decidan quedarse en él, generando mayores ingresos por usuario para ConnectaTel.

- Para los usuarios de bajo uso, ofrecer una prueba gratuita de 1 mes, con el fin de que conozcan los beneficios del plan premium, lo que podría traducirse en un aumento de usuarios en ese plan.


## Herramientas utilizadas
- Python
- pandas
- numpy
- seaborn / matplotlib

## Autor
Juan Gerardo García Martínez
