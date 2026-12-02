---
description: >-
  Cómo está organizada cada pantalla, qué se abre según tu perfil, cómo elegir
  la fecha del tablero y cómo exportar a PDF.
---

# Lectura de las pantallas y exportar

## Lectura en dos niveles

Todas las pestañas siguen el mismo patrón:

* **Afuera, lo crítico:** de 2 a 4 cosas que requieren atención, con su forma de semáforo (● ▲ ■).
* **Al lado, la tarjeta de profundidad:** se despliega para ver todo lo demás del bloque (tablas, gráficas, detalle).

Lo que abres o cierras se recuerda en tu navegador, por separado para cada perfil.

<figure><img src="../.gitbook/assets/profundidad.png" alt="Bloque con lo crítico a la izquierda y la tarjeta Ver a profundidad desplegada"><figcaption><p>«Ver a profundidad» despliega el resto del bloque; «Abrir todo» y «Cerrar todo» actúan sobre la pestaña completa</p></figcaption></figure>

{% hint style="info" %}
Para compartir una vista con bloques ya abiertos, agrega `?abrir=` a la dirección con los ids separados por coma. Por ejemplo, `?abrir=general.resumen,estrategia.mapa`.
{% endhint %}

## Perfiles de lectura

Todos ven **la misma información**. El perfil solo decide qué bloques abren de entrada y qué muestra la franja **Para ti** de la pestaña General. Sale de tus roles y de los dominios que apruebas.

| Perfil                              | Para quién      | En qué se enfoca                                                                                                                                                                                                    |
| ----------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CTO · EDM                           | Titular de EDM  | Decisiones pendientes, riesgos fuera del apetito y madurez global                                                                                                                                                   |
| Chief Risk Officer · gobierno de IA | `cro@addi.demo` | Scoring y su instancia de gobierno: equidad, explicación, deriva e incidentes de IA. Su franja **Para ti** muestra indicadores de IA en rojo, alertas anticipadas, acciones GIA terminadas y el nivel de gobernanza |
| Riesgo de tecnología · APO          | Titular de APO  | Estrategia, riesgos, seguridad y gestión de datos                                                                                                                                                                   |
| Producto · BAI                      | Titular de BAI  | Avance del plan, proyectos y gestión del cambio                                                                                                                                                                     |
| Operaciones · DSS                   | Titular de DSS  | Operación, incidentes, continuidad y seguridad operativa                                                                                                                                                            |
| Cumplimiento · MEA                  | Titular de MEA  | Ley 1581, SFC y verificación de la política de IA                                                                                                                                                                   |
| Lector · jurado                     | Lector          | Recorrido completo: BSC → COBIT → plan                                                                                                                                                                              |
| Administración                      | Admin           | Reloj simulado y automatización                                                                                                                                                                                     |

## Paneles de detalle

Se abren a la derecha sin salir de la pestaña. La dirección cambia, así que el enlace se puede compartir.

| Panel     | Dirección          | Qué muestra                                                                                                      |
| --------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Indicador | `?ind=<id>`        | Definición, fórmula, responsable, fuente, histórico, meta por año, pronóstico y etiqueta                         |
| Brecha    | `?det=<tipo>:<id>` | Un área DAMA, un pilar de IA, un objetivo COBIT, un riesgo o una acción del plan: qué la mueve y qué la sustenta |

## Una sola fecha para toda la pantalla

En la franja de estado, debajo de las pestañas, está el **selector de corte**. Toda la pantalla queda en esa fecha: indicadores, plan, alertas y pronósticos.

| Opción        | Qué muestra                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------- |
| **Hoy**       | El corte operativo (nov 2026)                                                                |
| **Escenario** | El corte del plan (jun 2028)                                                                 |
| **Un mes**    | Cualquier mes entre hoy y diciembre de 2030. Los meses futuros se muestran con su pronóstico |

La fecha viaja en la dirección como `?vista=hoy`, `?vista=escenario` o `?vista=AAAA-MM`.

{% hint style="warning" %}
Antes de la fecha de compromiso de un indicador, su valor es la **línea base**: no sale en verde por cumplir una meta que todavía no existe.
{% endhint %}

## Exportar a PDF

{% stepper %}
{% step %}
### Abre el diálogo

Pulsa **Exportar** en la barra superior.
{% endstep %}

{% step %}
### Elige qué exportar

* **Pestañas:** una, varias o todas (también _Solo General_).
* **Nivel:** _resumen_ (solo lo crítico) o _completo_ (todo abierto).
* **Fecha:** hoy, escenario o un mes.
{% endstep %}

{% step %}
### Imprime

Se abre una página de impresión con las pestañas una tras otra, siempre en modo claro aunque estés usando el oscuro. Usa **Guardar como PDF** del navegador.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/exportar.png" alt="Diálogo de Exportar con la selección de pestañas, nivel y fecha"><figcaption></figcaption></figure>

El resultado **no depende** de qué tarjetas tengas abiertas en pantalla. La página también se puede abrir directo:

```
/exportar?p=general,datos&nivel=completo&vista=escenario
```
