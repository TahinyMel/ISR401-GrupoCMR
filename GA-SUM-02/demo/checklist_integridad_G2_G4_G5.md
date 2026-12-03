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
| G4 | Entrada mostrada coincide íntegramente con la preparada | Pendiente | Captura 01 parcial; falta cotejo independiente. |
| G4 | Corrida real documentada | Cumplido | Capturas 04–06 y 08, salida aportada. |
| G4 | Salida mostrada coincide con el archivo literal | Pendiente | Capturas parciales; no permiten comprobar la totalidad. |
| G4 | Correspondencia temporal de todas las capturas | Pendiente | Fecha informada; sin sellos temporales visibles y secuencia no confirmada. |
| G5 | Resultados no inventados en la documentación | Cumplido | Se conserva el texto aportado y las capturas reales. |
| G5 | No se reconstruyó salida ficticia | Cumplido | Copia literal del archivo aportado. |
| G5 | Archivo literal sin modificaciones | Cumplido | SHA-256 registrado y copia byte a byte. |
| G5 | Modelo coincide con interfaz | Cumplido | Sonnet 5.5, capturas 02 y 07. |
| G5 | Fecha coincide con registro de ejecución | Cumplido | Fecha informada 01/12/2026, 23:00; no visible en capturas. |
| G5 | Capturas con atribución | Cumplido | Registro y láminas incluyen herramienta, modelo y fecha declarada. |
| G5 | Ausencia de datos personales | Pendiente | Inspección visual de materiales aportados sin datos directos de participantes; falta confirmar checklist humano y condiciones de privacidad. |
| G5 | Resultados no presentados como verificados | Cumplido | Salida y diapositivas identifican candidatos preliminares. |

La falta de evidencia completa no se resuelve por inferencia. Las comprobaciones pendientes se registran para su seguimiento, sin efectuar todavía el cotejo sustantivo del COMMIT 3.
