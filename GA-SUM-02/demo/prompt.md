# Demostración: Claude y el guion de entrevista del SGMC

## Ficha de ejecución

- **Objetivo:** elaborar un guion de entrevista semiestructurada para P1 (Comité de crédito), sesión S02, y entre ocho y diez requisitos candidatos con fuente documental.
- **Fecha y hora declaradas:** 01/12/2026, 23:00 (UTC−05:00, Ecuador).
- **Herramienta:** Claude (Anthropic).
- **Modelo visible:** Sonnet 5.5; esfuerzo Medio; plan Free; modalidad Chat.
- **Entrada:** `demo/entrada/fragmentos_PFC.md`, versión anonimizada entregada para la demostración.
- **Evidencias:** `figuras/claude_03_prompt.png` y `demo/salida/registro_ejecucion.md`.
- **Identificador:** `SGMC-P1-S02-PROMPT-C2-v1`.

La instrucción preparada se conserva íntegra. La captura muestra su inicio y parte de los límites; no permite comprobar cada línea del mensaje enviado ni la secuencia completa de mensajes. El bloque de entrada se conserva aparte, con sus localizadores. La sección 2.3 suministrada excluye la integración **automática** con bancos o burós; el prompt adopta un límite conservador más amplio (no proponer integraciones). No se modifica retrospectivamente la instrucción.

## Evaluación de la instrucción previa (COMMIT 1)

La diapositiva de proceso del COMMIT 1 contenía una instrucción resumida para crear el guion y 8–10 candidatos con fuente. La versión siguiente mejora la posibilidad de reproducirla y revisarla. La evaluación se refiere al diseño de la instrucción, no a la validación de los resultados.

| Criterio | Qué debe comprobarse | Resultado del prompt previo | Corrección incorporada |
|---|---|---|---|
| A. Entrada exclusiva | Usar únicamente `fragmentos_PFC.md` anonimizado | Parcial: decía «solo fragmentos» | Delimitar el bloque de entrada e impedir uso de conocimiento externo |
| B. Correspondencia documental | Fuente concreta para cada candidato | Parcial: pedía sección/cuadro y página | Pedir localizador, cita breve y marcar ausencia de soporte |
| C. Ambigüedades | Diferenciar hechos, hipótesis y vacíos | Parcial | Pedir lista de dudas, contradicciones y datos por confirmar |
| D. Alcance | Aplicar exclusiones del SGMC | Parcial: no detallaba exclusiones | Excluir cinco funcionalidades indicadas en el encargo, contrastadas con el fragmento de §2.3 suministrado |
| E. Reglas de negocio | No inventar criterios crediticios ni parámetros | Parcial | Enumerar reglas, montos, estados y cálculos que no deben suponerse |
| F. Formato de salida | Guion y tabla separados con estados | Parcial | Especificar preguntas, repreguntas y tabla con cinco columnas |
| G. Reproducibilidad | Mismo prompt, entrada y registro de sesión | Pendiente | Añadir identificador de prompt y protocolo de conservación de salida |

## Prompt preparado para la demostración

