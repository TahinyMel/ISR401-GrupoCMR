# Lista de comprobación de anonimización para publicación

**Objetivo:** determinar si un archivo puede incorporarse al repositorio público sin exponer datos personales, financieros, institucionales o metadatos identificables. La revisión se aplica al contenido visible, al texto extraíble, a los metadatos, a las imágenes y al historial de versiones.

**Regla de decisión:** una casilla sin revisar, una duda no resuelta o una exposición identificable implica **NO PUBLICAR**. La anonimización debe realizarse sobre una copia y comprobarse después de exportar el archivo final.

## 1. Personas y participantes

- [ ] **Nombres y apellidos.** Buscar en todo el documento nombres completos, iniciales, firmas tipográficas, menciones en encabezados, pies, comentarios y propiedades. Sustituir por el rol y el código autorizado (por ejemplo, `P1` o `P3`); no dejar el nombre en texto alternativo, notas o metadatos.
- [ ] **Roles y códigos.** Comprobar que los códigos P1/P3 se usan de forma consistente y que el rol publicado coincide con la fuente aprobada. No añadir un rol a un código si no está respaldado por el PFC.
- [ ] **Identificadores indirectos.** Revisar cargos únicos, ubicaciones muy específicas, fechas, horarios, turnos o descripciones que, combinados, permitan reconocer a una persona. Generalizar o suprimir el dato si no es imprescindible para la demostración.

**Comprobación concreta:** búsqueda de nombres y variantes en el texto extraído; inspección visual página por página; revisión de OCR en páginas escaneadas. Si aparece una persona identificable, reemplazarla por rol/código y repetir la búsqueda en el archivo exportado.

## 2. Cédulas e identificadores personales

- [ ] **Cédula, pasaporte, RUC personal, número de cuenta, identificador de cliente y códigos de expediente.** Buscar secuencias numéricas y alfanuméricas que puedan identificar a una persona o cuenta. En la entrada de esta demo no se admiten cédulas ni identificadores personales: suprimirlos por completo o usar `[DATO SUPRIMIDO]`.
- [ ] **Códigos internos.** Verificar que un código publicado sea un seudónimo de la demostración (P1/P3) y no un identificador real reutilizable en sistemas de la organización.

**Comprobación concreta:** buscar patrones numéricos de 10 a 13 dígitos y revisar manualmente cada coincidencia; comprobar también códigos impresos en tablas, QR, códigos de barras y capturas. No asumir que toda secuencia larga es inocua.

## 3. Montos y datos financieros

- [ ] **Montos y condiciones monetarias.** Revisar valores de crédito, cuotas, saldos, tasas, límites, garantías, ingresos, fechas de vencimiento y cualquier combinación que pueda asociarse a un participante. La entrada definida para esta demo no debe contener montos.
- [ ] **Datos financieros no numéricos.** Revisar referencias a cuentas, entidades financieras, operaciones o expedientes que permitan asociar una obligación con una persona.

**Comprobación concreta:** buscar símbolos y expresiones monetarias (por ejemplo, `$`, `USD`, `dólares`, `saldo`, `cuota`, `tasa`, `crédito`) y revisar el contexto. Suprimir los valores; no basta con ocultar el símbolo monetario.

## 4. Datos de contacto

- [ ] **Teléfonos y mensajería.** Buscar números móviles/fijos, extensiones, usuarios de mensajería y enlaces de contacto. Suprimirlos por completo.
- [ ] **Correos y dominios.** Buscar direcciones de correo, nombres de usuario y dominios internos que identifiquen a personas o a la organización. Sustituir o suprimir según corresponda.
- [ ] **Direcciones y geolocalización.** Revisar domicilios, coordenadas, ubicaciones de trabajo muy precisas, mapas, enlaces con parámetros de ubicación y códigos QR. Eliminar la información no necesaria.

**Comprobación concreta:** buscar `@`, `www`, `http`, prefijos telefónicos y patrones de números; inspeccionar hipervínculos, QR e imágenes. Confirmar que el texto extraído no conserva los datos eliminados visualmente.

## 5. Nombre de la organización

