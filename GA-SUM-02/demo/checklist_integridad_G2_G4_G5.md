# Checklist de integridad documental (G2, G4 y G5)

Control del procedimiento y las evidencias. Estados permitidos: Cumplido, Pendiente, Corregir, No aplica. No constituye una validación de los requisitos.

| Criterio | Comprobación | Estado | Evidencia u observación |
|---|---|---|---|
| G2 | Prompt documentado | Cumplido | `demo/prompt.md` conserva la instrucción preparada. |
| G2 | Entrada identificada | Cumplido | `demo/entrada/fragmentos_PFC.md` contiene los localizadores. |
| G2 | Solicitud de fuentes por requisito | Cumplido | Salida B del prompt. |
| G2 | Restricciones de alcance incluidas | Cumplido | Límites y sección 2.3 aportada. |
| G2 | Identificación de ambigüedades | Cumplido | Salidas A y C del prompt. |
| G2 | Formato de salida definido | Cumplido | Guion, tabla de candidatos e incertidumbres. |
| G2 | Reproducción documental | Pendiente | Materiales conservados; falta confirmar secuencia exacta e intentos. |
| G4 | Herramienta mostrada: Claude | Cumplido | Capturas 02 y 07. |
| G4 | Prompt mostrado coincide íntegramente con `prompt.md` | Pendiente | Captura 03 muestra solo una parte. |
| G4 | Entrada mostrada coincide íntegramente con la preparada | Pendiente | Captura 01 parcial; pasajes cotejados con texto del PFC, no identidad íntegra del mensaje. |
| G4 | Corrida real documentada | Cumplido | Capturas 04–06 y 08, salida aportada. |
| G4 | Salida mostrada coincide con el archivo literal | Pendiente | Capturas parciales; no permiten comprobar la totalidad. |
| G4 | Correspondencia temporal de todas las capturas | Pendiente | Fecha informada; sin sellos temporales visibles y secuencia no confirmada. |
| G5 | Resultados no inventados en la documentación | Cumplido | Se conserva el texto aportado y las capturas reales. |
| G5 | No se reconstruyó salida ficticia | Cumplido | Copia literal del archivo aportado. |
| G5 | Archivo literal sin modificaciones | Cumplido | SHA-256 registrado y copia byte a byte. |
| G5 | Modelo coincide con interfaz | Cumplido | Sonnet 5.5, capturas 02 y 07. |
| G5 | Fecha coincide con registro de ejecución | Cumplido | Fecha informada 01/12/2026, 23:00; no visible en capturas. |
| G5 | Capturas con atribución | Cumplido | Registro y láminas incluyen herramienta, modelo y fecha declarada. |
| G5 | Ausencia de datos personales de participantes | Cumplido | Inspección de entrada, prompt, salida y ocho capturas: sin nombres de participantes, contactos o identificadores personales visibles; metadatos PNG sin EXIF. No se acredita la privacidad previa al envío. |
| G5 | Resultados no presentados como verificados | Cumplido | Salida y diapositivas identifican candidatos preliminares. |

La falta de evidencia completa no se resuelve por inferencia. El cotejo sustantivo posterior se documenta en `verificacion/matriz_verificacion.md`; no se presenta como matriz de la exposición.

## Auditoría de cierre (02/12/2026)

