# GA-EXP-01 · Base Beamer del SGMC

La presentación está en `GA-SUM-02/main.tex`. Se usa Tectonic porque ejecuta las pasadas de LaTeX y BibTeX necesarias en un solo comando y obtiene los paquetes de su distribución. La primera compilación puede requerir conexión para descargar recursos.

## Compilar desde cero

Con Git y Tectonic disponibles en el PATH, ejecuta desde el directorio donde quieras crear el clon.

```powershell
git clone https://github.com/TahinyMel/ISR401-GrupoCMR.git
cd ISR401-GrupoCMR/GA-SUM-02
tectonic --version
tectonic --keep-logs main.tex
```

Ejecuta el clon remoto después de publicar esta carpeta. El resultado queda en `GA-SUM-02/main.pdf`. Para comprobar la regeneración, renombra el PDF del clon antes de compilar y abre el PDF nuevo. Revisa `main.log` si falta un archivo, hay referencias sin resolver o aparece una caja desbordada.

Dependencias de TeX: clase Beamer y sus dependencias (PGF y hyperref), Babel con español, Latin Modern, url y estilo bibliográfico IEEEtran. Tectonic usa su bundle para resolverlas.

## Referencias

Las claves `guia01` a `guia10` corresponden a las entradas de las páginas 10 y 11 de la guía oficial. IEEEtran numera por orden de primera cita. La lista inicial de `\nocite` en `main.tex` conserva la numeración de la guía.
