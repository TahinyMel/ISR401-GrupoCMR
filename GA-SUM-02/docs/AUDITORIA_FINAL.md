# Auditoría de integración · GA-EXP-01

## Inventario y fidelidad

Se revisaron la guía y rúbrica GA-EXP-01, el TA-PFC-E1 y el PDF proyectado de 13 láminas. La revisión partió del merge `be8585d`. Allí estaban el código Beamer, la bibliografía base, el bloque de entrevista, la ficha de Claude, la demostración, el cotejo posterior y las 14 capturas. La ficha de Taiga, la tabla, la declaración y el README estaban incompletos. El PDF versionado era anterior al merge y no representaba sus fuentes. La hoja SGA se preparó como archivo independiente.

| Lámina proyectada | Tratamiento en la edición Beamer |
| --- | --- |
| 1–2, portada y ruta | Se mantienen tema y secuencia. Se consigna la exposición del 02/12/2026 según el equipo. El pie del PDF proyectado indicaba 01/12/2026. |
| 3–5, entrevista y observación | Se conservan S02/P1, S03/P2, S01/P3 y S04/P8. El PFC documenta sesiones propuestas y duraciones estimadas. Se retiraron los campos provisionales de implementación y se ajustó la maquetación. |
| 6–7, Claude | Se conserva el ejemplo EARS como material ilustrativo. «RQ-07, turno 41» no es evidencia de la corrida conservada. La versión de revista de Quattrocchi es de 2026. El plazo ordinario de 30 días citado por Anthropic se refiere a chats que el usuario elimina y admite excepciones. |
| 8–9, Taiga y tabla | Se mantienen la gestión de historias y los cinco criterios. MoSCoW y el campo fuente son parte del flujo propuesto. La versión 6.10.1 mencionada en el PDF no acredita la versión de la instancia. La fuente de Kaleidos documenta el lanzamiento en 2014. La licencia indicada corresponde al código del backend y el autoalojamiento puede implicar costos operativos. |
| 10, demostración | La corrida conservada del 01/12 y la sesión en vivo del 02/12 se documentan con alcances distintos. Se conservan la evidencia literal y el cotejo posterior 3/3/0/4. La matriz histórica de la exposición no está disponible. |
| 11–12, recomendación y cierre | Se mantiene la recomendación de combinar entrevista y observación, usar Claude para borradores y Taiga para seguimiento, y verificar contra las fuentes. Las láminas adicionales de Allan están identificadas como revisión documental posterior. |
| 13, fuentes | Se conserva la numeración oficial de la guía y se asignan números nuevos a las fuentes adicionales. Se sustituye la cita del preprint por el artículo definitivo y la mención a Wikipedia por fuentes primarias de Taiga. |