- [ ] **Razón social, nombre comercial y siglas.** Buscar el nombre en títulos, portadas, tablas, encabezados, pies, logotipos, capturas, nombres de archivo y metadatos. Sustituir por `organización estudiada`, salvo confirmación expresa de la responsable del PFC para utilizar otro nombre.
- [ ] **Identificación indirecta.** Revisar logotipos, direcciones, sucursales, dominios, nombres de productos internos y referencias que permitan deducir la entidad. Retirar o generalizar los elementos que la identifiquen.

**Comprobación concreta:** buscar el nombre y sus variantes en texto y metadatos; revisar cada página renderizada y cada imagen. No considerar anonimizado un archivo solo porque el nombre se sustituyó en el cuerpo principal.

## 6. Consentimiento informado firmado

- [ ] **Documento firmado.** No incorporar al repositorio público formularios firmados, escaneos, fotografías, firmas manuscritas, huellas, nombres de responsables ni datos de contacto del consentimiento.
- [ ] **Referencias al consentimiento.** Si el PFC menciona que existe un consentimiento, conservar únicamente una descripción general que no revele identidades ni reproduzca el documento firmado.
- [ ] **Adjuntos y evidencias.** Revisar que no se hayan incluido accidentalmente originales, copias parciales, anexos, miniaturas o capturas del consentimiento.

**Comprobación concreta:** revisar todos los archivos del paquete y las imágenes incrustadas; comparar el inventario de archivos con los autorizados para publicación. Si aparece un consentimiento firmado, retirar el archivo completo del conjunto público; no intentar publicarlo cubriendo únicamente la firma.

## 7. Metadatos de PDF

- [ ] **Propiedades del documento.** Revisar título, autor, asunto, palabras clave, creador, productor, fechas, ruta de origen y campos personalizados. Eliminar nombres personales, nombre real de la organización y rutas privadas.
- [ ] **Capas y contenido oculto.** Comprobar comentarios, anotaciones, adjuntos, formularios, capas opcionales, texto oculto, archivos incrustados y versiones incrementales que puedan conservar contenido eliminado.
- [ ] **Redacción irreversible.** Si se oculta información dentro de un PDF, aplicar una herramienta de redacción real y guardar una copia saneada. No utilizar rectángulos negros, resaltadores ni imágenes superpuestas como sustituto de la redacción.
- [ ] **Texto extraíble.** Extraer el texto del PDF final y buscar nuevamente los datos que se eliminaron. Inspeccionar también las páginas como imágenes para detectar texto escaneado o visible.

**Comprobación concreta:** ejecutar `pdfinfo archivo.pdf`, `exiftool -a -G1 -s archivo.pdf` y `pdftotext -layout archivo.pdf -`; revisar sus resultados y las páginas renderizadas. Repetir la inspección sobre el PDF final, no solo sobre el archivo de origen.

## 8. Documentos de oficina y otros formatos

- [ ] **Word/Writer.** Revisar autor, último editor, comentarios, control de cambios, texto eliminado, versiones, texto oculto, encabezados, pies, campos y propiedades personalizadas. Ejecutar el Inspector de documento y aceptar los cambios solo después de revisar el contenido.
- [ ] **Excel/Calc.** Revisar hojas ocultas, filas/columnas ocultas, comentarios, nombres definidos, fórmulas, conexiones, vínculos externos, propiedades, hojas de cálculo auxiliares y datos en caché de tablas dinámicas.
- [ ] **Presentaciones.** Revisar notas del orador, comentarios, diapositivas ocultas, texto fuera del lienzo, imágenes originales, propiedades y elementos maestros.
- [ ] **Archivos de texto, código y datos.** Revisar comentarios, rutas absolutas, nombres de usuario, tokens, claves, URLs privadas, archivos de configuración y cadenas de conexión.

**Comprobación concreta:** utilizar el Inspector de documento de la aplicación correspondiente; exportar una copia final y revisar tanto su contenido como sus propiedades. No confiar únicamente en la vista de edición.

## 9. Capturas de pantalla y material visual

