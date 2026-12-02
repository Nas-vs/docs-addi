---
description: Las reglas que no se rompen y por qué el sistema se construyó así.
---

# Decisiones de diseño

## Reglas que no se rompen

1. **No se compila nada en el servidor.** GitHub Actions construye las imágenes; la instancia solo descarga y arranca.
2. **Swap de 2 GB y límite de memoria por contenedor.**
3. **Un solo PostgreSQL** para la aplicación y n8n, en bases y usuarios separados.
4. **Nunca se edita a mano un dato generado.** Se cambia un parámetro, se regenera y se sube `db/`.
5. **Toda cifra lleva su etiqueta**: Real, Estimado o Simulado.
6. **El flujo propone y una persona aprueba.** El correo trae los botones; la decisión exige sesión y rol.

## Por qué así

| Decisión | Alternativa descartada | Motivo |
| --- | --- | --- |
| Solo la API escribe en la base | n8n con usuario y contraseña de Postgres | Si n8n se compromete, no puede modificar datos. Hay un solo punto de control y auditoría. |
| Aprobar exige iniciar sesión | El enlace del correo registra la decisión | Un correo reenviado o filtrado permitiría aprobar a cualquiera. Ahora la API verifica que seas el titular o el suplente. |
| Un flujo de n8n en vez de tres | Flujos para leer el tablero, el corte y las decisiones | Leer el tablero y decidir pasaron a la API con login. n8n solo programa el corte y envía correos. |
| Las reglas viven en SQL | Reglas en Python o en n8n | Las reglas de la v1 (semáforos, propuestas, caducidad) ya estaban probadas en SQL. La API las llama sin reescribirlas. |
| Imágenes construidas en GitHub Actions | `docker build` en la EC2 | Una instancia de 1 GB de RAM se queda sin memoria compilando React. Además, lo que se despliega es exactamente lo que pasó la CI. |
| Generador con semilla fija y huella | Datos aleatorios en cada ejecución | Cualquiera puede regenerar y obtener exactamente los mismos datos. La CI lo verifica. |
| Caddy para HTTPS | Nginx + Certbot | Caddy saca y renueva el certificado solo, con menos configuración y menos memoria. |
| Monte Carlo del simulador en el navegador | Calcular los futuros en la API | La EC2 tiene 1 GB de RAM. En el navegador, mover un supuesto responde al instante y no carga el servidor. La semilla fija mantiene el resultado igual en todos los equipos. |
| Pronóstico con estadística simple (`numpy`) | Prophet, ARIMA o modelos de machine learning | Cada método se puede explicar en una frase, pesa poco y no hay que compilar nada. Se elige por backtest (MASE) y, si no le gana al último valor, se usa el último valor. |
| Pronósticos guardados e inmutables | Recalcularlos en cada consulta | Se puede comparar después lo pronosticado con lo que pasó, y la consulta del tablero sigue siendo rápida. |
| Una sola fecha para toda la pantalla | Cada bloque con su propio corte | Evita mezclar en la misma vista datos de hoy con el plan de 2028. La prueba `test_una_sola_fecha_por_vista` lo verifica. |
| Plan de gobierno de IA del documento en lugar de S-06 | Mantener S-06 como una sola acción | El documento del scoring trae 15 acciones con responsable y fechas. Con ellas la evaluación de IA tiene una trayectoria explicable y la meta del BSC se puede alcanzar. |
| Modo claro y oscuro con tokens de color | Colores fijos en cada componente | Un solo lugar define los colores; las gráficas los leen del tema y se vuelven a pintar al cambiar de modo. La exportación siempre sale en claro. |
| Editor de n8n por túnel SSH | Editor publicado en internet | El editor puede ejecutar código y guarda las credenciales de correo. Publicarlo sería una puerta de entrada al servidor. |

## Qué conserva de la versión 1

La lógica de negocio es la de la v1 de Julian: el generador, el esquema `addi`, las funciones SQL (`api_dashboard`, `fn_semaforo`, `fn_proponer_cambios`, `fn_decidir`, `fn_avanzar_corte`…), los dos relojes y el histórico inmutable de niveles. La integración agregó login, aprobación controlada, la interfaz en React y el despliegue. Después, Julian agregó el gobierno de datos e IA con sus evaluaciones formales, el simulador de metas, el pronóstico de indicadores y la lectura en dos niveles (parámetros v1.2). Luego entraron el rediseño con modo oscuro y el plan de gobierno de IA del scoring (parámetros v1.3).

{% hint style="info" %}
El detalle de qué se conservó, qué cambió y qué está por confirmar está en `INTEGRACION.md` del repositorio de código.
{% endhint %}
