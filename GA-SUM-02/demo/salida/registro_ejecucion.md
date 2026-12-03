# Registro de ejecución de Claude — SGMC

## Identificación

| Campo | Registro |
|---|---|
| Fecha y hora | 01/12/2026, 23:00 (UTC−05:00, Ecuador; informadas por el responsable) |
| Herramienta | Claude, Anthropic |
| Modelo visible | Sonnet 5.5 |
| Esfuerzo | Medio |
| Plan | Free |
| Modalidad | Chat, cuenta personal sin identificación publicada |
| Responsable | Integrante responsable de la demostración (Allan) |
| Artefacto | Guion de entrevista semiestructurada para P1, Comité de crédito, sesión S02 |
| Prompt | SGMC-P1-S02-PROMPT-C2-v1 (`demo/prompt.md`) |

## Entrada y privacidad

Archivo `demo/entrada/fragmentos_PFC.md`: sección 1 (p. 1), secciones 2.2 y 2.3 (p. 2), Cuadro 3/P1 (p. 9), Cuadro 4/S02 (p. 10), referencia adicional 5.3 (p. 11). Los fragmentos aportados incluyen sustituciones de nombres y ubicación, sin documentos de consentimiento firmados. La captura de entrada muestra una parte del texto anonimizado. El cotejo posterior del texto del PFC confirma los pasajes y localizadores (nota en el archivo de entrada, 02/12/2026). La identidad exacta de todo el contenido enviado no es comprobable con las capturas parciales.

- Configuración de privacidad y tratamiento de datos: no consta comprobación de los ajustes de cuenta ni de las condiciones aplicables.
- Anonimización: se conservan las marcas de sustitución de la entrada y el checklist del COMMIT 1; la revisión humana previa al envío no está documentada como concluida.
- Las capturas recibidas no muestran datos personales directos de participantes; el modelo y el plan se observan en la interfaz.

## Ejecución e incidencias

| Campo | Registro |
|---|---|
| Corrida documentada | Una salida aportada por el responsable y asociada a las capturas de la demostración |
| Fecha/hora informada | 01/12/2026, 23:00 |
| Total de intentos | No informado |
| Corridas descartadas | No informado |
| Incidencia | Se informó agotamiento del límite de uso de Claude; después se aportaron las capturas de salida y el texto. No consta si hubo reanudación o nueva corrida. |
| Selección | Respuesta entregada para documentar el guion, los requisitos candidatos y las incertidumbres |

No se reconstruye la secuencia de mensajes a partir de capturas parciales. La fecha y hora se atribuyen al registro del responsable, no a un sello temporal visible en las imágenes.

## Salida conservada

- Archivo: `demo/salida/salida_claude_2026-12-01.md`.
- Contenido recibido: guion con 9 preguntas, 10 candidatos (RC-01 a RC-10) e incertidumbres numeradas del 1 al 10; son resultados reportados, no requisitos verificados.
- Integridad de copia: se conserva byte por byte el archivo aportado, sin corrección. SHA-256: `53e9013997b30d3aa2a2e5449257c8a322a8f935bd95048773597e9fae126f6a`.
- La última fila de incertidumbres tiene dos celdas vacías y no aparece un cierre posterior. No se completa ni se afirma que se haya comprobado el final íntegro de la respuesta en la interfaz.
- SHA-256 de la entrada histórica, antes de añadir la nota de cotejo posterior: `c8bb27a80939595b9d8263596269ecf073f48523c46c6510dc21344dcc9fc1b8`. Identifica el archivo conservado, no prueba identidad byte a byte con el mensaje enviado a Claude.

## Evidencias de la ejecución

| Archivo en `figuras/` | Contenido | Uso |
|---|---|---|
| `claude_01_entrada_anonimizada.png` | Extracto de la entrada | Presentación |
| `claude_02_interfaz_previa.png` | Interfaz, plan y modelo | Complementaria |
| `claude_03_prompt.png` | Vista parcial de la instrucción | Presentación |
| `claude_04_ejecucion.png` | Indicador de procesamiento | Complementaria |
| `claude_05_guion.png` | Extracto de salida A | Presentación |
| `claude_06_requisitos.png` | Extracto de salida B | Presentación |
| `claude_07_modelo.png` | Selector de modelo y esfuerzo | Complementaria |
| `claude_08_dudas.png` | Extracto de salida C | Presentación |

Atribución de las capturas: Claude, Sonnet 5.5, 01/12/2026 (fecha informada por el responsable). Los recortes muestran partes de la ejecución; no reemplazan la salida textual.

## Alcance de la revisión

La corrida conservada del 01/12/2026, 23:00, se distingue de la demostración en vivo del 02/12/2026 informada por el responsable. No se grabó video de respaldo por falta de tiempo. No constan la hora, nueva salida independiente, secuencia de mensajes ni matriz histórica del día 2. La matriz `demo/verificacion/matriz_verificacion.md` es una revisión documental posterior del 02/12/2026, no una reconstrucción de los conteos expuestos. La respuesta original permanece sin cambios. Las seis evidencias recuperadas de Taiga se registran en `demo/README_demo.md`; respaldan el estado visible del proyecto, no la secuencia exacta de la demostración en vivo. La configuración de privacidad del chat sigue sin confirmarse.
