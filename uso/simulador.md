---
description: >-
  Cómo leer el simulador de metas: las tres vistas, el abanico de futuros, los
  indicadores y la prueba de estrés.
---

# Simulador de metas

El simulador responde una pregunta: **¿llegamos a la meta con el plan que tenemos?** No da un solo número. Corre miles de futuros posibles del plan de acción y muestra qué tan probable es llegar.

{% hint style="info" %}
Todo lo que muestra el simulador lleva la etiqueta **Simulado**. Son proyecciones del plan, no datos de Addi.
{% endhint %}

## Las tres vistas

{% tabs %}
{% tab title="Datos · DMMA" %}
Madurez de gestión de datos con la matriz **DAMA-DMBOK2** (44 criterios en 11 áreas).

* Línea base: **1,57** (nivel 2, Repetible) en la evaluación del 28 de noviembre de 2026.
* Meta: **3,23** en **marzo de 2029**.
* Un criterio sube a su objetivo en la evaluación trimestral que sigue al cierre de la acción del plan que lo cubre.
{% endtab %}

{% tab title="COBIT 2019" %}
Promedio de capacidad de los procesos COBIT evaluados.

* Meta: **2,92** en **diciembre de 2030**.
* Un proceso sube un nivel por cada acción ligada que se cierra, sin pasar de su nivel objetivo.
{% endtab %}

{% tab title="Pronóstico por indicador" %}
Proyección de cada indicador de una pestaña (Estrategia, Datos, Seguridad, IA u Operación) hasta diciembre de 2030.

* La tabla muestra el valor de hoy, el valor esperado al final con su rango, la **probabilidad de quedar en rojo en 3 meses** y el método usado.
* Si la probabilidad de rojo es de 50 % o más, se resalta.
* Al hacer clic en un indicador se ve su abanico con la historia real.
* Los indicadores que dependen del plan o de una evaluación no se pronostican y aparecen aparte con el motivo.

Cómo se calcula: [Pronóstico de indicadores](../gobierno-ti/pronostico.md).
{% endtab %}
{% endtabs %}

## Leer el resultado

{% stepper %}
{% step %}
### Elige la fecha de lectura

El selector de mes y año dice en qué momento quieres leer el resultado. Por defecto es la fecha de la meta.
{% endstep %}

{% step %}
### Lee la frase

Resume la respuesta, por ejemplo: *"En mar 2029, la madurez de datos llega a 3,23 y alcanza la meta 3,23 en 10 de cada 10 futuros simulados."*
{% endstep %}

{% step %}
### Revisa los tres indicadores

| Indicador | Qué dice |
| --- | --- |
| **Valor más probable** | La mediana de los futuros en esa fecha. Debajo, el rango donde caen 8 de cada 10 futuros |
| **Probabilidad de llegar a la meta** | Qué parte de los futuros alcanza la meta en la fecha en que se mide |
| **Probabilidad de nivel 3 (o promedio 2,5)** | Qué parte de los futuros pasa el umbral de "Definido". Debajo, el techo del plan si todo termina a tiempo |
{% endstep %}
{% endstepper %}

## El abanico

La gráfica principal muestra todos los futuros a la vez:

| Elemento | Qué es |
| --- | --- |
| **Línea azul** | Valor más probable (P50) mes a mes |
| **Banda sombreada** | Donde caen 8 de cada 10 futuros (de P10 a P90). Entre más ancha, más incertidumbre |
| **Línea verde discontinua** | La meta y la fecha en que se mide |
| **Línea ámbar punteada** | El umbral del nivel 3, Definido (2,5) |
| **Escalones verdes punteados** | Solo en DMMA: la *meta escalonada #19*, es decir, la trayectoria comprometida del indicador 19 por fecha |
| **Línea vertical** | La fecha de lectura que elegiste |

## Prueba de estrés

Los supuestos vienen calibrados con `plan_seguimiento`. Se mueven **solo** para ver qué pasa si el plan no se cumple.

| Supuesto | Por defecto | Qué cambia |
| --- | --- | --- |
| Probabilidad de que cada acción termine | 100 % | Con menos, algunas acciones nunca cierran en ciertos futuros |
| Variabilidad de los retrasos (σ) | 0,028 | El desvío entre el avance real y el planeado. Más alto, más atrasos |
| Incluir las acciones nuevas de la propuesta | Sí | Sin ellas la meta no es alcanzable |

Cuando cambias un supuesto, aparece *(prueba de estrés activa)* y el botón **Volver a los supuestos calibrados**.

La tabla **Qué acciones ponen en riesgo la meta** ordena las acciones por **pérdida esperada**: los puntos del índice que se pierden en promedio en la fecha elegida porque esa acción se atrasa o no termina. Al hacer clic se abre la acción.

{% hint style="warning" %}
Ejemplo con DMMA, 70 % de acciones terminadas y σ 0,25: la probabilidad de llegar a 3,23 en marzo de 2029 baja a 0,4 %. Las acciones que más restan son S-05 (plataforma común de datos, −0,342) y G-02 (Golden Record de cliente y comercio, −0,096).
{% endhint %}

## Por qué siempre da lo mismo

* El simulador usa una **semilla fija** (se muestra arriba a la derecha). Con los mismos supuestos, el resultado es idéntico en cualquier equipo.
* Los insumos vienen de `GET /simulador`. El cálculo (Monte Carlo) **corre en el navegador**, así que mover un supuesto no carga el servidor.
