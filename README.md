# Guía de revisión y sustentación — Grupo 4

Este documento recoge los cambios realizados en `reporte/informe_grupo4.qmd` y su versión compilada en PDF. También identifica los resultados principales, las decisiones metodológicas y las limitaciones que deben tenerse en cuenta durante la sustentación.

## 1. Cambios realizados en el informe

### 1.1. Contextualización del estudio

Se amplió la introducción para especificar:

- La pregunta de investigación que orienta el análisis.
- El criterio utilizado para asignar el grupo: \(7+3+0+4=14\), cuyo último dígito determina el año de estudio (2018).
- Las características de Saber 11: escala de 0 a 500, cinco pruebas y aplicaciones semestrales.
- La estructura del Índice de Desempeño Fiscal (IDF): escala de 0 a 100 y seis componentes establecidos por el DNP.

También se aclaró la interpretación de los componentes de Autofinanciación y Dependencia de transferencias, en los cuales valores menores representan un mejor resultado fiscal.

### 1.2. Delimitación temporal de los datos

Se precisó la relación temporal entre las dos fuentes:

- Saber 11 de 2018-1 corresponde a las pruebas presentadas en febrero de 2018.
- El IDF de 2017 representa la última vigencia fiscal completa anterior a la aplicación del examen.
- El IDF de 2018 corresponde al mismo año calendario, pero su periodo de medición se extiende hasta diciembre.

Esta distinción evita tratar ambas mediciones como si fueran simultáneas o establecer una relación temporal que los datos no permiten demostrar.

### 1.3. Efecto de los registros de Calendario B en Floridablanca

La revisión de duplicados permitió identificar que los 103 registros eliminados en Floridablanca (47 + 37 + 19) corresponden a tres instituciones privadas de Calendario B presentes en la base.

Estos registros tienen una media de 384.07 puntos. Al excluirlos:

- El promedio de Floridablanca pasa de 335.65 a 235.90.
- La diferencia individual entre Santander y Norte de Santander pasa de 46.53 a 6.75 puntos.

Este resultado es relevante porque evidencia que la composición de la muestra influye considerablemente en las comparaciones departamentales.

### 1.4. Comparaciones del IDF con el conjunto de municipios

Se unificó el criterio de comparación para utilizar los mismos grupos de referencia:

- 10 municipios con información de Saber 11.
- 117 municipios sin información educativa disponible.

Para el IDF de 2018, los promedios son 74.88 y 67.35, respectivamente.

También se separaron las figuras 2 y 3 para mejorar su lectura y evitar que compartieran títulos o leyendas.

### 1.5. Ajustes de presentación

Se eliminaron las salidas innecesarias de R, como impresiones de consola, rutas locales y tablas sin formato. Asimismo, se ajustó la presentación de la tabla correspondiente a `ESTU_ESTADOINVESTIGACION`.

### 1.6. Revisión de las conclusiones

Se eliminó una sección duplicada que presentaba una hipótesis como si fuera un resultado comprobado.

La conclusión actual delimita el alcance del estudio: los resultados son descriptivos, corresponden a los 10 municipios observados y no permiten establecer relaciones causales. La posible existencia de condiciones urbanas o socioeconómicas compartidas se conserva como una hipótesis que requeriría variables adicionales para ser evaluada.

---

## 2. Resultados y decisiones metodológicas que deben justificarse

### 2.1. ¿Por qué el análisis educativo solo incluye 10 de los 127 municipios?

La base disponible para 2018 contiene únicamente registros del periodo 2018-1, correspondiente a Calendario B. No se dispone de los registros de 2018-2, asociados principalmente a Calendario A.

Por esta razón, solo fue posible identificar información educativa para 10 municipios.

La cobertura no es necesariamente representativa del conjunto de municipios. De hecho, los 10 municipios observados presentan un IDF promedio de 74.88, frente a 67.35 de los 117 municipios restantes.

Además, el 99.1 % de los registros educativos corresponde al sector no oficial. Por tanto, existe una limitación importante en la composición de la muestra que debe considerarse al interpretar los resultados.

### 2.2. ¿Por qué el promedio individual (264.60) difiere del promedio municipal (227.22)?

Los dos promedios utilizan unidades de observación y ponderaciones diferentes.

