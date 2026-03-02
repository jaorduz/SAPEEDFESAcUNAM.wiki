# ❓ SAPEED — Preguntas Frecuentes (FAQ.md)

## 1. ¿SAPEED evalúa automáticamente a los profesores?

No.

SAPEED es una herramienta de análisis estadístico descriptivo.  
No toma decisiones administrativas ni reemplaza procesos colegiados de evaluación.

---

## 2. ¿Un resultado “Above Institutional (Significant)” significa que el profesor es mejor?

No necesariamente.

Significa que, en esa dimensión específica, la media del profesor se encuentra fuera del intervalo de confianza institucional estimado.

No implica superioridad pedagógica absoluta ni causalidad.

---

## 3. ¿Un resultado “Below Institutional (Significant)” implica bajo desempeño?

No automáticamente.

Debe considerarse:

- Tamaño de muestra
- Tipo de curso
- Contexto disciplinar
- Modalidad de enseñanza
- Otros indicadores cualitativos

---

## 4. ¿Qué significa que una dimensión tenga α bajo?

Un α bajo indica menor consistencia interna entre los ítems de esa dimensión.

No implica que el profesor tenga bajo desempeño.  
Puede reflejar:

- Ítems heterogéneos
- Pocos ítems
- Tamaño de muestra pequeño

---

## 5. ¿Un α alto significa que el instrumento es perfecto?

No.

α mide consistencia interna, no validez.

Un valor muy alto (>0.95) puede indicar redundancia de ítems.

---

## 6. ¿Por qué el promedio institucional da más peso a profesores con más estudiantes?

Porque el promedio institucional se calcula a nivel estudiante.

Esto garantiza que cada estudiante tenga el mismo peso en la media global.

---

## 7. ¿Por qué puede cambiar la clasificación si se agregan más profesores?

El benchmark institucional depende del conjunto completo de datos cargados.

Si cambian los datos, cambia el promedio institucional y su intervalo.

---

## 8. ¿El modelo Ridge indica causalidad?

No.

El modelo Ridge identifica asociaciones predictivas regularizadas entre dimensiones.

No establece relaciones causa-efecto.

---

## 9. ¿Por qué los coeficientes pueden cambiar al modificar λ?

Porque λ controla el nivel de regularización.

Mayor λ → mayor penalización → coeficientes más pequeños y estables.

---

## 10. ¿Por qué se utiliza Pearson en correlaciones si la escala es Likert?

En práctica psicométrica aplicada, la escala Likert se trata frecuentemente como aproximación continua.

Sin embargo:

- La correlación no implica causalidad.
- Es una medida descriptiva de asociación.

---

## 11. ¿Qué ocurre si un profesor tiene pocos estudiantes?

Con muestras pequeñas:

- Las medias pueden ser inestables.
- α puede fluctuar.
- Correlaciones pueden ser poco confiables.

Se recomienda interpretar con cautela cuando N es bajo.

---

## 12. ¿SAPEED corrige por estructura jerárquica (estudiantes anidados en profesores)?

No en esta versión.

Los análisis son descriptivos y no implementan modelos multinivel explícitos.

---

## 13. ¿El sistema almacena los datos?

No.

SAPEED procesa los datos cargados durante la sesión.  
No almacena información permanente.

---

## 14. ¿Puede usarse SAPEED para decisiones disciplinarias?

No se recomienda.

El sistema debe utilizarse como herramienta complementaria dentro de un marco institucional colegiado.

---

## 15. ¿Qué diferencia hay entre correlación y regresión?

Correlación:
- Mide asociación bidireccional.

Regresión:
- Modela una variable como función de otras.
- En SAPEED, se usa Ridge Regression con regularización.

---

## 16. ¿Por qué dos profesores con medias similares pueden tener clasificaciones distintas?

Porque la clasificación depende del intervalo de confianza institucional, no solo del valor absoluto.

---

## 17. ¿SAPEED valida estructuralmente el instrumento?

No.

El sistema realiza análisis exploratorios descriptivos.

No sustituye análisis factorial confirmatorio ni validación formal del instrumento.

---

## 18. ¿Puede el sistema detectar sesgos de respuesta?

No directamente.

El sistema no implementa análisis de sesgo de deseabilidad social ni detección de patrones atípicos.

---

## 19. ¿Qué significa que las dimensiones estén altamente correlacionadas?

Puede indicar:

- Constructos relacionados
- Posible solapamiento conceptual
- Influencia de un factor común

No implica redundancia automática.

---

## 20. ¿Qué es lo más importante al interpretar SAPEED?

Interpretar resultados:

✔ En conjunto  
✔ Con contexto institucional  
✔ Considerando tamaño de muestra  
✔ Integrando análisis cualitativo  

---

# Conclusión

Las métricas de SAPEED proporcionan evidencia cuantitativa estructurada.

Su correcta interpretación requiere contexto, prudencia metodológica y análisis colegiado.