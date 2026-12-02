---
description: >-
  Cómo se pronostica cada indicador hasta 2030, cómo se elige el método y qué es
  la alerta anticipada.
---

# Pronóstico de indicadores

En cada corte, la API calcula un pronóstico para cada indicador hasta **diciembre de 2030** y lo guarda. Es estadística explicable, hecha solo con `numpy`, en `api/app/pronostico.py`.

{% hint style="info" %}
Los pronósticos llevan la etiqueta **Pronóstico**. Se ven en el panel de cada indicador, en la vista *Pronóstico por indicador* del simulador y al elegir un mes futuro en el selector de corte.
{% endhint %}

## Los métodos

| Método | Cuándo sirve |
| --- | --- |
| `ultimo` | El último valor se mantiene. La incertidumbre crece con la raíz del horizonte |
| `estacional` | Repite el mismo mes del año anterior (cierres SFC, Black Friday) |
| `holt` | Suavizado exponencial con tendencia amortiguada (Holt, φ = 0,9) |
| `poisson` | Conteos como incidentes o alertas: Poisson con la media de los últimos 12 meses |
| `plan` | No se pronostica: el indicador cambia por escalones cuando cierra una acción del plan. Se sigue con su trayectoria y con el simulador |

## Cómo se elige el método

{% stepper %}
{% step %}
### Prueba en su propia historia

Para cada indicador se mide qué método se equivoca menos a **3 meses**, con origen móvil y **solo con datos hasta el corte**. Nunca se usa el futuro del generador.
{% endstep %}

{% step %}
### Compara con el último valor

El error se mide con **MASE**. Si ningún método le gana a repetir el último valor (MASE ≥ 1), se usa el último valor.
{% endstep %}

{% step %}
### Simula

Con el método elegido se simulan **3000 futuros** con semilla fija. De ahí salen el P10, el P50 y el P90 de cada mes.
{% endstep %}
{% endstepper %}

En la tabla del simulador, **confianza alta** quiere decir MASE menor que 1.

## Alerta anticipada

La **probabilidad de rojo en 3 meses** es la parte de los futuros en que el indicador cae en rojo en algún mes de los próximos tres. Con 50 % o más se resalta.

## Dónde se guarda

| Tabla | Qué guarda |
| --- | --- |
| `pronostico_modelo` | Por corte e indicador: método, MASE, probabilidad de rojo a 3 meses, motivo si no se pronostica, semilla y versión del modelo |
| `pronosticos` | Por corte, indicador y mes (hasta 60 meses): P10, P50, P90, meta y probabilidad de rojo |

{% hint style="warning" %}
Las dos tablas son **inmutables**: un trigger impide modificar o borrar un pronóstico guardado. Así se puede comparar después lo pronosticado con lo que pasó.
{% endhint %}

## Cuándo se calcula

* Al cargar los datos: `python -m app.cli cargar-datos` calcula los pronósticos de los cortes vigentes. Por eso tarda más que antes.
* La misma semilla da siempre el mismo resultado. Las pruebas de `api/tests/test_pronostico.py` lo verifican.
