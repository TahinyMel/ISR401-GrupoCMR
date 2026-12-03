# GA-EXP-01 · Técnicas de elicitación y herramientas de apoyo a la IR

Universidad Técnica Estatal de Quevedo. Asignatura Ingeniería de Requerimientos (ISR-401). Proyecto Fin de Curso: Sistema de Gestión de Microcréditos (SGMC). Integrantes: Chavarría Cuenca Tahiny Mel, Robinson Espinoza Jean Pierre y Mendoza Palma Allan Jeremy. La exposición se realizó el 2 de diciembre de 2026.

## Compilar desde un clon limpio

Se usa Tectonic con su bundle de LaTeX. El archivo principal es `main.tex` y el PDF se genera como `main.pdf`. El bundle proporciona Beamer, PGF, hyperref, Babel con español, Latin Modern, url, graphicx, array y el estilo BibTeX IEEEtran. Tectonic ejecuta las pasadas de BibTeX automáticamente. La primera ejecución puede descargar paquetes. Las capturas se leen del repositorio y ninguna se descarga durante la compilación.

```powershell
git clone https://github.com/TahinyMel/ISR401-GrupoCMR.git
cd ISR401-GrupoCMR/GA-SUM-02
tectonic --version
tectonic --keep-logs main.tex
```

Para comprobar que el PDF se regenera, mueve el PDF incluido fuera del clon de prueba antes del último comando. Abre el PDF nuevo y revisa que no haya citas indefinidas ni errores de desborde en `main.log`.

## Estructura

| Ruta | Función |
| --- | --- |
| `main.tex`, `main.pdf` | Fuentes de integración y presentación compilada. |
| `secciones/01_tecnicas.tex`, `notas_robinson.md` | Técnicas de elicitación y notas de Robinson. |
| `secciones/02_herramientas.tex`, `secciones/notas_mel.md` | Fichas de Claude y Taiga, comparación y trazabilidad de fuentes. |
| `secciones/03_demo_recomendacion.tex` | Demostración y recomendación integradas por Allan. |
| `secciones/00_declaracion_ia.tex` | Declaración de apoyo de IA. |
| `referencias.bib`, `refs_robinson.bib`, `secciones/refs_mel.bib`, `refs_allan.bib` | Bibliografía de la guía y bases del equipo, en estilo IEEE. |
| `demo/`, `figuras/` | Entrada anonimizada, instrucción, salida, registro, cotejo posterior y capturas. |
| `docs/` | Documentación de avances y auditoría de integración. |

## Estado y limitaciones

- La demostración se realizó en vivo el **2 de diciembre de 2026**, según el responsable. El video de respaldo exigido por la guía no se grabó por falta de tiempo. `video/` se conserva como ruta prevista por la estructura del proyecto y contiene únicamente `.gitkeep`.
- La corrida conservada de Claude es del **1 de diciembre de 2026 a las 23:00**. Se conservan [la entrada](demo/entrada/fragmentos_PFC.md), [la instrucción](demo/prompt.md), [la salida](demo/salida/salida_claude_2026-12-01.md) y [el registro de ejecución](demo/salida/registro_ejecucion.md).
- Hay ocho capturas de Claude y seis de Taiga. El [inventario de la demostración](demo/README_demo.md) indica qué acredita cada una. La versión de la instancia de Taiga y el ajuste de privacidad de Claude no constan.
- La [matriz de cotejo posterior](demo/verificacion/matriz_verificacion.md) revisa los diez candidatos. El registro histórico de la exposición, la matriz histórica y una salida independiente de la sesión en vivo no están disponibles. El PDF proyectado de 13 láminas fue aportado para cotejar esta edición Beamer. Véase la [auditoría](docs/AUDITORIA_FINAL.md) para las diferencias y correcciones.
- El vínculo entre requisitos candidatos e historias de Taiga sigue sin acreditarse. La validación de requisitos por la organización corresponde al PFC.
