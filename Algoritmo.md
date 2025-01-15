# Algoritmo de Priorización de Perfiles

## Filosofía

Nuestro objetivo principal es **acercar a las personas**. Por ello, hemos desarrollado un algoritmo que prioriza la **cercanía entre usuarios** y la **actividad en la aplicación**, asegurando que los perfiles mostrados sean relevantes y activos.

Nuestros pilares son:  
1. **Distancia entre usuarios**  
2. **Uso de la app**  

Además, el **primer filtro aplicado** siempre serán las **preferencias sexuales del usuario**.

---

## Distancia

Hemos desarrollado un algoritmo que asigna una puntuación basada en la distancia entre dos usuarios. Las puntuaciones están definidas según la siguiente tabla:

| **Distancia (km)** | **Puntuación** |
|---------------------|----------------|
| 0 - 10              | 10000           |
| 10 - 20             | 7500            |
| 20 - 50            | 5000            |
| 50 - 1000            | 2500            |
| 100+                | 1000            |



---

## Uso de la App

Para cuantificar la actividad de los usuarios, hemos diseñado un sistema de puntuación basado en las interacciones:  
- **Like:** +100 puntos  
- **Dislike:** +200 puntos  

Este enfoque incentiva un **uso responsable** de la aplicación, premiando a aquellos usuarios que seleccionan cuidadosamente a quién quieren conocer.

---

## Cálculo de la Puntuación Final

Dado que la distancia es el factor más importante para nosotros, la fórmula para calcular la puntuación final pondera ambos pilares, asignando un **60% de peso a la distancia** y un **40% al uso de la app**:

Puntuación Final = (0.6 × Puntuación Distancia) + (0.4 × Puntuación Actividad)

Los perfiles se ordenan de mayor a menor según esta puntuación final, mostrando primero aquellos más cercanos y activos.

---

Esperamos que este sistema fomente conexiones relevantes y que nuestros usuarios disfruten de una experiencia significativa en la aplicación.