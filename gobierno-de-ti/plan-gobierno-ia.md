---
description: >-
  El plan de gobierno de IA del scoring (GIA-01 a GIA-16): qué acciones tiene,
  qué preguntas de la evaluación sube cada una y cómo se mide su efecto.
---

# Plan de gobierno de IA del scoring

El plan sale del documento **"Proyecto gobierno de IA del sistema de scoring de Addi"** (V1.0, 29-nov-2026, sección 9.2). Tiene 15 acciones en 3 fases de 18 meses, con el mes 0 en enero de 2027, y **reemplaza a S-06** de la BD del BSC.

{% hint style="info" %}
Las acciones se codifican **GIA-xx** porque **IA-01 a IA-29** ya son las preguntas de la [evaluación de gobernanza de IA](evaluaciones-datos-ia.md).
{% endhint %}

## Las acciones

| Fase                  | Acciones                                                                                                                                                                                                                                                              | Fechas         |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| 1. Bases              | GIA-01 instancia de gobierno y política · GIA-02 ficha del modelo · GIA-03 registro de decisiones auditable · GIA-04 línea base de equidad (Fairlearn)                                                                                                                | ene – abr 2027 |
| 2. Controles          | GIA-05 explicación con SHAP · GIA-06 supervisión humana e impugnación · GIA-07 control de cambios · GIA-08 monitoreo de deriva (PSI) · GIA-09 sesgo de selección · GIA-10 evaluación de impacto en privacidad · GIA-11 incidentes de IA · GIA-12 capacitación por rol | may – dic 2027 |
| 3. Operar y verificar | GIA-13 operar los controles con evidencia · GIA-14 repetir la evaluación de impacto algorítmico · GIA-15 auditoría interna y revisión por la dirección                                                                                                                | ene – jun 2028 |
| Propuesta del equipo  | **GIA-16** aviso de decisión automatizada en la app, WhatsApp y el punto de venta (sección 5.2 del documento)                                                                                                                                                         | may – dic 2027 |

* El dueño del scoring es el **Chief Risk Officer**, que preside la instancia de gobierno. En la demo es `cro@addi.demo`.
* El **líder de Machine Learning** tiene 7 de las 15 acciones. Es el riesgo R9, y su respaldo se incluyó en N-01. El simulador permite probar qué pasa si esa persona se atrasa 4 meses.

## Qué sube cada acción

Cada acción sube **un escalón** (0 → 25 → 50 → 100 %) las preguntas que cubre, en la evaluación trimestral en que ya terminó.

| Acción             | Preguntas   |
| ------------------ | ----------- |
| GIA-01             | 2, 5, 9, 21 |
| GIA-02             | 6, 22       |
| GIA-03             | 26          |
| GIA-04             | 3           |
| GIA-05             | 23, 25      |
| GIA-08             | 19, 20      |
| GIA-10             | 7           |
| GIA-11             | 4           |
| GIA-14             | 1, 18       |
| GIA-16 (propuesta) | 24          |
| S-07               | 8, 12       |

{% hint style="warning" %}
**Por confirmar:** la asignación de preguntas es una propuesta del equipo. Hay que revisarla con quien llenó la evaluación de 29 preguntas.
{% endhint %}

## Resultado esperado

| Momento                                   | Evaluación         | Franja          |
| ----------------------------------------- | ------------------ | --------------- |
| Línea base (nov 2026)                     | 37,1 % (1,85 de 5) | Básico          |
| Con la fase 1 (jun 2027)                  | Pasa el 41 %       | Intermedio      |
| Plan completo con GIA-16 (desde jun 2028) | 61,2 % (3,06 de 5) | Avanzado        |
| Plan completo sin GIA-16                  | ≈ 60 %             | Intermedio alto |

La meta del BSC es **Intermedio en septiembre de 2028**. Avanzado se alcanza por poco y depende de que se apruebe GIA-16.

## Mitigación de la evaluación de impacto (indicador AIA)

* **Qué mide:** qué tanto mitigan los controles el impacto del scoring sobre las personas.
* **Línea base:** 19 de 75 = **25 %**, con el cuestionario de evaluación de impacto algorítmico del Gobierno de Canadá (nov 2026).
* **Cuándo cambia:** solo cuando la instancia repite la evaluación (GIA-14, jun 2028). Entonces sube en proporción a las acciones GIA-01 a GIA-15 terminadas, hasta un máximo de 85 %.
* **Meta:** 80 % desde 2028. Sobre 80 %, la herramienta resta 15 % al impacto y el scoring baja de nivel III a II.

## Dónde se ve

* **Pestaña IA → Gobernar:** trayectoria de la evaluación, pilares, indicador AIA y las acciones que la suben.
* **Simulador → IA · ISO 42001:** abanico de futuros, tabla de acciones con sus preguntas y prueba de estrés. Ver [Simulador de metas](../uso-del-tablero/simulador.md).
* **General → Para ti**, con el perfil CRO.

En el código, las acciones están en `generador/catalogo.py` (`ACCIONES_IA`), y la asignación de preguntas en `IA_ACCION`.
