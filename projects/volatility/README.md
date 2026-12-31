# Análisis forense de memoria RAM con Volatility 2 y 3

**Autor:** Borja García Dévora · Curso de Especialización en Ciberseguridad en Tecnologías de la Información · Módulo de Análisis Forense Informático · Curso 2024-2025

> Práctica académica realizada con evidencias de laboratorio.

## Índice

1. [Resumen](#resumen)
2. [Metodología y herramientas](#metodología-y-herramientas)
3. [Caso 1: intrusión en Windows 7 (Volatility 2.6)](#caso-1-intrusión-en-windows-7-volatility-26)
4. [Transición: de Volatility 2 a Volatility 3](#transición-de-volatility-2-a-volatility-3)
5. [Caso 2: Windows 10 (Volatility 3)](#caso-2-windows-10-volatility-3)
6. [Conclusiones](#conclusiones)

## Resumen

Analizo dos volcados de memoria. En el primero reconstruyo una intrusión: un script VBS lanza un ejecutable que abre una conexión con el atacante. En el segundo, un sistema Windows 10, la versión 2.6 de Volatility apenas da resultados y paso a Volatility 3.

| | Caso 1 | Caso 2 |
| --- | --- | --- |
| Evidencia | `Triage-Memory.mem` | `DESKTOP-D2TQM9G-20231214-064351.dmp` (1 GB) |
| Sistema | Windows 7 SP1 x64 | Windows 10 x64 (build 19041) |
| Herramienta | Volatility 2.6 | Volatility 3 (2.12.0) |
| Fecha de captura (UTC) | 22/03/2019 05:46 | 14/12/2023 06:44 |

## Metodología y herramientas

El análisis de memoria permite recuperar información que no siempre queda en disco: procesos en ejecución, conexiones de red, líneas de comandos o contenido de aplicaciones.

1. **Identificación** de la evidencia y del sistema operativo.
2. **Análisis** de procesos, red, memoria y sistema de archivos.
3. **Correlación** de los hallazgos.
4. **Documentación** de comandos y resultados.

Herramientas: Volatility 2.6 y 3, PowerShell (`Get-FileHash`, `Select-String`) y Strings de Sysinternals.

## Caso 1: intrusión en Windows 7 (Volatility 2.6)

### Cadena del ataque

```mermaid
flowchart LR
    A["wscript.exe (5116)<br>vhjReUDEuumrX.vbs"] --> B["UWkpjFjDzM.exe (3496)"]
    B --> C["10.0.0.106:4444"]
    B --> D["cmd.exe (4660)"]
```

| Hora (UTC, 22/03/2019) | Evento |
| --- | --- |
| 05:35:32 | Arranca `wscript.exe` |
| 05:35:33 | Se crea `UWkpjFjDzM.exe`, hijo del anterior |
| 05:35:36 | El ejecutable abre `cmd.exe` |
| 05:46:00 | Captura de la memoria |

### 1.1 Identificación de la evidencia

**Hash SHA-1:** `C95E8CC8C946F95A109EA8E47A6800DE10A27ABD`

![SHA-1](img/caso1-sha1.png)

**Perfil:** `Win7SP1x64`. `imageinfo` lo sugiere y el campo *Image Type (Service Pack)* vale 1.

![imageinfo](img/caso1-imageinfo.png)

### 1.2 Procesos y red

**PID de `notepad.exe`:** 3032

![notepad](img/caso1-notepad.png)

**Proceso hijo de `wscript.exe`:** `UWkpjFjDzM.exe`. Localizo el PID del padre (5116) y filtro por él.

![wscript](img/caso1-wscript.png)

**IP de la máquina:** `10.0.0.101`

![netscan](img/caso1-netscan.png)

**IP del atacante:** `10.0.0.106`, puerto 4444, con la conexión establecida desde el PID 3496.

![atacante](img/caso1-atacante.png)

**PID infectado (sesión de Meterpreter):** 3496. Además, es el padre de `cmd.exe` (4660).

![cmd](img/caso1-cmd.png)

### 1.3 Análisis del malware

**Script VBS:** `vhjReUDEuumrX`, ejecutado desde `%TEMP%`.

![vbs](img/caso1-vbs.png)

**MD5 del ejecutable:** `690EA20BC3BDFB328E23005D9A80C290`. Lo extraigo con `procdump -p 3496` y calculo el hash. Microsoft Defender lo detectó como amenaza.

![procdump](img/caso1-procdump.png)
![md5](img/caso1-md5.png)

### 1.4 Memoria, credenciales y artefactos

**Proceso relacionado con `VCRUNTIME140.dll`:** `OfficeClickToR` (PID 1136). Otras aplicaciones de Office e Internet Explorer cargan otra copia de la librería.

![vcruntime](img/caso1-vcruntime.png)

**Hash LM de Bob:** `aad3b435b51404eeaad3b435b51404ee`. Es el valor de LM vacío o no almacenado. El hash NT que aparece a continuación (`31d6cfe0...`) corresponde a una contraseña vacía.

![hashdump](img/caso1-hashbob.png)

**Nodo VAD `0xfffffa800577ba10`:** `PAGE_READONLY`.

![vad 1](img/caso1-vad1.png)

**Nodo VAD de `0x00000000033c0000` a `0x00000000033dffff`:** `PAGE_NOACCESS`.

![vad 2](img/caso1-vad2.png)

**Programa ejecutado el 07/03/2019 23:06:58 UTC según ShimCache:** `Skype.exe`.

![shimcache](img/caso1-shimcache.png)

**Contenido relacionado con el Bloc de notas:** `flag<REDBULL_IS_LIFE>`. Vuelco la memoria del PID 3032, extraigo las cadenas con Strings y busco "Notepad", ya que el volcado contiene mucha información ajena al texto escrito.

![memdump](img/caso1-memdump.png)
![strings](img/caso1-strings.png)
![flag](img/caso1-flag.png)

**Nombre corto del registro MFT 59045:** `EMPLOY~1.XLS` (`EmployeeInformation.xlsx`, en la carpeta de documentos de Bob).

![mftparser](img/caso1-mftparser.png)
![registro 59045](img/caso1-mft59045.png)

### Indicadores de compromiso

| Tipo | Valor |
| --- | --- |
| Script | `vhjReUDEuumrX.vbs` |
| Ejecutable | `UWkpjFjDzM.exe` |
| MD5 | `690EA20BC3BDFB328E23005D9A80C290` |
| IP y puerto del atacante | `10.0.0.106:4444` |

| Técnica MITRE ATT&CK | Observación |
| --- | --- |
| T1059.005 (Visual Basic) | Ejecución del script con `wscript.exe` |
| T1059.003 (Windows Command Shell) | `cmd.exe` lanzado por el malware |
| T1095 (Non-Application Layer Protocol) | Conexión TCP de la sesión de Meterpreter |

## Transición: de Volatility 2 a Volatility 3

En el caso anterior, Volatility 2.6 respondió a todas las preguntas sobre un Windows 7. Con un volcado de Windows 10 la situación cambia: `imageinfo` propone perfiles, pero muchos plugins no funcionan con ellos.

![imageinfo sobre Windows 10](img/caso2-imageinfo-v2.png)

Volatility 3 no usa perfiles: identifica el sistema y carga las tablas de símbolos correspondientes. Por eso continúo el análisis con ella.

| Tarea | Volatility 2 | Volatility 3 |
| --- | --- | --- |
| Identificar el sistema | `imageinfo` | `windows.info` |
| Procesos | `pslist`, `pstree` | `windows.pslist`, `windows.pstree` |
| Red | `netscan` | `windows.netscan` |
| Línea de comandos | `cmdline` | `windows.cmdline` |
| Archivos en memoria | `filescan` | `windows.filescan` |

## Caso 2: Windows 10 (Volatility 3)

### 2.1 Información del sistema

```powershell
python .\vol.py -f .\DESKTOP-D2TQM9G-20231214-064351.dmp windows.info
```

![windows.info](img/caso2-info.png)

| Campo | Valor | Significado |
| --- | --- | --- |
| Kernel Base | `0xf8047a81e000` | Dirección base del núcleo |
| DTB | `0x1aa000` | Base de las tablas de páginas, usada para traducir direcciones |
| Is64Bit / IsPAE | True / False | Sistema de 64 bits; no usa el modo PAE de 32 bits |
| memory_layer | WindowsCrashDump64Layer | El archivo es un *crash dump* de 64 bits |
| Major/Minor | 15.19041 | Build 19041 |
| NtMajorVersion | 10 | Windows 10 |
| KeNumberProcessors | 1 | Un procesador |
| SystemTime | 2023-12-14 06:44:03 UTC | Momento de la captura |
| PE TimeDateStamp | 1977 | En binarios de Windows 10 este campo no siempre es una fecha real |

### 2.2 Procesos, archivos y red

`windows.pslist` muestra nombre, PID, PPID, hilos y horas de inicio y fin.

![pslist](img/caso2-pslist.png)

`windows.filescan` localiza objetos de archivo presentes en memoria.

![filescan](img/caso2-filescan.png)

`windows.netscan` muestra la actividad de red.

![netscan](img/caso2-netscan.png)
![netscan, conexiones](img/caso2-netscan2.png)

### 2.3 Línea de investigación

En la salida de `netscan` destaca una conexión **establecida** dentro de la red local:

| Proceso | PID | Origen | Destino | Inicio (UTC) |
| --- | --- | --- | --- | --- |
| `appcredenciale` (nombre truncado) | 376 | `192.168.0.46:49815` | `192.168.0.45:1978` | 06:34:12 |

Por sí sola no demuestra actividad maliciosa. Los siguientes pasos serían revisar el proceso con `windows.pstree` y `windows.cmdline`, extraer su ejecutable y contrastar su hash.

## Conclusiones

- En el caso 1, la correlación de procesos, línea de comandos y red permite reconstruir la intrusión.
- En el caso 2, Volatility 3 obtuvo información donde la versión 2.6 apenas daba resultados.
- La elección de la herramienta depende de la evidencia, y conviene dominar ambas.
- Como mejora, antes de analizar una evidencia registraría su hash y trabajaría sobre una copia, también en el caso 2.
