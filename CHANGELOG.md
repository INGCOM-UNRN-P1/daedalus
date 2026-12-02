# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **cli**: agregar opción --sanitize con ASan y UBSan (`de0b0c2`)
- **cli**: soportar --explain-first y telemetría local opcional por cohorte (`7d1981e`)
- **api**: exponer compilar_archivos y traducir en el paquete raíz (`39c7502`)
- **diagnosticos**: leer línea, columna y flag del SARIF de GCC (ola R2) (`4f147fb`)
- **json**: archivo relativo, explicación en cada hallazgo y translate con el sobre común (`2f98e39`)
- **compilar**: flags de la actividad, compilación aislada en nostromo y reintento sin sanitizers (N-RIPLEY-03) (`426b880`)
- **traduccion**: especificador correcto en -Wformat y cabecera de la declaración implícita (QoL #183, #174) (`18f9c3b`)
- **json**: hallazgos en la taxonomía común del ecosistema (`b4db9fa`)
- **diagnosticos**: errores del enlazador traducidos y opción --primer-error (`ddfd161`)
- **pista**: modo pista para evaluaciones, sin la línea ni la corrección (revisión 05 §3) (`a48c91f`)

### Cambiado

- **sarif**: delegar parseo SARIF en yutani.sarif con fallback local (`3949e37`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`95b2942`)

### Corregido

- **catalogo**: reconocer el sentido de la conversión entre entero y puntero (`17b3600`)
- **compilador**: fijar el idioma de gcc y ld para que las reglas reconozcan sus mensajes (`b7b0ef2`)
- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`e9ce639`)
- **translator**: reconocer los diagnósticos de gcc con rutas de Windows (N-ECO-22) (`7018e7d`)
- **cli**: un archivo que no existe es un error de uso en todos los comandos (N-ECO-18) (`f23af01`)
- **translate**: rechazar un archivo de log que no existe en lugar de leer la entrada estándar (N-DAEDALUS-01) (`46b9a59`)

### Documentación

- **readme**: sincronizar referencia generada de comandos (`7bdefde`)
- **readme**: actualizar información de contacto (`46984ac`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`a977980`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`0ef7e13`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`126ea83`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`c2c589b`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`11bba0f`)
- **deps**: actualizar URL de yutani a INGCOM-UNRN (`c75afed`)
- **sarif**: contemplar el .exe que gcc agrega en Windows (`0cd017c`)
- **windows**: tope de 20 minutos para el job de Windows (`03a5b32`)
- **deps**: subir yutani a 6f95ad9 (yutani.ia) (`3c0f062`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`781cbb4`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`1f68c6e`)
- **imports**: quitar los imports sin usar y exigirlo en el CI (ruff F401, N-ECO-08) (`e8c94e8`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`0d3da51`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`9cefe64`)
- **windows**: el job de Windows pasa a ser bloqueante (N-ECO-10) (`1436430`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`8c2959b`)
- probar en Windows con MSYS2 UCRT64, por ahora como informativo (N-ECO-10) (`97af4c7`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`1f39ca0`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`b8d27fe`)
- incorporar manual de uso integral y referencia tecnica (daedalus) (`cd3eb99`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`45cdf15`)