```text
Actúa como asistente de análisis documental para una actividad universitaria de Ingeniería de Requerimientos. Trabaja ÚNICAMENTE con el bloque «ENTRADA PFC ANONIMIZADA» que se adjuntará en este mismo mensaje. No consultes la web, no agregues conocimientos del sector, no completes vacíos con prácticas habituales y no presentes inferencias como datos verificados.

CONTEXTO DE LA TAREA
Sistema: SGMC. Interesado: P1, Comité de crédito. Sesión de elicitación: S02. La organización debe llamarse exclusivamente «organización estudiada». El objetivo es proponer, sin validarlos todavía, (A) un guion de entrevista semiestructurada para P1/S02 y (B) de ocho a diez requisitos candidatos estrictamente derivados de la entrada. El número de requisitos es una meta condicionada al respaldo documental: si la entrada no respalda ocho, presenta únicamente los sustentables e indica explícitamente la insuficiencia; nunca rellenes para llegar al número.

LÍMITES
1. Limita todo al alcance explícito de la entrada y respeta sus restricciones. No propongas como funcionalidades: aprobación automática de créditos; ejecución de desembolsos o cobros; contabilidad general; integración con bancos; integración con burós de crédito. Estas exclusiones se deben cotejar previamente con la sección 2.3 del documento fuente; ante contradicción, repórtala en lugar de ocultarla.
2. No inventes reglas de evaluación crediticia, tasas de interés, plazos, cuotas, estados del trámite, condiciones de aprobación, criterios de elegibilidad, parámetros de cálculo u otros umbrales.
3. No reproduzcas nombres propios de personas, cédulas, teléfonos, correos, direcciones, firmas, montos financieros, datos de clientes ni identificadores de cuenta. Si aparecen por error en la entrada, avisa «POSIBLE DATO SENSIBLE EN ENTRADA» sin transcribir el dato y detén la generación.
4. Distingue lo explícito en la fuente de lo que se propone preguntar para aclararlo. Una pregunta de entrevista no prueba que exista una regla de negocio.
5. No inventes secciones, cuadros, citas ni números de página. Usa exactamente los localizadores y páginas presentes en la entrada; si faltan, escribe «fuente/página no especificada en la entrada».

PASO PREVIO OBLIGATORIO
Determina si el bloque suministrado contiene realmente transcripciones anonimizadas del PFC con localizadores de origen (y no solo nombres de apartados o notas de extracción pendiente). Si no las contiene, responde exclusivamente «ENTRADA INSUFICIENTE: faltan fragmentos anonimizados verificables del PFC» y enumera brevemente las secciones faltantes. No generes un guion ni requisitos sin entrada comprobable.

SALIDA A — GUION DE ENTREVISTA SEMIESTRUCTURADA
Presenta título, interesado P1, sesión S02, objetivo de la entrevista, contexto documentado y una serie ordenada de preguntas abiertas. Para cada pregunta incluye: número, pregunta principal, una repregunta opcional, intención de la pregunta y referencia al fragmento de la entrada que la motiva. Incluye al final una sección «Aclaraciones pendientes» para contradicciones, ambigüedades, información incompleta, supuestos detectados y preguntas que requieren confirmación del interesado. Las preguntas deben ser neutrales: no presuponer funcionalidades, condiciones ni decisiones no documentadas.

SALIDA B — REQUISITOS CANDIDATOS
Si el soporte lo permite, presenta entre ocho y diez elementos en una tabla exactamente con las columnas:
ID | Requisito candidato | Fuente del PFC | Estado | Observaciones
Usa IDs provisionales RC-01, RC-02, etc. Redacta cada candidato como una necesidad por confirmar, sin afirmar aprobación ni validación. En «Fuente del PFC» incluye sección/cuadro, página y una cita textual breve del fragmento suministrado. En «Estado» usa exactamente uno de: «Respaldado por la fuente», «Ambiguo», «Incompleto», «Sin respaldo suficiente». En «Observaciones» explica qué está explícito, qué es una interpretación y qué falta confirmar.
Si una propuesta no tiene respaldo claro, no la conviertas en requisito respaldado. Puedes consignarla únicamente como una necesidad de aclaración identificada, con estado «Sin respaldo suficiente», y explicar por qué no debe incorporarse como requisito confirmado.

SALIDA C — INCERTIDUMBRES DOCUMENTALES
Enumera las contradicciones, ambigüedades y vacíos detectados; indica el localizador de cada caso o «no especificado en la entrada». Identifica qué tendría que preguntarse al interesado P1. No resuelvas por cuenta propia esas incertidumbres.

CIERRE
Aclara «Resultado preliminar elaborado con IA; requiere contraste con el PFC y validación humana». No afirmes que los candidatos quedaron verificados.

ENTRADA PFC ANONIMIZADA
[PEGAR AQUÍ, SOLO DESPUÉS DE COMPLETAR Y REVISAR, LOS FRAGMENTOS REALES ANONIMIZADOS DE demo/entrada/fragmentos_PFC.md: §1, §2.2, §2.3, Cuadro 3 P1 y Cuadro 4 S02. CONSERVAR LOS LOCALIZADORES Y PÁGINAS VERIFICADAS.]
FIN DE ENTRADA
```

## Entrada, procedimiento y formato

Para reproducir documentalmente la prueba, sustituir el marcador de entrada por los fragmentos anonimizados de `demo/entrada/fragmentos_PFC.md`, incluida la referencia a §5.3 y las notas de revisión cuando formen parte de la entrada. Conservar el texto de la instrucción y los localizadores. Revisar la anonimización y privacidad antes de cargar material; registrar cualquier diferencia o intento adicional. Mantener el modelo y esfuerzo observados cuando estén disponibles. La repetición de la prueba no garantiza una respuesta idéntica.

La salida solicitada comprende A: guion con preguntas abiertas, repreguntas, intención y fuentes; B: tabla de candidatos con ID, requisito, fuente, estado y observaciones; C: incertidumbres documentales. El resultado recibido se conserva en `demo/salida/salida_claude_2026-12-01.md` sin modificación. Su verificación corresponde a la etapa posterior.

## Nota de cierre documental — 02/12/2026

Se mantiene íntegra la instrucción preparada identificada como SGMC-P1-S02-PROMPT-C2-v1, con el marcador original de entrada. El inicio y parte de sus límites coinciden con la captura 03; la salida guardada responde al esquema A, B y C. No se dispone de una exportación íntegra del mensaje enviado ni del chat de la exposición en vivo, por lo que no se certifica identidad textual completa. No se reemplaza esta instrucción por una versión mejorada. La corrida registrada corresponde al 01/12/2026, 23:00; la exposición en vivo fue el 02/12/2026, según el responsable. No se atribuye automáticamente la salida del día 1 a una nueva corrida del día 2.
