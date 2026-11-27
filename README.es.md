# Hoja de trucos de tar

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftar--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tar-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tar-cheatsheet/pulls)

¿Te resulta útil? Dale una ⭐ y siéntete libre de abrir issues y pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · **Español** · [Português](README.pt.md)

Una página. Treinta entradas: crear y leer archivos; las opciones de compresión; extracción con control real (miembros sueltos, `-C`, `--strip-components`, los comodines propios de tar); las reglas de selección (el anclaje de `--exclude`, listas con `-T`/`-X`, el glob que tar se niega a hacer al crear); añadir, actualizar y copias incrementales con sus límites duros; permisos y propietarios al extraer; archivos sparse y enlaces; transmisión por tuberías y ssh; y el contrato de códigos de salida que dice si algo funcionó de verdad. Nada de folclore: cada entrada se **ejecutó de verdad** contra un árbol de pruebas — directorios anidados, enlaces simbólicos y duros, un archivo sparse de 64 MiB, archivos de otro usuario, modos setuid y de escritura universal — con GNU tar 1.35, más un archivo de 1,2 GiB que seguía creciendo mientras tar lo leía. Donde esta compilación sorprendió (varias veces), la hoja lo dice.

Documentación oficial: https://www.gnu.org/software/tar/manual/

## Para quién es

- Quien usa `tar -czvf` / `tar -xzvf` a diario pero choca con "Not found in archive" al extraer un solo archivo.
- Quien escribe scripts de copia: cómo funciona el archivo snapshot incremental, por qué al restaurar hay que repetir `-g`, y si el código de salida 1 cuenta como fracaso.
- Quien mueve archivos grandes: transmisión por tuberías, ssh directo, troceado con split y recomposición, y cómo verificar de verdad.
- Quien ya se quemó con permisos y propietarios: modos que cambian, dueños que cambian, el bit setuid que desaparece — qué es comportamiento por defecto y qué se puede cambiar.

## Cómo usarla

- **Imprímela y pégala en la pared**: una página, diseñada para imprimirse.
- **Guárdala en el teléfono** para restauraciones en producción.
- **Úsala como índice**: las treinta entradas cubren el conjunto de trabajo diario de tar — 6 de creación e inspección, 7 de extracción con control, 5 de selección, 4 de añadir/actualizar/incremental, 4 de permisos, propietarios y archivos especiales, 4 de tuberías, remoto y verificación.

## Pruébalo en 30 segundos

```bash
tar --version                  # confirma primero la versión (entorno verificado: GNU tar 1.35)
mkdir demo && echo hi > demo/a.txt
tar -czvf demo.tar.gz demo/    # crear
tar -tzvf demo.tar.gz          # lista primero los nombres: casi todo error de extracción nace ahí
```

## La combinación de oro

```bash
tar -tf backup.tar.gz | grep 'el-archivo-que-buscas'   # comprueba el nombre exacto del miembro antes de extraer
```

## Qué incluye

| Sección | Entradas | Contenido |
|---|---|---|
| 🧱 Creación e inspección | 6 | Archivo simple, gzip, bzip2/xz/zstd, -tf frente a -tvf, buscar con lista+grep, --diff |
| 📦 Extracción con control | 7 | Rutas absolutas desactivadas, nombre exacto y la trampa del ./, -C, --strip-components, comodines de tar, las tres políticas de sobrescritura, -O a stdout |
| 🎯 Selección | 5 | --exclude con y sin barra (dos anclajes), listas -T/-X, --newer-mtime, tar no hace glob al crear |
| 🔁 Añadir, actualizar, incremental | 4 | -r y la regla del último gana, -u, --listed-incremental y su trampa al restaurar, -A y --delete |
| 🔐 Permisos, propietarios y especiales | 4 | umask y -p, root restaura dueños y --no-same-owner, --sparse, enlaces simbólicos/duros y -h |
| 🌐 Tuberías, remoto y verificación | 4 | -f - en flujo y la forma ssh, split y recomposición con cat, la verificación honesta sin checksums, tabla de códigos de salida y fallos |
| **Total** | **30** | |

## Por qué estas 30

1. **"Not found in archive" es el caso nº 1 de tar.** El archivo está dentro, pero su nombre guardado es `./hello.txt` o `project/sub/notes.txt`, y pedirlo por el nombre corto sale con código 2. Esta hoja midió el prefijo `./`, la coincidencia exacta y el rescate con `--wildcards`, uno por uno.
2. **Restaurar un incremental sin `-g` resucita los archivos borrados.** La semántica del snapshot solo se aplica si al extraer también pasas `-g`; el experimento de control lo demuestra: con `-g` el borrado se respeta, sin él el archivo vuelve. Es el accidente de datos más silencioso de los scripts de copia.
3. **Salir con 0 no prueba que el archivo esté completo.** Un tar simple truncado dentro del relleno de bloques cero del final sale con 0 y solo un aviso de "lone zero block"; el corte en mitad de un miembro es el que da el 2. La hoja convierte los códigos 0/1/2 en una tabla de casos medidos.
4. **Un archivo comprimido es de solo lectura.** `-r`, `-u` y `--delete` responden "Cannot update compressed archives" (código 2); los comodines de tar cruzan `/` al coincidir, y `--exclude` con barra y sin barra son dos reglas de anclaje distintas. Nada de esto se aprende memorizando opciones: sale de ejecutarlas.

## Se aceptan PR

¿Encontraste un error o un caso que vale la pena añadir? Abre un issue o un PR. Antes de enviar un comando, ejecútalo de verdad y anota tu versión de `tar --version`: esta hoja solo imprime lo que se ha ejecutado.

## Más hojas del mismo autor

- [Hoja de trucos de lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 afirmaciones verificadas
- [Hoja de trucos de grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 afirmaciones verificadas
- [Hoja de trucos de awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 afirmaciones verificadas
- [Hoja de trucos de find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 afirmaciones verificadas
- [Hoja de trucos de systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 afirmaciones verificadas
- [Hoja de trucos de kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 afirmaciones verificadas
- [Hoja de trucos de tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 afirmaciones verificadas
- [Hoja de trucos de expresiones regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 afirmaciones verificadas
- [Hoja de trucos de jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 afirmaciones verificadas
- [Hoja de trucos de curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 afirmaciones verificadas
- [Hoja de trucos de Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 afirmaciones verificadas
- [Hoja de trucos de ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 afirmaciones verificadas
- [Hoja de trucos de Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 afirmaciones verificadas
- [Hoja de trucos de SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 afirmaciones verificadas
- [Hoja de trucos de SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 afirmaciones verificadas
- [Hoja de trucos de Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 afirmaciones verificadas

## Licencia

MIT © 2026 Guangyi Zhao

---

📬 Discusión y avisos de nuevas hojas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (nuevas hojas, correcciones y votaciones de temas)
