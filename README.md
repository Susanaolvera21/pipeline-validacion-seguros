# pipeline-validacion-seguros
Pipeline de validación y análisis de datos del sector seguros — CONDUSEF 2024
# Pipeline de Validación y Análisis de Reclamaciones de Seguros
## Proyecto de Portafolio — Susana Olvera Moreno

---

## Objetivo
Construir un pipeline end-to-end de validación, automatización 
y análisis de datos aplicado al sector financiero mexicano,
utilizando datos reales del Buró de Entidades Financieras.

---

## Fuente de Datos
- **Institución:** CONDUSEF — Buró de Entidades Financieras
- **Dataset:** Índice de Reclamaciones por Institución Financiera
- **Periodo:** 2024
- **Registros:** 327 instituciones financieras
- **URL:** https://www.datos.gob.mx/dataset/?q=CONDUSEF

---

## Tecnologías Utilizadas
- Python 3
- Pandas — carga, limpieza y transformación de datos
- SQLite — base de datos para consultas SQL
- Jupyter Notebook — desarrollo y documentación
- Matplotlib — visualización de datos

---

## Estructura del Proyecto
- Paso 1 — Validación de calidad de datos
- Paso 2 — Análisis exploratorio por institución y sector
- Paso 3 — Pipeline automatizado de validación
- Paso 4 — Consultas SQL para análisis sectorial
- Paso 5 — Visualizaciones

---

## Hallazgos Principales
1. El dataset no presenta nulos, duplicados ni valores negativos
2. Se detectaron 26 outliers con índice mayor a 200 que 
   requieren revisión
3. El sector con mejor desempeño es entidades de ahorro 
   y crédito con promedio de 2.65
4. Las SOFOMes presentan el índice más alto con promedio 
   de 89.79 — 3 veces sobre la media general
5. Existe alta variabilidad dentro del sector seguros — 
   desde 0.10 hasta 280.90
6. La distribución está sesgada a la derecha — la mediana 
   de 6.06 es más representativa que el promedio de 51.57

---

## Conclusiones
- La detección temprana de outliers es crítica para 
  garantizar la integridad de los datos
- La automatización del proceso de validación reduce 
  significativamente el tiempo de revisión manual
- SQL y Python combinados permiten análisis más eficientes 
  y reproducibles
- La combinación de estadística descriptiva y visualización 
  facilita la comunicación de hallazgos a perfiles no técnicos

---

## Contacto
- **Nombre:** Susana Olvera Moreno
- **LinkedIn:** linkedin.com/in/susana-olvera-analista-datos
- **Email:** susana.olvera.if@gmail.com
