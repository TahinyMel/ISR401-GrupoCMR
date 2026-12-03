# Ficha de Claude para el SGMC

## Registro de fuentes

| Dato | Fuente | URL | Fecha en que se abrió | Qué dice exactamente la fuente | Estado |
| --- | --- | --- | --- | --- | --- |
| Lanzamiento del producto | Anthropic, Introducing Claude | https://www.anthropic.com/news/introducing-claude | 02/12/2026 | Presenta Claude como asistente de IA el 14/03/2023. Al 01/12/2026 habían transcurrido 3 años, 8 meses y 17 días. | VERIFICADO |
| Evolución del modelo | Anthropic, Introducing Claude Sonnet 5.5 | https://www.anthropic.com/claude-sonnet-5-5 | 02/12/2026 | Anthropic anunció Sonnet 5.5 el 28/09/2026 como sucesor de Sonnet 5. Claude 3 Opus es el modelo evaluado en el estudio de Quattrocchi, anterior al de S02. | VERIFICADO |
| Modelo y configuración de S02 | Registro de Allan y capturas de la interfaz | [Registro de ejecución](../demo/salida/registro_ejecucion.md) | 02/12/2026 | Sonnet 5.5, modalidad Chat, esfuerzo Medio. El responsable informó 01/12/2026 a las 23:00, hora de Ecuador (UTC−05:00). La hora proviene del registro del responsable. | VERIFICADO |
| Plan usado | Registro de Allan y evidencia de interfaz | [Registro](../demo/salida/registro_ejecucion.md) | 02/12/2026 | La sesión se documentó con el plan Free. | VERIFICADO |
| Precios del chat | Anthropic, planes y precios | https://claude.com/pricing | 02/12/2026 | Free cuesta USD 0 y tiene límites de uso. Pro cuesta USD 20 al mes con facturación mensual o USD 200 al año. Los precios publicados no incluyen impuestos aplicables. | VERIFICADO |
| Costos de API | Anthropic, documentación de precios | https://platform.claude.com/docs/en/about-claude/pricing | 02/12/2026 | Tarifa base de Sonnet 5.5: USD 2 por millón de tokens de entrada y USD 10 por millón de salida. Caché y otras funciones tienen tarifas específicas. La corrida S02 fue por chat. | VERIFICADO |
| Condiciones de acceso | Centro legal de Anthropic | https://www.anthropic.com/legal | 02/12/2026 | El chat personal se rige por condiciones de consumo. La API comercial y los servicios empresariales tienen condiciones propias. Free describe el plan de acceso. | VERIFICADO |
| Tratamiento y retención en chat de consumo | Anthropic Privacy Center | https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data | 02/12/2026 | Los chats eliminados se borran normalmente del almacenamiento interno dentro de 30 días. Si se permite la mejora del modelo, los datos elegibles pueden conservarse desidentificados hasta 5 años en los sistemas de entrenamiento. La política contempla excepciones por seguridad, obligaciones legales y comentarios enviados. | VERIFICADO |
| Condiciones de retención de la API | Claude Platform Docs | https://platform.claude.com/docs/en/manage-claude/api-and-data-retention | 02/12/2026 | La retención comercial depende del producto, la función y la configuración contractual o del espacio de trabajo. | VERIFICADO |
| Ajuste de privacidad aplicado en S02 | Registro de Allan | [Registro](../demo/salida/registro_ejecucion.md) | 02/12/2026 | El registro no documenta la configuración de mejora del modelo ni de privacidad de la cuenta. | PENDIENTE |
| Revisión sistemática [7] | Cheng et al., Wiley | https://doi.org/10.1002/spe.70029 | 02/12/2026 | Sintetiza 238 trabajos revisados por pares sobre IA generativa en IR. Identifica concentración en análisis y elicitación. La revisión abarca diversas herramientas y modelos. | VERIFICADO |
| Revisión sistemática [8] | Siddeshwar et al., artículo de IEEE Access | https://doi.org/10.1109/ACCESS.2024.3475293 | 02/12/2026 | El texto publicado revisa marcos habilitados por IA para elicitación, sus aplicaciones y limitaciones. [Copia del artículo](https://www.researchgate.net/publication/384710340_A_Systematic_Review_of_AI-Enabled_Frameworks_in_Requirements_Elicitation). | VERIFICADO |
| Caso experimental | Quattrocchi et al., IEEE Transactions on Software Engineering | https://ieeexplore.ieee.org/abstract/document/11430705 | 02/12/2026 | Compara historias de usuario generadas por modelos mediante entrevistas simuladas con historias humanas. Evalúa también el uso de modelos para puntuar la calidad semántica. | VERIFICADO |
| Caso industrial | Anthropic, caso Wordsmith | https://claude.com/customers/wordsmith | 02/12/2026 | El cliente integró Claude como núcleo de un sistema de redacción de documentos legales. El alcance de la evidencia publicada cubre redacción legal. | VERIFICADO |

