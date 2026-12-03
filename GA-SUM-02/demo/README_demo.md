# Demostración de Claude aplicada al SGMC

En GA-EXP-01, la demostración de Claude se orientó a preparar un guion de entrevista semiestructurada para el Comité de crédito (P1), sesión S02, y proponer requisitos candidatos a partir del PFC TA-PFC-E1. El objetivo es apoyar la elicitación y el análisis sin delegar la validación en la IA.

## Organización

| Ruta | Contenido |
|---|---|
| `entrada/fragmentos_PFC.md` | Entrada anonimizada, localizadores y nota de cotejo posterior. |
| `entrada/checklist_anonimizacion.md` | Procedimiento de revisión de datos personales. |
| `prompt.md` | Instrucción preparada conservada, matriz de diseño y límites de reproducibilidad. |
| `salida/registro_ejecucion.md` | Configuración, fecha de la corrida, incidencias y atribución de las ocho capturas. |
| `salida/salida_claude_2026-12-01.md` | Respuesta literal recibida; no se corrige ni se reemplaza. |
| `verificacion/matriz_verificacion.md` | Cotejo documental posterior de los diez candidatos; no es la matriz histórica de la exposición. |
| `checklist_integridad_G2_G4_G5.md` | Control de integridad y pendientes de cierre. |
| `../figuras/claude_*.png` | Ocho capturas de entrada, prompt, procesamiento, salida, modelo e interfaz. |
| `../figuras/taiga_*.png` | Seis evidencias recuperadas del proyecto Scrum; dos copias anonimizadas. |
| `../secciones/03_demo_recomendacion.tex` | Evidencias de la corrida y revisión posterior, diferenciadas expresamente. |

## Herramienta y procedimiento

Claude (Anthropic), Sonnet 5.5, plan Free, modalidad Chat, esfuerzo Medio. Corrida conservada: 01/12/2026, 23:00 (UTC−05:00, fecha y hora informadas). Exposición en vivo: 02/12/2026 (informada por el responsable). Los datos de modelo y configuración concuerdan con la ficha de Mel y las capturas 02 y 07.

Se conservaron fragmentos anonimizados del PFC, una instrucción que limita el alcance y solicita trazabilidad, y la respuesta de nueve preguntas, diez candidatos y diez incertidumbres enumeradas. Las láminas incluyen extractos de las capturas 01, 03, 05, 06 y 08; 02, 04 y 07 complementan el registro. La atribución de las imágenes corresponde a la corrida registrada, no a una nueva ejecución en vivo cuya salida no se conserva por separado. El cotejo posterior distingue los estados de Claude (cinco respaldados, cinco incompletos) de los cuatro estados de la revisión documental posterior. Ningún candidato se considera validado por la organización.

## Evidencias recuperadas de Taiga

Se recibieron seis capturas del proyecto SGMC el 02/12/2026. La versión de Taiga y la hora exacta de captura no aparecen en las imágenes. El material documenta el estado visible del proyecto; no sustituye el video de la exposición ni certifica la secuencia exacta presentada en vivo.

| Captura en `../figuras/` | Contenido observable | Uso |
|---|---|---|
| `taiga_01_proyecto.png` | Proyecto SGMC, Scrum y Sprint 01. | Complementaria |
| `taiga_02_epica.png` | EP-01 Solicitud y expediente, creada el 02/12/2026 a las 14:06 (hora visible, zona no indicada); estado Done; sin descripción ni historias relacionadas visibles. | Presentación; copia anonimizada |
| `taiga_03_historia_usuario.png` | Historia #3 HU01Gestion crediticia, creada el 02/12/2026 a las 15:30 (hora visible, zona no indicada); descripción general, sin vínculo a épica visible. | Presentación; copia anonimizada |
| `taiga_04_backlog.png` | Backlog sin historias sin asignar; dos historias en Sprint 01. | Presentación |
| `taiga_05_sprint.png` | Sprint 01, 02–16/12/2026; historias #3 y #2 HU-05 — Registrar resolución del Comité. | Complementaria |
| `taiga_06_tablero_scrum.png` | Tablero del sprint: historia #3 New, #2 Ready; 20 puntos totales, 0 completados, 0 tareas abiertas y cerradas. | Presentación |

Atribución común: Taiga, versión no visible, evidencias recibidas el 02/12/2026. Las imágenes 02 y 03 ocultan únicamente el nombre visible de la cuenta y su avatar mediante recuadros opacos; los originales se mantienen fuera del repositorio. No se modificaron las fechas, títulos, estados ni resultados visibles. No consta EP-02 en estas capturas. Tampoco se acredita el vínculo de HU-05 con un requisito candidato concreto, ni su criterio de aceptación. La historia #3 tiene 20 puntos; HU-05 muestra N/E. Los puntos no equivalen a requisitos validados ni a funcionalidades desarrolladas.

## Limitaciones

La demostración se realizó en vivo el 2 de diciembre de 2026, según el responsable. El video de respaldo no se grabó por falta de tiempo. Se conservan la entrada, la instrucción preparada, la respuesta aportada y ocho capturas parciales asociadas a la corrida del día 1. No se dispone de la exportación completa del chat, de los ajustes de privacidad, del total de intentos, ni de la matriz histórica. El PDF proyectado se cotejó durante la integración y permite identificar la recomendación y el cierre de las láminas. La última incertidumbre de la salida aportada tiene dos celdas vacías. No se certifica una nueva salida independiente del día 2. El PDF proyectado no contiene los conteos históricos de verificación. La matriz nueva del 02/12/2026 y la recomendación técnica derivada son aportes posteriores, no evidencias contemporáneas. El cotejo con el texto extraído del PFC confirma los pasajes relevantes, pero no demuestra por sí mismo que se revisó la privacidad antes del envío. No se publica el PDF original del PFC ni documentos de consentimiento firmados. Las capturas de Taiga son evidencias recuperadas, no un registro contemporáneo certificado del recorrido completo en vivo.

## Uso de IA y responsabilidades

Se utilizó Claude Sonnet 5.5 para la demostración y ChatGPT de OpenAI (GPT-6.2 en esta revisión) como apoyo para organizar y redactar borradores, revisar el prompt, mejorar redacción y ortografía, estructurar Markdown y Beamer, cotejar los localizadores y candidatos, identificar inconsistencias, organizar evidencias y preparar comprobaciones técnicas y comandos Git. El responsable aportó la salida y las capturas e informó las fechas de ejecución y exposición. La revisión posterior asistida no equivale a validación de los requisitos por la organización ni acredita la revisión humana original. La aprobación final de la documentación corresponde al equipo.

Para regenerar el documento, ejecutar `tectonic --keep-logs main.tex` desde `GA-SUM-02/` después de integrar los cambios del equipo. Véase el README principal.
