- **Alumno:** Islem Benbeztout
- **Bloque:** Bloque 1 — Entorno[1].
- **Fase / ejercicio:** 0120.1_1 — Actualización de material del Bloque 1 (Edición Cole)[1].
- **Fecha de inicio:** 26/11/2026
- **Fecha de entrega:** 27/11/2026

---


## **🎯 Qué se pedía**

**El objetivo de la tarea consistía en sustituir por completo el repositorio viejo del Bloque 1 por el repositorio actualizado del profesor**[2]**.** Para ello, se debía crear un repositorio nuevo a partir de la plantilla (_Use this template_)[3], clonarlo localmente asegurando el nombre de carpeta `B1_Entorno`[4] y documentar la práctica mediante un vídeo y la bitácora[1].

## **⌨️ Comandos y pasos importantes**

- `cd ~` — Cambia al directorio personal del usuario antes de clonar[4].
- `git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno` — Clona el repositorio remoto asignando obligatoriamente a la carpeta local el nombre `B1_Entorno`[4].
- `ls` — Lista el contenido del directorio para comprobar que existen las tres carpetas de laboratorio (`B1_Lab_VirtualBox`, `B1_Lab_HyperV` y `B1_Lab_Comun`)[5].
- `git log --oneline -1` — Muestra el último commit registrado para confirmar la fecha `2026-11-26`[5].
- `git push` — Sube la entrada de bitácora y los cambios al repositorio remoto en GitHub[6].

## **🛠️ Qué he hecho**

1. **Revisión previa:** Comprobé el contenido de mi repositorio antiguo en GitHub para confirmar que no tuviese apuntes o capturas personales sin guardar[7].
2. **Borrado remoto:** Accedí a la configuración de GitHub (`Settings` -> `Danger Zone` -> `Delete this repository`) y eliminé el repositorio viejo escribiendo su nombre completo[7].
3. **Eliminación local:** Cerré VS Code y las terminales activas para eliminar la carpeta local `B1_Entorno` del equipo[3].
4. **Creación con plantilla:** Entré en el repositorio del profesor, usé la opción **Use this template** -> **Create a new repository**, lo configuré como público y le asigné el nombre `bloque-1-entorno`[3][7].
5. **Clonado local:** Ejecuté en Git Bash las órdenes para clonar la plantilla agregando el parámetro obligatorio `B1_Entorno`[4].
6. **Comprobación:** Verifiqué la estructura mediante `ls` y el commit con `git log --oneline -1` asegurando la presencia de las tres carpetas y la fecha `2026-11-26`[5].
7. **Bitácora y push:** Creé el archivo `b1-actualizacion-material-cole.md` en la ruta de apuntes `00_Apuntes/Trimestre_N/B1_Entorno/`, respondí a las preguntas y subí la entrega ejecutando `git push`[6][8].

## **🚩 Qué me ha fallado y cómo lo he resuelto**

**Nada.** (En caso de que el sistema indique que la carpeta está en uso al borrarla localmente, se soluciona cerrando VS Code y las ventanas de Git Bash[3]).

## **🤔 Respuestas a las preguntas**

1. **¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?** El repositorio contiene `B1_Lab_VirtualBox/` (almacena las fichas B1.14a-c y las tres opciones de B1.16a para VirtualBox), `B1_Lab_HyperV/` (almacena B1.15a-b y las dos opciones de B1.16a para Hyper-V) y `B1_Lab_Comun/` (contiene B1.16b-g y el chuletario válido para cualquier hipervisor)[9].
2. **¿Por qué el segundo argumento de git clone es obligatorio? ¿Qué habría pasado sin él?** Es obligatorio porque especifica que la carpeta local debe llamarse `B1_Entorno`[4]. Sin este argumento, la carpeta tomaría el nombre predeterminado (`bloque-1-entorno`), lo que provocaría incoherencias en las rutas y comandos del resto del curso[4][10].
3. **¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub? Explícalo con tus palabras.** **El borrado del repositorio en GitHub no se puede deshacer de ninguna forma, ya que GitHub no ofrece copia de seguridad ni papelera para repositorios eliminados**[3][7]**.** El borrado de la carpeta local es una acción sobre el disco del equipo[3].
4. **¿Con qué comando compruebas que estás en la versión nueva y no en la vieja? ¿Qué tiene que decir la respuesta?** Se comprueba ejecutando `git log --oneline -1`, y la respuesta debe devolver un commit con la fecha `2026-11-26`[5]. También se comprueba con `ls` para verificar la existencia de las tres carpetas de laboratorio[5].
5. **¿Qué es Use this template y en qué se diferencia de un fork? ¿Por qué aquí no se hace fork?** _Use this template_ genera una copia propia e independiente del repositorio a partir de una plantilla[3][9]. Se diferencia de un _fork_ en que este último se mantiene enlazado al repositorio original y arrastra todo su historial previo[9]. En este laboratorio no se hace fork para tener un repositorio propio sin arrastrar el historial anterior[9].
6. **¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?** Revisé el contenido antes de borrar y, en caso de haber tenido notas personales o imágenes, las copié previamente a la carpeta de apuntes (`apuntes-sor-t1` o `00_Apuntes/Trimestre_N/B1_Entorno/`)[7].

## **🔗 Enlaces**

- **Vídeo de esta fase:** https://youtu.be/SxH5l48s3Jg
- **Playlist:** https://youtube.com/playlist?list=PLQFBQ1NIrBuk&si=CACGNbNRE9IrU8i8
-

## **💭 Dudas / a repasar**

- Revisar cuál de las cuatro opciones (A, B, C o D) de la práctica **B1.16a** es la adecuada según los recursos de hardware del equipo