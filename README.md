<h1 align="center">JMM Shell</h1>
<p align="center">Una terminal para Windows, ligera y a tu gusto: temas, fondos animados, pestañas y paneles.<br>
También va dentro del panel de Antigravity IDE.</p>
<p align="center"><b><a href="https://github.com/MesonesJhon/JMM-Shell/releases/latest/download/JMM-Shell.zip">Descargar la última versión</a></b></p>

![Dos paneles con un fondo animado](imagenes/paneles.png)

## Instalar

1. Descarga [**JMM-Shell.zip**](https://github.com/MesonesJhon/JMM-Shell/releases/latest/download/JMM-Shell.zip) y extrae el archivo.
2. Doble clic en `instalar.bat`. Queda en el menú Inicio, sin permisos de administrador.

Necesita Windows 10 (1809 o posterior) u 11 de 64 bits.

> El programa no lleva un certificado de pago, así que puede salir "Windows protegió su PC", y algún antivirus puede apartarlo por no conocerlo.
> Descárgalo solo de esta página. Si tu antivirus lo detecta, no lo desactives: repórtaselo como falso positivo.

## Qué hace

- **Todas tus shells en un sitio:** PowerShell, CMD, Git Bash, WSL y Nushell, con el mismo diseño de prompt y la rama de git a la vista.
- **Pestañas y paneles** para ver varias a la vez.
- **Más de veinte temas**, la fuente que quieras y fondos: efectos animados, tus imágenes y GIF, o los de JMM Desktop.
- **`cd Mi carpeta`** funciona sin comillas en PowerShell y bash, aunque el nombre tenga espacios.
- **Sin tocar lo tuyo:** no cambia tu `$PROFILE` ni tu `.bashrc`.

### Sugerencias mientras escribes

![Sugerencias de comandos](imagenes/sugerencias.png)

Propone comandos que ya usaste y otros conocidos de git, docker, npm y más, en lista o en gris a continuación. Puedes agregar los tuyos y apagarlo
cuando quieras. Las sugerencias necesitan PowerShell 7.4 o posterior.

### Todo se configura con el ratón

![La configuración](imagenes/ajustes.png)

**Ctrl+,** abre la configuración. Los cambios se ven al momento y se guardan con **Guardar cambios**. Quien lo prefiera puede editar
`%APPDATA%\JMM Shell\config.toml`.

## Atajos

| Atajo | Acción |
|---|---|
| Ctrl+Shift+T / N | Pestaña / ventana nueva |
| Ctrl+Shift+P | Elegir otra shell |
| Ctrl+Tab, Ctrl+1…8 | Cambiar de pestaña |
| Ctrl+Shift+D / E | Dividir a la derecha / abajo |
| Alt+flechas | Ir a otro panel |
| Alt+Shift+flechas | Cambiar el tamaño del panel |
| Ctrl+Shift+W | Cerrar panel o pestaña |
| Ctrl+C / Ctrl+V | Copiar si hay selección (si no, interrumpir) / pegar |
| Ctrl+Shift+F | Buscar en lo que ya salió |
| Ctrl + / − / 0 | Tamaño de letra |
| Ctrl+clic | Abrir un enlace |
| F11 | Pantalla completa |

## Dentro de otros programas

En **Configuración → Otros programas**:

- **Antigravity IDE:** agrega una pestaña JMM Shell a su panel de abajo, con tu tema, fuente y fondo. Ctrl+J la muestra y la oculta. Si no lo encuentra, pulsa **Elegir** y señala su acceso directo.
- **RustyFiles:** su botón de terminal abre JMM Shell en esa carpeta.
- **[JMM Desktop](https://github.com/MesonesJhon/JMM-Desktop):** tu personaje celebra cuando sale bien lo que compilas o subes y te avisa si falla. Solo
  recibe el nombre del programa (y, con git, la acción), si salió bien y cuánto tardó.

## Actualizaciones

Al abrirla, y cada 15 minutos mientras la usas, mira si hay una versión nueva en esta página y te lo dice; la instalas tú con un clic. Antes comprueba su **firma digital** (Ed25519): si no la
hizo el autor, no la instala. Las ventanas abiertas siguen con la versión anterior hasta que las cierres. Se puede apagar en la configuración.

Lo que cambió en cada versión está en [CAMBIOS.md](CAMBIOS.md).

## Cómo funciona por dentro

Está escrita en Rust. Abre cada shell con ConPTY, el mecanismo que Windows ofrece para las terminales, e interpreta lo que responde con el motor de
[Alacritty](https://github.com/alacritty/alacritty). Dibuja el texto ella misma y repinta solo las franjas que cambian. En Antigravity, la
extensión dibuja con [xterm.js](https://xtermjs.org) y pide las shells al mismo programa.

## Privacidad

Sin cuentas, anuncios ni estadísticas. Solo se conecta a internet para buscar y descargar versiones en GitHub. Lo que hagan tus comandos es cosa de ellos.

## Límites actuales

- No muestra ligaduras tipográficas ni imágenes dentro de la terminal.
- Los videos no sirven como fondo.
- Una pestaña nueva abre la carpeta inicial, no la de la pestaña anterior.

## Uso y licencias

JMM Shell es de [@MesonesJhon](https://github.com/MesonesJhon). Es gratis para uso personal; no está permitido venderla sin permiso. El código no es público. Usa
`alacritty_terminal` (Apache-2.0) y xterm.js (MIT).
