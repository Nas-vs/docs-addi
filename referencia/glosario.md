---
description: Términos de gobierno de TI y de infraestructura usados en esta documentación.
---

# Glosario

## Gobierno de TI

| Término | Significado |
| --- | --- |
| **COBIT 2019** | Marco de ISACA para el gobierno y la gestión de la TI empresarial. Organiza 40 objetivos en 5 dominios |
| **Dominio** | Grupo de objetivos COBIT: EDM, APO, BAI, DSS y MEA |
| **Objetivo COBIT** | Proceso de gobierno o gestión, por ejemplo APO13 (Seguridad) o BAI08 (Conocimiento) |
| **Nivel de capacidad** | Madurez de un proceso de 0 (incompleto) a 5 (optimizado) |
| **BSC** | *Balanced Scorecard*: indicadores en cuatro perspectivas (Financiera, Cliente, Procesos internos, Aprendizaje y crecimiento) |
| **Corte** | Fecha en la que se toman las mediciones y se recalcula el tablero |
| **Meta a la fecha** | Meta interpolada entre dos metas anuales según el mes del corte |
| **Propuesta** | Cambio de nivel sugerido por el flujo, pendiente de que una persona lo apruebe |
| **Titular / Suplente** | Persona que aprueba los cambios de un dominio / quien la reemplaza si no responde |
| **Escalar** | Habilitar al suplente cuando una propuesta lleva varios cortes sin respuesta |
| **Caducada** | Propuesta que ya no aplica porque el nivel vigente cambió |
| **Corrida** | Una ejecución de la demo desde el corte inicial. Reiniciar abre una nueva |
| **[V] / [I] / [NV]** | Evidencia verificada / inferida / no verificable |
| **RTO / RPO** | Tiempo máximo para recuperar un servicio / pérdida máxima de datos aceptable |
| **SFC** | Superintendencia Financiera de Colombia |
| **DMMA / DAMA-DMBOK2** | Evaluación de madurez de gestión de datos según el marco DAMA. 44 criterios en 11 áreas |
| **NIST AI RMF** | Marco de gestión de riesgos de IA del NIST: Gobernar, Mapear, Medir y Gestionar |
| **Corte operativo / escenario** | La fecha de hoy de la demo (nov 2026) / la fecha del plan que se presenta (jun 2028) |
| **Vista** | La única fecha en que se lee toda la pantalla: hoy, escenario o un mes hasta dic 2030 |
| **Perfil de lectura** | Lo que abre de entrada cada persona según su rol y dominio. La información es la misma para todos |
| **Meta escalonada** | Meta que cambia por fechas (tabla `metas_trayectoria`), como la #19 de la DMMA |
| **Monte Carlo** | Simular muchos futuros posibles al azar, con semilla fija, para estimar probabilidades |
| **P10 / P50 / P90** | Valores bajo los que cae el 10 %, el 50 % (más probable) y el 90 % de los futuros. La banda P10–P90 contiene 8 de cada 10 |
| **Prueba de estrés** | Cambiar los supuestos del plan para ver qué pasa si las acciones no terminan o se atrasan |
| **Pérdida esperada** | Puntos del índice que se pierden en promedio porque una acción se atrasa o no termina |
| **GIA-01 a GIA-16** | Acciones del plan de gobierno de IA del scoring (documento V1.0). GIA-16 es una propuesta del equipo |
| **AIA** | Mitigación de la evaluación de impacto algorítmico del scoring (cuestionario del Gobierno de Canadá) |
| **ISO 42001** | Norma de sistema de gestión de IA. Da nombre al modo IA del simulador |
| **CRO** | Chief Risk Officer: dueño del scoring y presidente de su instancia de gobierno |
| **MASE** | Error de un pronóstico comparado con repetir el último valor. Menor que 1: el método sirve |
| **Probabilidad de rojo en 3 meses** | Parte de los futuros en que el indicador cae en rojo en algún mes de los próximos tres (alerta anticipada) |

## Infraestructura

| Término | Significado |
| --- | --- |
| **EC2** | Servidor virtual de AWS |
| **Elastic IP** | IP pública fija de AWS que no cambia al reiniciar la instancia |
| **Security group** | Firewall de AWS que define qué puertos están abiertos |
| **Swap** | Espacio en disco que se usa como memoria cuando se acaba la RAM |
| **Docker Compose** | Herramienta que arranca varios contenedores con un solo archivo |
| **GHCR** | GitHub Container Registry: donde se guardan las imágenes construidas |
| **GitHub Actions** | Automatización de GitHub que corre la CI y el despliegue |
| **CI** | Integración continua: pruebas automáticas en cada cambio |
| **Caddy** | Servidor web que saca y renueva solo los certificados HTTPS |
| **DuckDNS** | Servicio gratuito de subdominios dinámicos |
| **Túnel SSH** | Conexión cifrada que lleva un puerto del servidor a tu computador |
| **SMTP** | Protocolo para enviar correos |
| **Brevo** | Servicio de envío de correos con SMTP gratuito |
| **n8n** | Herramienta de automatización de flujos |
| **CSRF** | Ataque que aprovecha una sesión abierta; se previene con un token adicional |
| **Idempotente** | Que repetir la operación no cambia el resultado más de una vez |
