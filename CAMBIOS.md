# Cambios de JMM Shell

## 0.7.5
Los avisos de versión nueva llegan en minutos, no al día siguiente.

**Mejorado**
- Busca versiones nuevas al abrir la terminal y cada 15 minutos mientras la usas. Antes lo hacía una vez al día.
- También avisa dentro de Antigravity sin tener que reiniciarlo. Cada versión se anuncia una sola vez; el botón **Actualizar** se queda a la vista.
- Casi no gasta: cada búsqueda descarga menos de 1 KB.

## 0.7.4
Corrige el rayo del prompt y el estado de Antigravity IDE en la configuración.

**Corregido**
- En Antigravity, el rayo del prompt salía como un cuadrito en las PC sin una Nerd Font. Ahora se ve siempre.
- La configuración decía "No está instalado" aunque la terminal ya funcionara dentro de Antigravity.
- La terminal de Antigravity se pone al día con cada actualización, aunque no se sepa dónde está instalado el editor.
- Encuentra Antigravity IDE en más sitios, también si una actualización suya quedó a medias.

**Nuevo**
- Botón **Elegir** para señalar Antigravity IDE a mano, por si no aparece solo.

## 0.7.3
Tu personaje de JMM Desktop reacciona a más comandos.

**Mejorado**
- Celebra siempre lo que compilas, instalas o subes (`git commit`, `git push`, cargo, npm, python, docker, flutter…), aunque termine rápido. Antes el comando tenía que durar más de 10 segundos.
- Los demás comandos cuentan desde los 5 segundos.
- Ya no reacciona a los que solo miran algo, como `git status` o `npm list`.
- Al pulsar su aviso se abre la ventana donde estaba el comando, también si es Antigravity.

**En esta página**
- Explicación completa del programa, con capturas.

## 0.7.2
JMM Shell se conecta con tu personaje de JMM Desktop.

**Nuevo**
- Si tienes abierto el personaje, celebra cuando termina un comando largo y te avisa si uno falla. Funciona en PowerShell y bash, en pestañas nuevas.
- Se apaga en Configuración → Otros programas.

**Privacidad**
- El personaje solo recibe el nombre del programa, si salió bien y cuánto tardó. Nunca el comando completo, y nada sale de tu PC.

## 0.7.1
Nuevo apartado de Información en la configuración.

**Nuevo**
- **Configuración → Información** reúne lo que conviene saber: qué cambios se ven solo en pestañas nuevas, qué versión de PowerShell piden las sugerencias, cuánta memoria gastan, sus atajos y dónde están tus archivos.

## 0.7.0
Configuración renovada, con historial y sugerencias de comandos.

**Nuevo**
- **Historial y sugerencias** mientras escribes en PowerShell 7: lo que ya usaste y comandos conocidos de git, docker, npm, artisan y más. Las sugerencias necesitan PowerShell 7.4 o posterior.
- Se muestran en lista o en gris a continuación. F2 cambia de una forma a otra.
- Puedes añadir tus propios comandos, y apagar el historial o las sugerencias por separado.
- **Buscador** en la configuración: escribe y encuentra cualquier opción.

**Mejorado**
- La configuración se divide en secciones, con un menú a la izquierda que se adapta a ventanas estrechas.

## 0.6.2
Se corrige la importación de carpetas de fondos.

**Corregido**
- Ya se puede añadir una carpeta completa de fondos, con sus subcarpetas. También arrastrándola a la configuración.
- Las imágenes repetidas no se duplican, y las que se llaman igual pero son distintas se guardan las dos.

**Mejorado**
- Puedes elegir varias imágenes a la vez.
- Al terminar dice cuántos fondos se añadieron y cuántos archivos no eran imágenes.

## 0.6.1
Comparte tus fondos, y mejor detección de Antigravity.

**Nuevo**
- **Carpeta de fondos propia:** las imágenes y GIF que dejes ahí salen en la biblioteca.
- **Compartir mis fondos** los guarda en un .zip para pasárselo a alguien, que solo tiene que arrastrarlo a su configuración.
- El nombre de la aplicación en la barra de título y un icono de color para cada tipo de shell.

**Corregido**
- Encuentra Antigravity IDE aunque no esté en la carpeta habitual.
- Si solo tienes Antigravity 2, que no trae editor, lo explica y ofrece descargar Antigravity IDE.

## 0.6.0
Primera versión publicada.

- Pestañas y paneles con PowerShell, CMD, Git Bash, WSL y Nushell.
- El mismo prompt en todas las shells, con la rama de git, y `cd` a carpetas con espacios sin comillas.
- Más de veinte temas, y fondos con efectos, imágenes o GIF.
- Configuración dentro de la propia ventana.
- Integración con Antigravity IDE y RustyFiles.
- Actualizaciones con firma digital, que se instalan desde la terminal.
