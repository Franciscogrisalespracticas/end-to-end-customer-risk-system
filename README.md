# End-to-End Customer Risk & Anomaly Detection  
### Data Science + Seguridad Informática + Análisis Financiero

Proyecto **end-to-end de Ciencia de Datos** enfocado en la **detección de anomalías y riesgo** a partir de datos de transporte de gran volumen (Big Data).  
El proyecto combina análisis exploratorio, ingeniería de variables, Machine Learning no supervisado y evaluación de impacto, con un enfoque claro en **seguridad informática y toma de decisiones de negocio**.

Este repositorio está diseñado como **proyecto de portafolio profesional**, replicando el flujo de trabajo que seguiría un científico de datos en un entorno real.

---

##  Objetivo del proyecto

Demostrar cómo un científico de datos puede:

- Transformar datos crudos en información útil
- Detectar comportamientos atípicos (anomalías)
- Medir impacto financiero y operativo
- Justificar decisiones analíticas de forma explicable
- Diseñar una base sólida para automatización y control de riesgo

---

##  Dataset

- Fuente: NYC TLC Yellow Taxi Trip Records
- Formato: Parquet
- Volumen: Millones de registros (Big Data académico / empresarial)
- Uso: Análisis, modelado y detección de riesgo

> Por buenas prácticas, los archivos de datos grandes no se incluyen en el repositorio.

---

##  Enfoque del análisis

El proyecto adopta un **enfoque híbrido**:

- **Seguridad informática y riesgo**
  - Identificación de comportamientos anómalos
  - Detección de patrones sospechosos
  - Preparación para auditoría y monitoreo

- **Análisis comercial y financiero**
  - Evaluación de impacto económico
  - Identificación de viajes de alto valor/riesgo
  - Segmentación por horarios y tipo de pago

---

## Estructura del proyecto


---

## Descripción de los notebooks

### 01 — Data Ingestion
Carga eficiente del dataset en formato Parquet, selección de columnas relevantes y validación inicial de estructura.

### 02 — Big Data EDA
Análisis exploratorio de datos:
- estructura
- tipos de datos
- volumen
- consistencia general

### 03 — Feature Engineering
Creación de variables clave:
- temporales
- financieras (costos por km y por minuto)
- reglas de riesgo
- score de riesgo interpretable

Este notebook transforma datos crudos en **señales analíticas útiles**.

### 04 — Modeling (Machine Learning)
Aplicación de **Machine Learning no supervisado** (Isolation Forest) para:
- detección de anomalías
- generación de scores automáticos
- combinación de reglas + ML

### 05 — Evaluation & Business Impact
Evaluación del modelo desde una perspectiva profesional:
- distribución de riesgo
- impacto financiero
- comparación reglas vs ML
- análisis por segmentos

### 06 — Model Explainability
Explicabilidad del modelo:
- variables más influyentes
- comparación estadística normal vs anomalía
- explicación local de casos individuales
- enfoque orientado a auditoría y seguridad

---

##  ¿Por qué Machine Learning no supervisado?

El dataset no contiene etiquetas explícitas de fraude o riesgo.  
En escenarios reales, esto es común.

Se utiliza **Isolation Forest** porque:
- detecta anomalías sin etiquetas
- escala bien a grandes volúmenes
- permite priorizar casos según score
- es ampliamente usado en detección de fraude y monitoreo

---

## Relación con Seguridad Informática

El modelo puede entenderse como un **sensor analítico de anomalías**, capaz de:

- detectar comportamientos atípicos
- generar alertas basadas en datos
- apoyar auditorías
- integrarse a flujos de monitoreo o SOC

---

## Tecnologías utilizadas

- Python
- Pandas / NumPy
- Scikit-learn
- Isolation Forest
- VS Code (Jupyter)
- Git / GitHub

---

##  Próximos pasos (opcional)

- Automatización del pipeline completo
- Conversión de notebooks a scripts
- Ejecución programada (batch)
- Integración con sistemas de alerta
- Visualización ejecutiva

---

## Autor

Proyecto desarrollado como práctica profesional de Ciencia de Datos,
con enfoque en **riesgo, seguridad informática y análisis financiero**.