| Grupo | Comprobación | Estado | Fundamento |
|---|---|---|---|
| Fidelidad | Entrada y localizadores cotejados | Cumplido | TA-PFC-E1 pp. 1, 2, 9–11; nota posterior. |
| Fidelidad | Prompt completo idéntico al enviado | Pendiente | Solo vista parcial; original preparado conservado. |
| Fidelidad | Salida literal preservada | Cumplido | SHA-256 y bytes coinciden con archivo recibido. |
| Fidelidad | Conteos y matriz de la exposición | Pendiente | No se dispone de matriz histórica ni PDF expuesto; cotejo posterior separado. |
| Fidelidad | Recomendación y cierre literales | Pendiente | Propuestas posteriores identificadas, no se atribuyen al día 2. |
| Evidencias | Ocho capturas originales de Claude, rutas y atribución | Cumplido | Registro; cinco extractos en Beamer. |
| Evidencias | Modelo, plan, modalidad, esfuerzo | Cumplido | Capturas 02 y 07, ficha de Mel. |
| Evidencias | Fecha de corrida y de exposición | Cumplido | Fechas declaradas por el responsable; no sellos temporales. |
| Evidencias | Video de respaldo | No aplica | No se grabó por falta de tiempo; limitación registrada. |
| Evidencias | Nueva corrida y chat del día 2 | Pendiente | No conservados por separado. |
| Evidencias | Reconstrucciones identificadas | Cumplido | Matriz nueva identificada como posterior; ninguna reconstrucción histórica inventada. |
| Anonimización | Roles y organización genérica en materiales propios | Cumplido | P1/S02 y sustituciones cotejadas; portada propuesta anonimizada. |
| Anonimización | Contactos, identificadores privados y firmas | Cumplido | No se detectaron en materiales propios revisados; no se incluye PFC completo. |
| Anonimización | Metadatos PNG | Cumplido | Ocho archivos: solo sRGB, gamma, DPI; EXIF vacío. |
| Anonimización | Ajuste de mejora del modelo y revisión previa | Pendiente | No hay registro de configuración. |
| LaTeX | Inclusión, rutas, citas y cuerpo de marcos propios >=18 pt | Cumplido | `main.tex` conserva `\input` y la ruta de figuras; citas guia02, guia07, guia09 existentes. Las capturas son extractos y su texto rasterizado puede ser menor. |
| LaTeX | Campos pendientes del equipo | Pendiente | Declaración grupal sin completar; observación y P2/S03 en sección de Robinson; no se alteran sus fuentes. |
| Integración | Concordancia con ficha de Mel | Cumplido | Sonnet 5.5, Free, Chat, Medio, 01/12/2026 23:00; 10 candidatos. |
| Integración | Compatibilidad temática con Robinson | Cumplido | P1/S02 y entrevista; no consta su cierre final. |
| Integración | Cierre de Robinson / tabla definitiva de Mel | Pendiente | No disponibles como diapositivas finales originales. |
| Entrega | README, registro y matriz posterior | Cumplido | Archivos organizados y limitaciones documentadas. |
| Entrega | Fidelidad completa a la exposición | Pendiente | Requiere diapositivas y conteos originales. |
| LaTeX | Compilación integral de prueba con `main` 590e73f | Cumplido | pdfLaTeX y BibTeX, 43 páginas, sin errores fatales ni citas sin resolver. |
| LaTeX | Inspección visual de los marcos propios | Cumplido | Marcos propios de la compilación; no se detectaron cajas desbordadas en esos marcos. |
| LaTeX | PDF grupal apto para publicación | Corregir | Siete marcos de la sección de Robinson producen desbordamientos verticales; el archivo de declaración grupal continúa vacío. Se requiere coordinación. |

## Complemento de evidencias Taiga (02/12/2026)

| Comprobación | Estado | Fundamento |
|---|---|---|
| Seis capturas recuperadas | Cumplido | `figuras/taiga_01` a `taiga_06`; inventario y atribución en README. |
| Identificadores de cuenta y avatar | Cumplido | Copias públicas 02 y 03 con ocultación irreversible de ambos elementos; originales no incluidos. |
| Fecha y versión de Taiga | Pendiente | Fecha de recepción 02/12/2026; no consta sello de captura ni versión. |
| Correspondencia con lo mostrado en vivo | Pendiente | No hay video ni PDF histórico; se registra solo lo visible. |
| Trazabilidad RC–HU y criterios de aceptación | Pendiente | Las capturas no prueban el vínculo documental; no se asigna retrospectivamente. |