## Lectura del experimento de Quattrocchi et al.

Giovanni Quattrocchi, Liliana Pasquale, Paola Spoletini y Luciano Baresi publicaron *Can LLMs Generate User Stories and Assess Their Quality?* en *IEEE Transactions on Software Engineering*, vol. 52, n.º 5, pp. 1773–1790, mayo de 2026, DOI [10.1109/TSE.2026.3670612](https://doi.org/10.1109/TSE.2026.3670612). En 2025 difundieron una [versión preliminar](https://arxiv.org/html/2507.15157). La ficha cita el artículo de revista.

El diseño replica una actividad educativa en la que estudiantes entrevistaban a un cliente ficticio. En la simulación se emplearon diez modelos y 30 instancias de analista por modelo. Se suministró una descripción de la aplicación y se compararon las historias resultantes con las de estudiantes y expertos. El manuscrito abierto informa 13 958 historias generadas en total. Este total cubre el conjunto de los diez modelos. En la evaluación semántica se comparó el acuerdo entre modelos y anotadores humanos con criterios explícitos. El artículo publicado describe a Claude 3 Opus como uno de los modelos más fiables en esa evaluación.

La cobertura y la calidad estilística fueron comparables en términos generales. Las historias generadas presentaron menor diversidad y creatividad, y cumplieron criterios de aceptación con menor frecuencia. El cliente simulado, la tarea seleccionada y las versiones evaluadas limitan la transferencia a otros proyectos. Los hallazgos respaldan una revisión inicial con criterios definidos. La validación del SGMC requiere volver a las fuentes del proyecto y consultar al rol responsable.

## Aplicación en la sesión S02

Los [fragmentos del PFC](../demo/entrada/fragmentos_PFC.md) sirvieron de contexto para elaborar un guion de entrevista semiestructurada para el Comité de crédito (P1). La [salida conservada](../demo/salida/salida_claude_2026-12-01.md) incluye nueve preguntas y diez requisitos candidatos, RC-01 a RC-10. El cotejo individual quedó documentado en una revisión posterior. El ajuste de privacidad sigue sin confirmarse. Las capturas conservadas son parciales.

Para una próxima corrida, se deben ocultar datos identificables, trabajar con el mínimo de contexto y conservar la trazabilidad de cada candidato. El chat requiere poca configuración técnica. La dificultad de la tarea está en redactar instrucciones con alcance claro, identificar el respaldo de cada propuesta y resolver dudas con el responsable del proceso.

## Declaración de apoyo de IA en esta ficha

Se usó ChatGPT mediante Codex para localizar y comparar fuentes, redactar y organizar borradores, editar LaTeX y revisar la coherencia con el registro S02. El modelo exacto de asistencia no se consigna en este registro. La comprobación de esta revisión incluyó cotejar los datos con el registro de Allan y consultar las publicaciones enlazadas. La validación de los requisitos con la organización queda pendiente.

## Lista de comprobación G1 y G2

La guía denomina G1 a referencias con datos incorrectos y G2 a afirmaciones sin respaldo.

| Criterio | Comprobación | Estado |
| --- | --- | --- |
| G1 | Reutilización de [7], [8] y [9] sin duplicar entradas. | Cumplido |
| G1 | Enlaces originales, DOI del artículo de revista, autores y datos editoriales. | Cumplido |
| G1 | Fecha de consulta de las fuentes en el registro. | Cumplido |
| G1 | Citas IEEE de los marcos resueltas en la compilación. | Cumplido |
| G2 | Fechas de lanzamiento y precios respaldados por Anthropic. | Cumplido |
| G2 | Modelo, esfuerzo, plan, modalidad, hora y sesión atribuidos al registro de Allan. | Cumplido |
| G2 | Diez candidatos respaldados por la salida conservada. | Cumplido |
| G2 | Diferenciación entre revisión sistemática, experimento y caso industrial. | Cumplido |
| G2 | Ajuste de privacidad aplicado en la cuenta de S02. | Pendiente |
| G2 | Cotejo documental posterior de los diez candidatos contra sus fuentes del PFC. | Cumplido |
| G2 | Facturación por API para la corrida S02. | No aplica |

Mensaje de coordinación pendiente: «Allan, ya cotejé el modelo, plan, modalidad, esfuerzo y horario con el registro S02. ¿Puedes confirmar qué ajuste de mejora del modelo estaba activo durante la corrida, si quedó registrado?»

## Ficha de Taiga y comparación

| Dato | Fuente | URL o evidencia | Consulta | Alcance y estado |
| --- | --- | --- | --- | --- |
| Lanzamiento y madurez | Kaleidos | https://www.kaleidos.net/blog/taiga-io-went-out-of-control | 02/12/2026 | El anuncio del 2 de octubre de 2014 relata el lanzamiento de esa semana. La ficha usa el año 2014. Verificado. |
| Uso académico y funciones | Guía de Koodariverstas, Xamk | https://xamkfi.github.io/Koodariverstas-wikiplatform/articles/General/Taiga.html | 02/12/2026 | Documenta uso en proyectos estudiantiles y explica Scrum, historias, backlog e incidencias. Verificado. |
| Planes y despliegue | Taiga | https://taiga.io/deployment-pricing-options/ | 02/12/2026 | Lista un plan gratuito y planes de pago. Enthusiast figura a 5 EUR al mes con facturación mensual. El plan de la cuenta del equipo no consta. |
| Licencia | Taiga-back | https://github.com/taigaio/taiga-back/blob/main/LICENSE | 02/12/2026 | El archivo de licencia de la rama principal del backend indica MPL 2.0. La ficha limita la afirmación a ese componente. Verificado. |
| Privacidad | Taiga | https://taiga.io/privacy-policy/ | 02/12/2026 | La política contempla la divulgación de información en proyectos públicos. La visibilidad y los permisos deben comprobarse en el proyecto. Verificado como política general. |
| Uso y versión del SGMC | Evidencias del equipo | [Inventario de capturas](../demo/README_demo.md) | 02/12/2026 | Se observan épica, historias y sprint. La versión de la instancia y el enlace individual RC–HU quedan sin acreditar. |
| Curva de aprendizaje | Comparación operativa del equipo | [Configuración y evidencia del SGMC](../demo/README_demo.md) | 02/12/2026 | Claude exige preparar instrucciones y verificar; Taiga exige acordar cómo ordenar y seguir el trabajo. Valoración cualitativa, sin medición de tiempos. |

El cotejo de Allan del 02/12/2026 es una revisión posterior. Distingue tres candidatos aceptados como borrador, tres corregidos, cero descartados y cuatro por confirmar. Los conteos históricos de la exposición siguen sin comprobarse y la revisión documental no equivale a validación con la organización.

El guion previo se registra como material de preparación con apoyo de Claude. El modelo, la fecha específica y el procedimiento de revisión de ese uso preparatorio no se pueden atribuir a la corrida S02 sin evidencia adicional. El apoyo de Codex se declara para la elaboración y revisión documental de esta ficha.
