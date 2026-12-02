---
description: Un recorrido de 5 minutos por lo que hace el tablero, ideal para una demo.
---

# Recorrido rápido

Este recorrido sirve como guion para una presentación. Necesitas un usuario **administrador** y uno **aprobador** (ver [Desplegar y crear usuarios](../despliegue/desplegar.md)).

{% stepper %}
{% step %}
### Resumen ejecutivo (pestaña General)

Muestra la **madurez global de 2,16** (promedio del Diagnóstico de Control, escala 0 a 5), el radar por dominio COBIT, los semáforos por perspectiva del BSC y las **alertas que requieren decisión**, cada una con responsable y fecha límite.

La franja superior indica los dos cortes (operativo y del plan), la vigencia y cuántos indicadores hay en verde, amarillo y rojo.

<figure><img src="../.gitbook/assets/general.png" alt="Pestaña General del tablero con la franja Para ti, Cómo vamos y las alertas"><figcaption><p>Resumen ejecutivo: lo crítico afuera y el detalle en «Ver a profundidad»</p></figcaption></figure>
{% endstep %}

{% step %}
### Estrategia de TI

El mapa estratégico del BSC, la tabla de indicadores con sus metas 2027–2030, el plan de **46 acciones** en línea de tiempo (21 de la BD del BSC, 15 del plan de gobierno de IA y 10 propuestas por el equipo) y los **11 riesgos** (R1 a R11) antes y después de controles.
{% endstep %}

{% step %}
### COBIT

El mapa de los **40 objetivos** por dominio y nivel. Haz clic en **BAI08**: está en nivel 1 y casi no tiene acciones en el plan. Esa es una brecha que el tablero hace visible.
{% endstep %}

{% step %}
### Simulador

En **Simulador → Datos · DMMA** se ve si se llega a la meta 3,23 de marzo de 2029. Pasa a **IA · ISO 42001** y activa la prueba de estrés *"El líder de Machine Learning se atrasa 4 meses"*: muestra cómo depende el gobierno de IA de una sola persona.
{% endstep %}

{% step %}
### Avanzar el reloj

Como administrador, pulsa **Avanzar un mes** varias veces. Cambian los semáforos, aparecen alertas y el flujo propone subir o bajar niveles. A los aprobadores les llega un correo por dominio con los botones **Aprobar** y **Rechazar**.
{% endstep %}

{% step %}
### Decidir

Abre un botón del correo: el tablero pide iniciar sesión. Entra con el aprobador de ese dominio y confirma. Si lo intenta otra persona, la API no la deja decidir.
{% endstep %}

{% step %}
### Reiniciar

**Reiniciar** vuelve al corte inicial. Los niveles aprobados quedan en el histórico de la corrida anterior; nada se borra.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Para la demo puedes cambiar a **modo oscuro** con el botón de luna de la barra superior; la preferencia queda guardada en el navegador.
{% endhint %}

{% hint style="info" %}
**Qué decir en la presentación:** en la demo el corte es **mensual** para que se vean cambios rápido; en producción sería **trimestral**. Las mediciones son simuladas y no son datos de Addi.
{% endhint %}
