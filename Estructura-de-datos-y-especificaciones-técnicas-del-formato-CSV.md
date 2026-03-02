# 📂 SAPEED — Formato de Datos y Especificaciones Técnicas

## 1. Propósito de esta Sección

Este documento define el formato exacto que deben cumplir los archivos `.csv` utilizados en SAPEED.

La correcta estructura garantiza:

- Integridad psicométrica
- Consistencia entre profesores
- Reproducibilidad institucional
- Comparabilidad válida de resultados

---

# 2. Estructura General del Archivo

Cada archivo debe representar **un profesor**.

Cada fila representa **un estudiante**.

Cada columna representa **un ítem del instrumento**.

Formato:

| D1Q1 | D1Q2 | D1Q3 | D2Q1 | D2Q2 | D3Q1 | ... |
|------|------|------|------|------|------|-----|
| 4 | 5 | 4 | 3 | 4 | 5 | ... |
| 5 | 4 | 5 | 4 | 4 | 4 | ... |

---

# 3. Convención de Nombres de Columnas

Las columnas deben seguir estrictamente la estructura:

\[
DkQj
\]

donde:

- \( Dk \) = Dimensión k
- \( Qj \) = Ítem j dentro de la dimensión k

Ejemplos válidos:

- D1Q1
- D1Q2
- D2Q1
- D3Q4

Ejemplos inválidos:

- d1q1 (minúsculas)
- Dim1Q1
- Q1D1
- D1-Q1

⚠ El sistema distingue mayúsculas y minúsculas.

---

# 4. Reglas Obligatorias de Consistencia

Todos los archivos cargados simultáneamente deben cumplir:

1. Mismo número de dimensiones
2. Mismos ítems por dimensión
3. Mismo nombre exacto de columnas
4. Mismo orden lógico de estructura (aunque el orden físico puede variar)

Si algún archivo no cumple estas reglas, SAPEED detendrá la ejecución.

---

# 5. Tipo de Datos Permitidos

Las respuestas deben ser:

- Numéricas
- Dentro de una escala consistente (ejemplo: 1–5)

El sistema convierte automáticamente valores a numérico.  
Valores no numéricos serán tratados como faltantes (NA).

---

# 6. Valores Faltantes

Si existen celdas vacías:

- Se consideran valores faltantes.
- El promedio por dimensión se calcula ignorando NA.
- En análisis que requieren completitud total (como α), las filas incompletas pueden ser excluidas.

Recomendación: minimizar datos faltantes antes de cargar.

---

# 7. Nombre del Archivo

El nombre del archivo se utiliza como identificador del profesor.

Ejemplo: profesor123.csv

El identificador será:

profesor123

No utilizar espacios ni caracteres especiales en el nombre.

---

# 8. Ejemplo Completo

Archivo: `P001.csv`

Contenido:

| D1Q1 | D1Q2 | D2Q1 | D2Q2 |
|------|------|------|------|
| 4 | 5 | 3 | 4 |
| 5 | 4 | 4 | 5 |
| 4 | 4 | 4 | 4 |

Interpretación:

- 2 dimensiones
- 2 ítems por dimensión
- 3 estudiantes evaluaron al profesor

---

# 9. Errores Comunes

## Error: “No valid DkQj columns found”
El archivo no contiene columnas con formato correcto.

## Error: “Inconsistent dimension structure”
Algún archivo tiene ítems distintos a los demás.

## Error: Resultados vacíos
Puede haber:
- Todas las columnas con texto
- Muchas celdas vacías
- Problemas de codificación

---

# 10. Recomendaciones Institucionales

✔ Mantener una plantilla oficial del instrumento  
✔ No modificar nombres de columnas  
✔ No mezclar versiones distintas del instrumento  
✔ Validar archivos antes de subir  

---

# Conclusión

El formato de datos es la base del funcionamiento correcto de SAPEED.

Una estructura consistente garantiza que los resultados:

- Sean comparables
- Sean reproducibles
- Sean metodológicamente defendibles