El promedio individual considera cada estudiante como una observación, por lo que los municipios con mayor cantidad de estudiantes tienen mayor influencia sobre el resultado.

En cambio, el promedio municipal asigna el mismo peso a cada municipio, independientemente de su cantidad de estudiantes.

La diferencia se explica principalmente por la influencia de municipios como Floridablanca, que registra 153 estudiantes y presenta un promedio elevado.

La correlación entre el número de estudiantes y el promedio municipal es aproximadamente 0.87, lo que evidencia una asociación importante entre ambas variables dentro de la muestra.

### 2.3. ¿Por qué cambia la diferencia departamental al pasar del nivel individual al municipal?

A nivel individual, Santander presenta un promedio de 270.90 puntos, mientras que Norte de Santander registra 224.37. La diferencia es de 46.53 puntos.

Sin embargo, al calcular los promedios municipales, los resultados son mucho más cercanos: 227.47 para Santander y 226.22 para Norte de Santander.

La diferencia se relaciona con la composición de los registros. Los tres colegios privados de Calendario B identificados en Floridablanca tienen un efecto considerable sobre el promedio individual de Santander.

No corresponde clasificar este resultado directamente como paradoja de Simpson. La diferencia se explica por la ponderación de las observaciones y la composición de los grupos comparados. No se está realizando una estratificación convencional respecto a una tercera variable.

### 2.4. ¿Qué significa la correlación positiva entre el IDF y Saber 11?

Para 2018 se obtuvo una correlación de Pearson de \(r=0.648\) y una correlación ponderada de \(r_w=0.814\).

Estos resultados indican una asociación lineal positiva entre los promedios municipales de Saber 11 y el IDF dentro de los 10 municipios analizados.

Sin embargo, existen varias restricciones para interpretar esta asociación:

- La muestra contiene únicamente 10 municipios.
- El 99.1 % de los registros educativos corresponde a instituciones no oficiales.
- El componente Magnitud de la inversión presenta una correlación negativa (\(r=-0.528\)).
- Los coeficientes cambian al modificar la composición de la muestra: \(r=0.588\) al excluir Floridablanca y \(r=0.874\) al excluir municipios con menos de 15 estudiantes.

Por tanto, la correlación no demuestra que un mejor desempeño fiscal produzca mejores resultados educativos. Tampoco permite identificar qué factores explican la asociación observada.

La ponderación modifica la influencia de cada municipio sobre el coeficiente, por lo que ambos resultados deben interpretarse según el criterio de ponderación utilizado.

---

## 3. Alcance y limitaciones del análisis

Antes de presentar los resultados como evidencia de una relación fiscal-educativa, deben tenerse presentes las siguientes restricciones:

1. **Cobertura:** solo se dispone de información educativa para 10 de los 127 municipios.
2. **Representatividad:** la muestra está concentrada en instituciones no oficiales y en una aplicación específica de Saber 11.
3. **Temporalidad:** el IDF y Saber 11 no representan mediciones simultáneas de un mismo periodo.
4. **Tamaño de muestra:** con 10 municipios, los coeficientes de correlación pueden cambiar considerablemente ante la inclusión o exclusión de una sola observación.
5. **Inferencia:** el análisis es descriptivo y no permite establecer causalidad ni generalizar automáticamente los resultados a los 127 municipios.

En consecuencia, el estudio permite describir patrones de asociación en los municipios observados, pero no evaluar el efecto del desempeño fiscal sobre la calidad educativa.

## 4. Criterio para la sustentación

Cada integrante debe poder explicar las decisiones que dieron lugar a los resultados, no solamente repetir los valores obtenidos.

En particular, es necesario comprender:

- Cómo se construyó la muestra y por qué se excluyeron determinados registros.
- Qué diferencia existe entre el promedio individual y el municipal.
- Por qué la composición de los registros modifica las comparaciones departamentales.
- Qué mide el coeficiente de Pearson y qué cambia al utilizar ponderaciones.
- Por qué los resultados no permiten establecer causalidad ni generalizarse a todos los municipios.

Las cifras presentadas deben poder relacionarse con las tablas, gráficos y procedimientos del informe. Si una decisión metodológica no puede justificarse a partir de los datos o del procedimiento utilizado, no debe defenderse como una conclusión del estudio.