- [ ] **Interfaz de Claude.** Antes de capturar, cerrar paneles y pestañas que muestren nombres, correos, historial, conversaciones ajenas, perfil, notificaciones o información de cuenta.
- [ ] **Contenido visible.** Revisar prompts, respuestas, nombres de archivos, rutas, miniaturas, avatares, marcadores, pestañas del navegador y cualquier texto que aparezca en segundo plano.
- [ ] **Anonimización visual.** Recortar o aplicar redacción irreversible a la imagen original y volver a abrir la imagen resultante para comprobar que no se puede recuperar el contenido oculto.
- [ ] **Identificación de evidencia.** Cada captura que se incorpore después de la ejecución debe indicar herramienta, versión y fecha reales. No completar esos datos por estimación.

**Comprobación concreta:** inspeccionar la imagen ampliada, ejecutar OCR si contiene texto y revisar sus metadatos EXIF. La captura no se publica hasta que la versión y fecha sean reales y el contenido esté saneado.

## 10. Archivos temporales, comentarios y versiones anteriores

- [ ] **Temporales y respaldos.** Excluir archivos `~$`, `.bak`, `.tmp`, borradores, exportaciones antiguas, archivos de recuperación y copias que conserven datos sin anonimizar.
- [ ] **Comentarios y revisiones.** Eliminar comentarios, notas privadas, sugerencias y control de cambios que revelen nombres o información descartada.
- [ ] **Contenido duplicado.** Buscar la misma información en anexos, archivos auxiliares, bibliografía, notas, README, logs y versiones exportadas.
- [ ] **Historial Git.** Revisar el diff y los archivos preparados para commit. Si un dato sensible ya fue publicado en un commit anterior, eliminarlo del archivo actual no borra el historial; detener la publicación y coordinar la limpieza del historial con quien administra el repositorio.

**Comprobación concreta:** revisar `git status --short`, `git diff --check`, `git diff --cached --name-only` y `git diff --cached`; buscar términos sensibles en los archivos que se van a versionar. Confirmar que solo se incluyan las rutas autorizadas.

## 11. Nombres de archivos y rutas

- [ ] **Nombres de archivo.** Utilizar nombres descriptivos y neutrales, por ejemplo `fragmentos_PFC.md` o `captura_claude_YYYYMMDD.png`. No usar nombres de participantes, cédulas, correos ni razón social.
- [ ] **Rutas y propiedades.** Revisar rutas absolutas, nombres de carpetas locales, nombres de usuario del sistema operativo y ubicaciones sincronizadas que puedan aparecer en logs, capturas o metadatos.
- [ ] **Enlaces y repositorios.** Comprobar que no se incluyan URLs privadas, identificadores de recursos restringidos, enlaces de acceso personal o tokens.

**Comprobación concreta:** revisar el nombre y la ruta de cada archivo en el listado del commit, además del contenido interno. Renombrar el archivo no sustituye la limpieza de metadatos ni de su contenido.

## 12. Comprobación final de publicación

- [ ] El archivo fue revisado en su formato editable y en la versión exportada que se publicará.
- [ ] Se buscaron nombres, cédulas, montos, contactos y el nombre de la organización en texto, OCR, imágenes y metadatos.
- [ ] No hay consentimientos firmados ni imágenes de firmas o documentos de identidad.
- [ ] Los roles y códigos P1/P3 son los únicos identificadores de participantes y están respaldados por la fuente.
- [ ] Las sustituciones no alteran el sentido del fragmento ni inventan información.
- [ ] Las capturas muestran herramienta, versión y fecha reales, sin datos de cuenta o conversaciones ajenas.
- [ ] No quedan comentarios, revisiones, adjuntos, archivos temporales, copias anteriores ni metadatos identificables.
- [ ] El nombre y la ruta del archivo no revelan información personal o institucional.
- [ ] El diff del commit contiene exclusivamente archivos autorizados y no incluye secretos ni datos sensibles.
- [ ] Otra persona revisó el archivo final y confirmó que las redacciones son irreversibles.

### Decisión

- **LISTO PARA PUBLICAR:** todas las comprobaciones aplicables están marcadas, no hay dudas pendientes y la copia final fue revisada.
- **NO PUBLICAR:** existe una casilla pendiente, una coincidencia sin resolver, un metadato identificable, una imagen dudosa o una redacción no irreversible. Corregir y repetir la revisión completa.
