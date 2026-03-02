# 📊 Sistema de Análisis Psicométrico y Estructural de Evaluación Docente
### Facultad de Estudios Superiores Acatlán – UNAM

[licenseBDG:](https://img.shields.io/badge/License-CC-orange?style=plastic)
[license:](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.en)

[mywebsiteBDG]:https://img.shields.io/badge/website-jaorduz.github.io-0abeeb?style=plastic
[mywebsite]: https://jaorduz.github.io/

[mygithubBDG-jaorduz]: https://img.shields.io/badge/jaorduz-repos-blue?logo=github&label=jaorduz&style=plastic
[mygithub-jaorduz]: https://github.com/jaorduz/

[mygithubBDG-jaorduc]: https://img.shields.io/badge/jaorduc-repos-blue?logo=github&label=jaorduc&style=plastic 
[mygithub-jaorduc]: https://github.com/jaorduc/

[myXprofileBDG]: https://img.shields.io/static/v1?label=Follow&message=jaorduc&color=2ea44f&style=plastic&logo=X&logoColor=black
[myXprofile]:https://twitter.com/jaorduc


[![website - jaorduz.github.io][mywebsiteBDG]][mywebsite]
[![Github][mygithubBDG-jaorduz]][mygithub-jaorduz]
[![Github][mygithubBDG-jaorduc]][mygithub-jaorduc]
[![Follow @jaorduc][myXprofileBDG]][myXprofile]


---

<p style="text-align:right; font-family:verdana;"><a href="mywebsiteBDG" style="color:#3364ff; text-decoration:none;">@Javier Orduz</a></p>    

---
Este repositorio contiene la información sobre el sitio [SAPEED — Documento Técnico Interno](https://XXXXXX.stremalit.ap)



## 1. ¿Qué es SAPEED?

**SAPEED** es un sistema de análisis estadístico y psicométrico diseñado para procesar evaluaciones docentes basadas en respuestas estudiantiles a nivel ítem.  

El sistema permite:

- Analizar resultados por **profesor**
- Calcular promedios institucionales ponderados por estudiante
- Evaluar **confiabilidad interna** del instrumento
- Examinar relaciones estructurales entre dimensiones
- Modelar dependencias entre dimensiones mediante **Ridge Regression con validación cruzada**

El sistema opera a partir de múltiples archivos `.csv`, uno por profesor, que contienen respuestas estudiantiles organizadas por ítems con la estructura: Dk Qj donde:

- `Dk` = dimensión k del instrumento
- `Qj` = ítem j dentro de la dimensión

---

## 2. Propósito del Sistema

InstruMentrics tiene como finalidad:

1. Proveer métricas descriptivas claras y reproducibles.
2. Evaluar la consistencia interna del instrumento.
3. Comparar desempeño relativo entre profesor e institución.
4. Explorar patrones estructurales entre dimensiones.
5. Apoyar procesos de mejora académica con evidencia cuantitativa.

**Importante:**  
El sistema está diseñado como herramienta de análisis técnico y apoyo a la toma de decisiones informadas.  
No constituye un mecanismo automático de evaluación administrativa ni de sanción.

---

## 3. Alcance del Análisis

El sistema realiza los siguientes tipos de análisis:

### 3.1 Nivel Estudiante
- Promedios por dimensión
- Correlaciones entre dimensiones
- Modelado predictivo regularizado

### 3.2 Nivel Profesor
- Promedios agregados
- Comparación contra promedio institucional
- Confiabilidad por dimensión

### 3.3 Nivel Institucional
- Media ponderada por número total de estudiantes
- Intervalos de confianza del 95%
- Confiabilidad global (α estratificada)
- Matrices de correlación institucionales

---

## 4. Supuestos Fundamentales

Para interpretar correctamente los resultados, se deben considerar los siguientes supuestos:

### 4.1 Escala de Medición
Se asume que los ítems están medidos en una escala tipo Likert numérica (por ejemplo, 1 a 5).

### 4.2 Estructura del Instrumento
Todos los archivos deben compartir exactamente la misma estructura de dimensiones e ítems.

### 4.3 Independencia Estadística
Los cálculos descriptivos asumen independencia entre observaciones a nivel estudiante.  
Sin embargo, en la práctica, los estudiantes están agrupados por profesor.  
Este hecho debe considerarse en la interpretación institucional.

### 4.4 Naturaleza Descriptiva
Los resultados son:

- Descriptivos
- Exploratorios
- Predictivos (en el caso del modelo Ridge)

No deben interpretarse como evidencia causal.

---

## 5. Componentes Analíticos Principales

### 5.1 Construcción de Puntajes por Dimensión

Para cada estudiante \( i \) y dimensión \( D_k \):

$$
D_{k,i} = \frac{1}{J_k} \sum_{j=1}^{J_k} X_{kji}
$$

donde:

- \( X_{kji} \) es la respuesta al ítem \( j \) de la dimensión \( k \)
- \( J_k \) es el número de ítems en la dimensión \( k \)

---

### 5.2 Media Institucional

La media institucional se calcula como promedio ponderado por estudiante:

$$
\bar{D}_k^{inst} = \frac{1}{N} \sum_{i=1}^{N} D_{k,i}
$$

donde \( N \) es el total de estudiantes combinados de todos los profesores.

---

### 5.3 Intervalo de Confianza $(95)$%

El intervalo se estima como: 

$$IC_{95}= \bar{D}_k \pm 1.96 \cdot \frac{s_k}{\sqrt{N}}$$

donde:

- $ s_k $ es la desviación estándar de la dimensión $k$
- $ N $ es el número total de estudiantes

Este intervalo permite clasificar el desempeño relativo de un profesor respecto a la institución.

---

### 5.4 Confiabilidad (Cronbach $\alpha$)

Para una dimensión con $k$ ítems:

$$
\alpha = \frac{k}{k-1}
\left(1 - \frac{\sum_{j=1}^{k} \sigma_j^2}{\sigma_T^2}\right)
$$

donde:

- $ \sigma_j^2 $ = varianza del ítem $ j $
- $ \sigma_T^2 $ = varianza del puntaje total de la dimensión

Interpretación típica:

| α | Interpretación |
|---|---------------|
| < 0.60 | Baja consistencia |
| 0.70 | Aceptable |
| 0.80 | Buena |
| ≥ 0.90 | Muy alta (posible redundancia) |

---

### 5.5 Modelo Ridge (Regularización)

Para modelar una dimensión objetivo $ Y $ como función de otras dimensiones $X $:

$$
\hat{\beta} = \arg\min_{\beta}
\left(
\sum_{i=1}^{N} (y_i - X_i\beta)^2
+
\lambda \sum_{j=1}^{p} \beta_j^2
\right)
$$

donde:

- $\lambda $ controla la penalización
- Valores mayores de $\lambda $ reducen la magnitud de los coeficientes
- Se selecciona mediante validación cruzada K-fold

---

## 6. Filosofía del Sistema

InstruMentrics se basa en cinco principios:

1. **Transparencia matemática**
2. **Reproducibilidad**
3. **Interpretabilidad académica**
4. **Separación entre descripción e inferencia**
5. **Uso responsable y contextualizado**

---

## 7. Uso Responsable

El sistema:

- No realiza juicios normativos automáticos.
- No establece causalidad.
- No sustituye procesos colegiados de evaluación.

Debe utilizarse como herramienta técnica de apoyo dentro de un marco institucional claro.

---

## 8. Estructura del Wiki

Este repositorio contiene documentación detallada en las siguientes secciones:

- Guía rápida de uso
- Formato de datos
- Construcción de puntajes
- Comparación institucional
- Confiabilidad
- Correlaciones multinivel
- Modelado Ridge
- Limitaciones y ética
- Glosario técnico

---

# Conclusión

SAPEED constituye una plataforma técnica de análisis psicométrico aplicada a evaluación docente, con un enfoque multinivel y estructural.  

Su correcta interpretación requiere comprender tanto sus fundamentos matemáticos como sus limitaciones metodológicas.

El objetivo central es apoyar la mejora académica mediante evidencia cuantitativa clara, transparente y reproducible.
