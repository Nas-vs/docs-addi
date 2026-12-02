---
description: Qué encuentras en cada pestaña del tablero y cómo navegarlo.
---

# Pestañas del tablero

## La barra superior

Siempre visible, arriba de todo:

* **Buscador** de indicadores o responsables.
* **Filtros** por perspectiva del BSC y por tipo de dato (Real, Estimado, Simulado).
* **Exportar:** arma un PDF con las pestañas que elijas (ver [Lectura de las pantallas y exportar](lectura-y-exportar.md)).
* **Franja de estado:** el **selector de corte** (una sola fecha para toda la pantalla: hoy, escenario o un mes hasta dic 2030), la vigencia de los datos y los contadores de indicadores en verde, amarillo y rojo.
* **Modo claro u oscuro:** el botón de sol o luna. Si nunca lo has tocado, el tablero sigue la preferencia de tu sistema; la exportación a PDF siempre sale en claro.
* **Menú del perfil** (tu nombre, a la derecha): **Administración** si eres admin, **Cambiar contraseña** y **Cerrar sesión**.
* **Mis aprobaciones**, si apruebas algún dominio, con el número de cambios que esperan tu decisión.
* Para administradores: los botones **Avanzar un mes** y **Reiniciar**, y el estado de la conexión con n8n.

<figure><img src="../.gitbook/assets/barra-superior.png" alt="Barra superior del tablero con las pestañas, la franja de estado y el selector de corte"><figcaption><p>La pestaña activa se marca con una línea azul debajo</p></figcaption></figure>

{% hint style="info" %}
Al hacer clic en cualquier indicador se abre su **ficha** en un panel lateral: definición, fórmula, responsable, fuente, histórico, meta por año, pronóstico y etiqueta. La dirección de la página cambia (`?ind=…`), así que puedes compartir el enlace directo a esa ficha. Las brechas (área DAMA, pilar de IA, objetivo COBIT, riesgo o acción) tienen su propio panel (`?det=…`).
{% endhint %}

{% hint style="info" %}
Cada pantalla se lee en dos niveles: lo crítico afuera y una tarjeta que despliega el resto. Qué abre de entrada depende de tu perfil. Ver [Lectura de las pantallas y exportar](lectura-y-exportar.md).
{% endhint %}

## Las pestañas

{% tabs %}
{% tab title="General" %}
El **resumen ejecutivo** para el CIO:

* Franja **Para ti** según tu perfil de lectura.
* **Cómo vamos:** madurez global de TI, radar por dominio COBIT y semáforos por perspectiva del BSC.
* **Trayectoria hacia las metas** y resumen de gobierno de datos e IA.
* **Qué requiere una decisión:** alertas con impacto, decisión sugerida, responsable y fecha límite.
* **Lo más importante por tema:** un resumen de Datos, Seguridad, IA, Plan, Riesgos y Operación.
{% endtab %}

{% tab title="Estrategia de TI" %}
* Mapa estratégico del BSC de TI.
* Tabla de indicadores del BSC con metas 2027–2030.
* Diagnóstico situacional del BSC.
* **Plan de acción:** las 46 acciones en línea de tiempo por ruta (BSC, plan de gobierno de IA y propuesta del equipo) y su avance frente al presupuesto.
* **Riesgos:** matriz de riesgo inherente y registro de los 11 riesgos con dueño, proceso COBIT y señal.
* Supuestos del modelo y calendario de eventos.
{% endtab %}

{% tab title="Datos" %}
* **Gobierno de datos:** trayectoria de la DMMA hacia 3,23 y madurez por área DAMA.
* Modelo operativo propuesto y datos críticos.
* **Hoja de ruta DMMA** con el calendario maestro del plan.
* Indicadores de datos (incluidos GD1 a GD6) y reportes a la SFC que cuadran.

<figure><img src="../.gitbook/assets/datos-dmma.png" alt="Trayectoria de la madurez DMMA hacia la meta 3,23"><figcaption><p>Línea base 1,57 (nov 2026) y meta 3,23 en marzo de 2029</p></figcaption></figure>

Fuente de la línea base: [Evaluaciones de datos e IA](../gobierno-de-ti/evaluaciones-datos-ia.md).
{% endtab %}

{% tab title="Seguridad" %}
* Protección de la información (datos sensibles cifrados).
* Incidentes del mes por gravedad y tiempos de respuesta.
* Certificaciones (ISO 27001, PCI DSS) y respaldo formal de la seguridad.
* Solicitudes de titulares atendidas a tiempo (Ley 1581).
{% endtab %}

{% tab title="IA" %}
Organizada con las funciones del **NIST AI RMF 1.0**:

* **Gobernar:** trayectoria de la gobernanza de IA, implementación por pilar, mitigación de la evaluación de impacto del scoring (AIA) y qué acciones del [plan de gobierno de IA](../gobierno-de-ti/plan-gobierno-ia.md) la suben.
* **Mapear:** modelos de IA en uso (scoring de crédito, antifraude y biometría, asistente LLM) y si **pueden salir a producción**.
* **Medir:** aprobación entre grupos (regla de los cuatro quintos), cambio en los datos del modelo de crédito (PSI) y equidad por segmento sustituto.
* **Gestionar:** decisiones impugnadas y revisadas por una persona.
{% endtab %}

{% tab title="Operación" %}
* Disponibilidad de la plataforma y continuidad.
* Entrega de software: despliegues, cambios fallidos y tiempo de la idea a producción.
* Costo de nube y TI frente al presupuesto.
* Equipo de TI.
{% endtab %}

{% tab title="COBIT" %}
* Mapa de los **40 objetivos** con su nivel y la brecha por dominio.
* **Dónde poner la atención:** importancia contra desempeño y objetivos en alerta.
* Calidad de la evidencia: cobertura \[V]/\[I]/\[NV] y formales frente a auditados.
* Autoevaluación por sección y madurez proyectada 2026–2030.
* **Cola de cambios propuestos** e **historial de cambios de nivel**.
* Cómo funciona el flujo y quién aprueba cada dominio.

Al hacer clic en un objetivo se ve su detalle: indicadores, acciones del plan y riesgos ligados.

<figure><img src="../.gitbook/assets/cobit-mapa.png" alt="Mapa de los 40 objetivos COBIT coloreados por nivel de capacidad"><figcaption><p>Color = nivel de capacidad; letras = evidencia [V], [I] o [NV]</p></figcaption></figure>
{% endtab %}

{% tab title="Simulador" %}
* **¿Llegamos a la meta?** Madurez de datos (DMMA), capacidad COBIT y gobernanza de IA (ISO 42001) con miles de futuros del plan.
* Abanico de futuros, probabilidad de llegar a la meta y prueba de estrés.
* Pronóstico de cada indicador hasta 2030 con su probabilidad de rojo en 3 meses.

Ver [Simulador de metas](simulador.md).
{% endtab %}
{% endtabs %}

## Pestañas según tu rol

| Pestaña                                                                | Lector | Aprobador |             Admin            |
| ---------------------------------------------------------------------- | :----: | :-------: | :--------------------------: |
| General, Estrategia, Datos, Seguridad, IA, Operación, COBIT, Simulador |    ✅   |     ✅     |               ✅              |
| Mis aprobaciones                                                       |    —   |     ✅     | Solo si también es aprobador |
| Administración (desde el menú del perfil)                              |    —   |     —     |               ✅              |
| Cuenta (cambiar contraseña, desde el menú del perfil)                  |    ✅   |     ✅     |               ✅              |