Referencias comprobadas en los portales de [ISO](https://www.iso.org/standard/72089.html), [IREB](https://cpre.ireb.org/en/downloads-and-resources/downloads), [Springer](https://link.springer.com/book/9783662692042), [Microsoft Press](https://ptgmedia.pearsoncmg.com/images/9780735679665/samplepages/9780735679665.pdf), [Pearson](https://www.pearson.com/en-us/subject-catalog/p/mastering-the-requirements-process-getting-requirements-right/P200000011135?view=educator), [IET/Wiley](https://doi.org/10.1049/iet-sen.2017.0144) y [Asamblea Nacional](https://www.asambleanacional.gob.ec/es/multimedios-legislativos/63464-ley-organica-de-proteccion-de-datos). Pearson presenta el ISBN de [5] como edición publicada en 2024 con copyright 2025. La ficha de la guía conserva 2025. La referencia [10] se contrastó con el [texto oficial de la ACM](https://acm.org/binaries/content/assets/about/acm-code-of-ethics-and-professional-conduct.pdf). Las fuentes de Claude y Taiga están detalladas en las [notas de Mel](../secciones/notas_mel.md).

## Criterios de piso e indicadores

| Código | Criterio | Estado y evidencia | Corrección o pendiente | Responsable |
| --- | --- | --- | --- | --- |
| P1 | PDF SGA de una página y URL accesible en una línea | Archivo generado y comprobado. | Cargarlo en el SGA. | Mel |
| P2 | Presentación reproducible | Compilación reproducida con Tectonic en un clon de verificación con las fuentes finales, sin desbordes ni citas indefinidas. Se comprobaron las páginas compiladas y las 22 referencias. | Conservados el PDF y los comandos de regeneración. | Integración |
| P3 | Entrega en repositorio y SGA a tiempo | La guía impresa indica 21/11/2026, 23:59. Mel informó ampliación docente hasta el 02/12/2026. | La hoja usa la fecha comunicada por Mel. No se verificaron un registro del SGA ni la hora límite de la ampliación. | Mel |
| P4 | Integridad académica | Se declara el apoyo de IA y se distinguen aportes documentados y verificación posterior. | La evaluación de autoría y participación corresponde al docente. | Equipo |
| G1 | Referencias al material real | Citas cruzadas y referencias contrastadas por identificador cuando fue posible. | Se verificó [10] con la publicación oficial. En [5] se conserva el año de copyright citado por la guía. | Mel y Robinson |
| G2 | Afirmaciones respaldadas | Se precisaron privacidad, alcance del caso académico y versión de Taiga. | Confirmar ajustes reales y procedencia de cualquier afirmación oral. | Mel y Allan |
| G3 | Restos de asistente | Revisión de los archivos de presentación y mensajes de integración. | Mantener los comentarios técnicos con función documental. | Equipo |
| G4 | Evidencia auténtica | Salida conservada y capturas parciales con origen documentado. | Video ausente y hora/versión de Taiga indeterminadas. | Allan |
| G5 | Resultados con respaldo | Se distinguen resultados del modelo, revisión posterior y estados del tablero. | Faltan conteos históricos y vínculo RC–HU comprobado. | Allan |
| G6 | Cada integrante puede explicar lo presentado | No verificable mediante archivos. | Valoración en exposición y preguntas. | Docente |
| I1 | Redacción uniforme ajena al modo de hablar | No verificable mediante archivos. | Contrastar con la exposición oral. | Docente |
| I2 | Conectores repetidos | Se revisaron los bloques editados. | El habla del equipo no está grabada. | Equipo |
| I3 | Contenido genérico | Se incorporan roles, sesiones y decisiones del SGMC. | La correspondencia oral se evalúa en la exposición. | Equipo |
| I4 | Commits masivos, concentrados o repetidos | El historial previo presenta 10 commits en dos días de autor, con mensajes distintos. | La regla temporal se evalúa con la fecha efectiva y los horarios de repositorio/SGA. El historial se conserva. | Equipo |
| I5 | Residuos de formato o metadatos | El PDF proyectado identifica Canva. La versión integrada se compila con Tectonic. | Se conserva la distinción entre exportación proyectada y reconstrucción. | Mel |
| I6 | Similitud entre equipos | No verificable con estas fuentes. | Comparación y valoración a cargo del docente. | Docente |
| I7 | Mezcla de idiomas injustificada | Se conserva la terminología técnica habitual y los títulos bibliográficos originales. | Revisión oral fuera del alcance documental. | Equipo |

## Dimensiones de la rúbrica

| Código | Peso | Evidencia y estado | Pendiente | Responsable |
| --- | ---: | --- | --- | --- |
| D1 · Cumplimiento y completitud | 10 | Dos técnicas, dos herramientas, recomendación y demostración documentadas. | Video de respaldo ausente. | Equipo |
| D2 · Fundamentación conceptual | 20 | IREB, Pohl y Wiegers–Beatty; elicitación, análisis y gestión diferenciados. | Las páginas exactas de algunas notas de Robinson permanecen sin verificar. | Robinson y Mel |
| D3 · Desarrollo técnico y demostración | 15 | Entrada, instrucción, salida, revisión y capturas conservadas. | El desarrollo en vivo se acredita por el informe del responsable. | Allan |
| D4 · Análisis crítico, comparación y recomendación | 20 | Cinco criterios, dos razones del PFC y mitigaciones. | Falta documentar el enlace RC–HU. | Mel y Allan |
| D5 · Comunicación oral y visual | 25 | Beamer con tablas divididas y tamaño legible en los bloques editados. | Presentación oral, tiempo, participación y respuestas dependen de la observación docente. | Docente |
| D6 · Referencias, ética e integridad | 10 | Citas IEEE, fuentes recientes y declaración de IA. | Configuración de privacidad de la cuenta y versión de Taiga no confirmadas. | Equipo |

## Historial previo a la integración

Fechas de autor en UTC−05:00. Los nombres de cuenta se registran como aparecen en Git.

| Commit | Fecha | Autor | Mensaje |
| --- | --- | --- | --- |
| ad349fa | 01/12/2026 | TahinyMel | Initial commit |
| 2d2bb85 | 01/12/2026 | TahinyMel | Create README.md |
| 5cb6566 | 01/12/2026 | TahinyMel | Agrega la presentación Beamer y las referencias de GA-EXP-01 |
| 37e8cbb | 01/12/2026 | TahinyMel | Elimina el directorio vacío GA-EXP-01 |
| 7b08790 | 01/12/2026 | Aizban | feat(ga-sum-02): preparar demo Claude y controles de anonimización |
| 53ca346 | 02/12/2026 | Aizban | feat(ga-sum-02): integrar ejecución y evidencias de Claude |
| e37cc47 | 02/12/2026 | TahinyMel | Agrega la ficha de Claude y su respaldo documental para S02 |
| 590e73f | 02/12/2026 | jean200525 | feat(ga-sum-02): desarrollar entrevista semiestructurada y notas de Robinson |
| 5059a05 | 02/12/2026 | Aizban | feat(ga-sum-02): integrar verificación, evidencias Taiga y cierre de demostración |
| be8585d | 02/12/2026 | Aizban | Merge branch 'main' of https://github.com/TahinyMel/ISR401-GrupoCMR |
