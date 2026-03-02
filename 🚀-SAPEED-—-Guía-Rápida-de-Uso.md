## 1. Introducción

Esta guía explica paso a paso cómo utilizar el sistema **SAPEED (Sistema de Análisis Psicométrico y Estructural de Evaluación Docente)** para analizar evaluaciones docentes a partir de archivos CSV.

Está diseñada para usuarios no técnicos.  
No se requiere conocimiento estadístico para seguir estos pasos.

---

# 2. Requisitos Previos

Antes de utilizar SAPEED, asegúrese de contar con:

✔ Un archivo `.csv` por profesor  
✔ Estructura idéntica de dimensiones e ítems en todos los archivos  
✔ Respuestas numéricas (por ejemplo, escala 1–5)  
✔ Un navegador actualizado  

---

# 3. Formato de los Archivos

Cada archivo debe cumplir:

- Un archivo por profesor
- Una fila por estudiante
- Columnas de ítems con estructura: DkQj

Ejemplo:

| D1Q1 | D1Q2 | D2Q1 | D2Q2 |
|------|------|------|------|
| 4 | 5 | 3 | 4 |
| 5 | 4 | 4 | 5 |

Donde:

- `D1` = Dimensión 1
- `Q1` = Ítem 1 de la dimensión

⚠ Todos los archivos deben tener exactamente las mismas dimensiones e ítems.

---

# 4. Flujo de Uso Paso a Paso

## Paso 1 — Cargar Archivos

1. Ingrese al dashboard SAPEED.
2. En la sección **Upload Professor Files**, seleccione todos los archivos `.csv`.
3. El sistema validará automáticamente la estructura.

Si aparece un error de “Inconsistent structure”, significa que algún archivo no coincide con los demás.

---

## Paso 2 — Seleccionar Profesor

1. En la sección **Professor Comparison**, seleccione el profesor que desea analizar.
2. El sistema actualizará automáticamente todas las visualizaciones.

---

## Paso 3 — Interpretar el Promedio Institucional

En la sección **Institutional Average**, se muestra el promedio general por dimensión considerando todos los estudiantes de todos los profesores.

Este promedio está ponderado por número de estudiantes.

---

## Paso 4 — Analizar el Desempeño del Profesor

En la sección **Professor Performance Overview**, encontrará:

### 📊 Gráfica de barras
Compara:
- Media del profesor
- Media institucional
- Intervalo de confianza 95%

### 🕸 Gráfica radar
Visualización comparativa multidimensional.

### 📋 Tabla de clasificación

El sistema clasifica cada dimensión como:

- **Above Institutional (Significant)**  
- **Within Institutional Range**  
- **Below Institutional (Significant)**  

Esto depende de si la media del profesor está fuera del intervalo de confianza institucional.

---

## Paso 5 — Revisar Confiabilidad

En la sección **Reliability Analysis**:

Se muestra:

- α estratificada institucional
- α por dimensión
- α del profesor seleccionado

Esto indica consistencia interna del instrumento.

---

## Paso 6 — Examinar Correlaciones

En **Correlation Analysis** se presentan tres niveles:

1. Nivel estudiante (institucional pooled)
2. Nivel profesor (ecológico)
3. Dentro del profesor seleccionado

Las matrices muestran relaciones entre dimensiones.

---

## Paso 7 — Modelado Ridge

En **Ridge Regression**:

1. Seleccione una dimensión objetivo.
2. El sistema modelará esa dimensión usando las demás.
3. Se mostrará:
   - Mejor λ (regularización)
   - Error de validación cruzada
   - Coeficientes estandarizados
   - Curva de regularización

Esto permite explorar cómo se relacionan estructuralmente las dimensiones.

---

# 5. Mensajes Comunes y Cómo Resolverlos

### “Inconsistent dimension structure”
Algún archivo tiene dimensiones o ítems distintos.  
Verifique que todos los CSV tengan exactamente las mismas columnas.

### “Not enough students”
El número de estudiantes es bajo para análisis estables.  
Se recomienda mínimo 10 para correlaciones y 30 para modelado.

### “No valid DkQj columns found”
El archivo no contiene columnas con formato `DkQj`.

---

# 6. Buenas Prácticas

✔ Subir todos los profesores simultáneamente  
✔ Revisar que no existan celdas con texto  
✔ Mantener escala homogénea (por ejemplo, 1–5)  
✔ Interpretar resultados en conjunto, no por una sola métrica  

---

# 7. Advertencias Importantes

SAPEED:

- No establece causalidad.
- No reemplaza comités académicos.
- No genera decisiones administrativas automáticas.
- Es una herramienta técnica de análisis cuantitativo.

---

# 8. Resumen Visual del Flujo

1️⃣ Cargar archivos  
2️⃣ Validar estructura  
3️⃣ Seleccionar profesor  
4️⃣ Interpretar comparación institucional  
5️⃣ Revisar confiabilidad  
6️⃣ Analizar correlaciones  
7️⃣ Explorar modelo Ridge  

---

# Conclusión

SAPEED permite analizar evaluación docente de forma estructurada, transparente y reproducible.  

Para comprender en profundidad cada sección, consulte las páginas técnicas del Wiki.