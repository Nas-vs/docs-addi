---
description: >-
  Las dos evaluaciones formales de gobierno de datos (DMMA) y de IA que dan la
  línea base y las metas de las pestañas Datos e IA.
---

# Evaluaciones de datos e IA

Las pestañas **Datos** e **IA** y el simulador DMMA parten de dos evaluaciones formales. Sus archivos originales quedan en `datos/` como evidencia.

| Evaluación | Archivo | Fecha | Qué mide |
| --- | --- | --- | --- |
| Madurez de datos DMMA | `Matriz_Evaluacion_Madurez_DMMA_DMBOK2.xlsx` | 28-nov-2026 | 44 criterios en 11 áreas DAMA-DMBOK2, con nivel actual, objetivo y hoja de ruta de 14 iniciativas |
| Gobernanza de IA | `Evaluacion_Gobernanza_IA_Addi.pdf` | 29-nov-2026 | 29 preguntas con valor 0, 25, 50 o 100 % |

## Madurez de datos (DMMA)

* **Resultado:** 1,57, nivel 2 (Repetible). **Meta:** 3,23 en marzo de 2029. Es el indicador **#19**.
* **Las 11 áreas:** Gobierno de Datos, Arquitectura, Modelamiento y Diseño, Almacenamiento y Operaciones, Datos Maestros y de Referencia, Integración e Interoperabilidad, Bodegas de Datos y BI, Documentos y Contenidos, Seguridad de Datos, Metadatos y Calidad de Datos.
* **Cómo sube:** cada iniciativa de la hoja de ruta DMMA está ligada a una acción del plan (por ejemplo, DG-01 → S-04 y MDM-02 → G-02). Cuando la acción cierra, sus criterios suben a su objetivo en la evaluación trimestral siguiente.
* **Criterios sin iniciativa:** los que tienen brecha y ninguna iniciativa los cubre quedan a cargo de la acción de métricas **G-01**.
* **Indicadores nuevos de la propuesta Nexus (GD1 a GD6):** cubren criterios concretos de la DMMA, como dueño de activos críticos, linaje, duplicados en el maestro, estándar de esquemas, contratos de datos y finalidad declarada (Ley 1581). Se empiezan a medir en 2027.

## Gobernanza de IA

Las preguntas se agrupan en cinco pilares:

| Pilar | Preguntas |
| --- | --- |
| Gestión de IA · ISO 42001 | 1, 2, 5, 6, 9, 17, 18, 19, 21, 22 |
| Ciberseguridad · ISO 27090/27091 | 7, 8, 10 a 16 |
| IA explicable · ISO 23894 | 3, 20, 23, 25, 26 |
| Regulación UE · AI Act | 4, 24 |
| Marco nacional · CONPES 4144 | 27, 28, 29 |

* Lo que sube la evaluación es el [plan de gobierno de IA del scoring](plan-gobierno-ia.md) (GIA-01 a GIA-16, que reemplaza a S-06) y S-07. Cada acción sube sus preguntas **un escalón** (0 → 25 → 50 → 100 %).
* El puntaje global del informe dice 38,3 % y 38,8 %, y habla de 30 preguntas. La tabla del mismo informe trae 29 preguntas y su promedio es **37,07 %**. El tablero usa ese 37,07 % (1,85 de 5).
* La pestaña IA organiza sus indicadores con las funciones del **NIST AI RMF 1.0**: Gobernar, Mapear, Medir y Gestionar.

{% hint style="warning" %}
**Por confirmar con el equipo:** la agrupación por pilar es aproximada (el informe solo trae la gráfica por pilar y no la reproduce exacta), las preguntas que sube cada acción GIA son un supuesto, y las equivalencias entre los códigos PETI y las acciones del plan (IT00x ↔ S-xx) están pendientes.
{% endhint %}

## Dónde vive en el código

| Pieza | Ubicación |
| --- | --- |
| Extracción de las fuentes | `generador/extraer_evaluaciones.py` → `generador/evaluaciones.json` |
| Vínculos con el plan | `generador/catalogo.py` (`DMMA_ACCION`, `DMMA_HUERFANOS`, `ACCIONES_IA`, `IA_ACCION`, `IA_PILARES`, `NIST`) |
| Tablas | `evaluaciones` (cada criterio o pregunta), `criterio_iniciativa` (criterio → acción del plan), `metas_trayectoria` (meta de un indicador desde una fecha) |

Igual que con los diagnósticos COBIT, el generador solo lee el JSON. Así la CI no necesita `openpyxl` ni `pdftotext`.
