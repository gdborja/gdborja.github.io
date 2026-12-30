# Monitorización de pfSense, Windows y Linux con Zabbix

**Borja García Dévora** · Curso de Especialización en Ciberseguridad en Tecnologías de la Información · Módulo de Bastionado de Redes y Sistemas · 2024–2025

Apagué una máquina Ubuntu para comprobar si Zabbix me avisaba por correo. El primer mensaje indicó que el agente llevaba tres minutos sin responder. Al encenderla de nuevo, recibí otro aviso que indicaba que el sistema llevaba 54 segundos en marcha. Para esta prueba monté un servidor Zabbix y conecté tres equipos de VirtualBox, cada uno con su agente y su plantilla.

[Servidor y base de datos](#servidor-y-base-de-datos) · [Usuarios y permisos](#usuarios-y-permisos) · [pfSense](#pfsense) · [Windows 11](#windows-11) · [Ubuntu con TLS y PSK](#ubuntu-con-tls-y-psk) · [Notificaciones](#notificaciones-por-correo) · [Prueba de apagado y reinicio](#prueba-de-apagado-y-reinicio)

## Equipos del laboratorio

El servidor Zabbix recogía las métricas, MySQL las almacenaba y Apache servía la interfaz web. El servidor tenía una dirección para los clientes Windows y Ubuntu, `192.168.124.38`, y otra en la LAN de pfSense, `192.168.3.221`. En los tres equipos utilicé la interfaz de agente en `10050/TCP`.

| Equipo monitorizado | Dirección del agente | Plantilla aplicada | Datos visibles en el tablero |
| --- | --- | --- | --- |
| pfSense | `192.168.3.222` | `FreeBSD by Zabbix agent` | Ocupación de los sistemas de ficheros ZFS de `/`, `/cf` y `/home`. |
| Windows 11 | `192.168.124.42` | `Windows by Zabbix agent` | Uso de las unidades `C:` y `E:`. |
| Ubuntu, `bernawazuh` | `192.168.124.17` | `Linux by Zabbix agent` | Ocupación del sistema de ficheros ext4 de la raíz y estado del agente. |

## Servidor y base de datos

### Instalación en Ubuntu

Las primeras capturas muestran el alta del repositorio de Zabbix **6.4** en Ubuntu **24.04 (Noble)**. El tablero del servidor en funcionamiento identifica la versión **7.2.5** tanto para el servidor como para la interfaz web.

Instalé los paquetes para el servidor, el agente local y la interfaz PHP sobre Apache, junto con MySQL y los scripts de creación del esquema. Después inicié el asistente de seguridad de MySQL. [Instalación oficial para Ubuntu](https://www.zabbix.com/download?zabbix=7.2&os_distribution=ubuntu&os_version=24.04&components=server_frontend_agent&db=mysql&ws=apache)

```bash
sudo apt update
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
sudo apt install mysql-server
sudo mysql_secure_installation
```

<details>
<summary>Repositorio, paquetes de Zabbix e instalación de MySQL</summary>

[![Descarga desde repo.zabbix.com del paquete de repositorio 6.4 para Ubuntu 24.04.](img/03-descarga-repositorio-servidor.png)](img/03-descarga-repositorio-servidor.png)

[![Instalación del paquete zabbix-release en la máquina del servidor.](img/04-alta-repositorio-servidor.png)](img/04-alta-repositorio-servidor.png)

[![APT actualiza los índices de Ubuntu Noble y del repositorio de Zabbix.](img/05-apt-ubuntu-noble.png)](img/05-apt-ubuntu-noble.png)

[![Instalación del servidor MySQL de Zabbix, interfaz PHP, integración Apache, scripts SQL y agente.](img/06-paquetes-zabbix.png)](img/06-paquetes-zabbix.png)

[![Instalación del paquete mysql-server en Ubuntu.](img/07-instalacion-mysql.png)](img/07-instalacion-mysql.png)

[![Inicio del asistente mysql_secure_installation.](img/08-configuracion-inicial-mysql.png)](img/08-configuracion-inicial-mysql.png)

</details>

### Base de datos y servicios

Creé la base `zabbix` con la codificación `utf8mb4`, di acceso a una cuenta local sobre esa base y configuré sus credenciales en `/etc/zabbix/zabbix_server.conf`. En los ejemplos, `<CLAVE_LOCAL>` representa la contraseña elegida para esa cuenta.

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<CLAVE_LOCAL>';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
```

El primer intento de importar el esquema terminó con `No such file or directory`. La captura muestra que busqué `create.sql.gz` bajo `/usr/share/doc/`. Para reproducir ese paso con el paquete oficial **7.2.5** de Ubuntu 24.04, la ruta comprobada es `/usr/share/zabbix/sql-scripts/mysql/server.sql.gz`. El siguiente comando corresponde a esa corrección. [Paquetes oficiales de Zabbix 7.2 para Ubuntu](https://repo.zabbix.com/zabbix/7.2/stable/ubuntu/pool/main/z/zabbix/)

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -u zabbix -p zabbix
```

```ini
DBUser=zabbix
DBPassword=<CLAVE_LOCAL>
```

Reinicié `zabbix-server`, `zabbix-agent` y `apache2`, habilité su arranque con el sistema y abrí el panel web en `http://192.168.124.38/zabbix/`.

<details>
<summary>Creación de la base, error de importación, configuración y arranque</summary>

[![Creación de la base zabbix, del usuario local y de sus permisos sobre esa base.](img/09-base-y-usuario-mysql.png)](img/09-base-y-usuario-mysql.png)

[![La importación del esquema falla porque la ruta create.sql.gz indicada no existe.](img/10-error-ruta-esquema.png)](img/10-error-ruta-esquema.png)

[![Fichero zabbix_server.conf con DBUser y el campo DBPassword oculto.](img/11-conexion-base-servidor.png)](img/11-conexion-base-servidor.png)

[![Reinicio y habilitación de zabbix-server, zabbix-agent y apache2.](img/12-arranque-servicios.png)](img/12-arranque-servicios.png)

[![Formulario de acceso de Zabbix en la dirección del servidor del laboratorio.](img/13-acceso-web.png)](img/13-acceso-web.png)

</details>

### Asistente web

Seleccioné **Español**, revisé las comprobaciones previas y conecté la interfaz a la base `zabbix` en `localhost`. Asigné al servidor el nombre `berna-zabbix` y la zona horaria `Atlantic/Canary`. Tras revisar el resumen, accedí con la cuenta administrativa al tablero **Global view**.

[![Tablero Global view con el servidor en ejecución, la versión 7.2.5 y el primer equipo disponible.](img/20-tablero-global.png)](img/20-tablero-global.png)

*El tablero indica que Zabbix está en ejecución. En esta primera comprobación ya aparece un equipo disponible, el propio servidor.*

<details>
<summary>Idioma, comprobaciones previas, conexión a MySQL y final del asistente</summary>

[![Bienvenida de Zabbix 7.2 con Español seleccionado.](img/14-asistente-idioma.png)](img/14-asistente-idioma.png)

[![Comprobaciones previas del entorno PHP en el asistente de instalación.](img/15-asistente-requisitos.png)](img/15-asistente-requisitos.png)

[![Conexión de la interfaz a MySQL en localhost con la base y el usuario zabbix.](img/16-asistente-base-datos.png)](img/16-asistente-base-datos.png)

[![Nombre del servidor y zona horaria Atlantic/Canary en el asistente.](img/17-asistente-zona-horaria.png)](img/17-asistente-zona-horaria.png)

[![Resumen de preinstalación con los parámetros de MySQL y del servidor.](img/18-asistente-resumen.png)](img/18-asistente-resumen.png)

[![Confirmación de que la interfaz web se instaló y creó su fichero de configuración.](img/19-asistente-finalizado.png)](img/19-asistente-finalizado.png)

</details>

## Usuarios y permisos

En **Usuarios → Grupos de usuarios** creé el grupo `Operadores` y le concedí lectura sobre los grupos de plantillas seleccionados. Después creé la cuenta `Operador`, la asocié a ese grupo y añadí un medio de tipo **Email**.

El rol asignado fue `User role`. El resumen de permisos efectivos muestra **Lectura** para plantillas y **Ninguno** para equipos. Dar acceso de consulta a los hosts requeriría conceder lectura sobre sus grupos de equipos.

[![Rol de usuario con lectura de plantillas y sin permisos de equipo en el resumen mostrado.](img/29-permisos-efectivos.png)](img/29-permisos-efectivos.png)

<details>
<summary>Creación del grupo Operadores, permisos de plantillas y alta del usuario</summary>

[![Ruta Usuarios → Usuarios en la interfaz de administración.](img/21-menu-usuarios.png)](img/21-menu-usuarios.png)

[![Lista de las cuentas Admin y guest y de sus roles.](img/22-listado-usuarios.png)](img/22-listado-usuarios.png)

[![Opción de creación de un grupo de usuarios.](img/23-crear-grupo.png)](img/23-crear-grupo.png)

[![Alta del grupo Operadores con el acceso a la interfaz activado.](img/24-grupo-operadores.png)](img/24-grupo-operadores.png)

[![Permiso de lectura sobre los grupos de plantillas seleccionados.](img/25-lectura-plantillas.png)](img/25-lectura-plantillas.png)

[![Acceso a Crear usuario desde la lista de cuentas.](img/26-crear-usuario.png)](img/26-crear-usuario.png)

[![Cuenta Operador de monitorización asociada al grupo Operadores.](img/27-usuario-operador.png)](img/27-usuario-operador.png)

[![Medio de correo del operador con horario, severidades y destinatario oculto.](img/28-medio-del-operador.png)](img/28-medio-del-operador.png)

</details>

## pfSense

Conecté el segundo adaptador del servidor a la misma red **solo anfitrión** que la LAN de pfSense. Antes de instalar el agente envié cuatro pings a `192.168.3.222` desde el servidor y recibí las cuatro respuestas.

En el gestor de paquetes de pfSense instalé `zabbix-agent64`. En **Services → Zabbix Agent 6.4** habilité el agente, autoricé al servidor `192.168.3.221` y dejé `pfSense.home.arpa` como nombre local. La regla de la LAN permitía TCP desde esa IP de servidor hacia el puerto de destino `10050`.

En **Monitorización → Equipos → Crear equipo** añadí la IP de pfSense y la plantilla `FreeBSD by Zabbix agent`. El indicador **ZBX** pasó a verde. Desde el menú contextual del equipo abrí **Tableros → Filesystems** y comprobé que llegaban métricas.

[![Tablero de pfSense con la ocupación de los sistemas de ficheros ZFS de /, /cf y /home.](img/40-disco-pfsense.png)](img/40-disco-pfsense.png)

*La plantilla separa la ocupación de `/`, `/cf` y `/home`. Así pude ver los datos de cada sistema de ficheros en el cortafuegos.*

<details>
<summary>Red de VirtualBox, prueba de conectividad, agente y regla de firewall</summary>

[![Adaptadores de VirtualBox en modo puente y solo anfitrión.](img/31-adaptadores-virtualbox.png)](img/31-adaptadores-virtualbox.png)

[![Cuatro respuestas de 192.168.3.222 sin pérdida desde el servidor de monitorización.](img/32-ping-pfsense.png)](img/32-ping-pfsense.png)

[![Búsqueda de zabbix-agent64 en el gestor de paquetes de pfSense.](img/33-paquete-agente-pfsense.png)](img/33-paquete-agente-pfsense.png)

[![Entrada Zabbix Agent 6.4 en el menú Services de pfSense.](img/34-servicio-agente-pfsense.png)](img/34-servicio-agente-pfsense.png)

[![Agente habilitado en pfSense con 192.168.3.221 como servidor y pfSense.home.arpa como nombre local.](img/35-parametros-agente-pfsense.png)](img/35-parametros-agente-pfsense.png)

[![Regla LAN que permite TCP desde 192.168.3.221 hacia el puerto de destino 10050.](img/36-regla-lan-pfsense.png)](img/36-regla-lan-pfsense.png)

</details>

<details>
<summary>Alta del equipo en Zabbix, disponibilidad y acceso al tablero</summary>

[![Acceso a Crear equipo desde Monitorización → Equipos.](img/30-menu-crear-equipo.png)](img/30-menu-crear-equipo.png)

[![Equipo pfSense con su interfaz de agente y la plantilla FreeBSD by Zabbix agent.](img/37-plantilla-freebsd.png)](img/37-plantilla-freebsd.png)

[![Indicador ZBX en verde para pfSense en 192.168.3.222:10050.](img/38-disponibilidad-pfsense.png)](img/38-disponibilidad-pfsense.png)

[![Menú contextual del equipo con la opción Tableros.](img/39-abrir-tableros-equipo.png)](img/39-abrir-tableros-equipo.png)

</details>

## Windows 11

Instalé **Zabbix Agent 7.2.6** para Windows de 64 bits mediante el MSI con OpenSSL. Indiqué `192.168.124.38` como servidor autorizado y `10050` como puerto de escucha. En Windows Defender Firewall comprobé las dos reglas de entrada que permitían TCP en ese puerto. [Descarga del agente de Windows](https://www.zabbix.com/download_agents?version=7.2&release=7.2.6&os=Windows&os_version=Any&hardware=amd64&encryption=OpenSSL&packaging=MSI)

Di de alta el equipo `Windows 11` en `192.168.124.42` y le asocié `Windows by Zabbix agent`. Comprobé la disponibilidad en el listado de equipos y abrí el tablero de almacenamiento.

[![Tablero Filesystems de Windows con ocupación y evolución de los volúmenes C: y E:.](img/46-disco-windows.png)](img/46-disco-windows.png)

*Las unidades `C:` y `E:` aparecen por separado. En `C:` el tablero muestra 69,89 GB usados de un total de 86,43 GB.*

<details>
<summary>Descarga del MSI, configuración del agente, reglas de entrada y disponibilidad</summary>

[![Descarga del agente Zabbix 7.2.6 para Windows x64 en formato MSI con OpenSSL.](img/41-descarga-agente-windows.png)](img/41-descarga-agente-windows.png)

[![Instalador del agente de Windows con el servidor 192.168.124.38 y el puerto de escucha 10050.](img/42-instalador-agente-windows.png)](img/42-instalador-agente-windows.png)

[![Dos reglas de entrada de Windows Defender Firewall permiten TCP en el puerto local 10050.](img/43-firewall-windows.png)](img/43-firewall-windows.png)

[![Equipo Windows 11 con su IP de agente y la plantilla Windows by Zabbix agent.](img/44-plantilla-windows.png)](img/44-plantilla-windows.png)

[![Indicador ZBX en verde para Windows 11 en 192.168.124.42:10050.](img/45-disponibilidad-windows.png)](img/45-disponibilidad-windows.png)

El MSI se encarga de instalar el servicio. En caso de necesitar un arranque manual, estos comandos de PowerShell permiten identificar el servicio e iniciar el agente clásico.

```powershell
Get-Service -DisplayName '*Zabbix*'
Get-Service -DisplayName 'Zabbix Agent' | Start-Service
```

Para una instalación manual del agente clásico desde los binarios, la práctica recoge la opción `.\zabbix_agentd.exe --install` para registrar el servicio.

</details>

## Ubuntu con TLS y PSK

En el cliente `bernawazuh` instalé el paquete de repositorio de la rama **7.2** para Ubuntu 24.04, actualicé los índices de APT e instalé `zabbix-agent`. Para este equipo configuré TLS con una clave precompartida (PSK) entre el agente y el servidor. [Descarga del agente para Ubuntu](https://www.zabbix.com/download?zabbix=7.2&os_distribution=ubuntu&os_version=24.04&components=agent)

Generé 32 bytes aleatorios con `openssl rand -hex 32` y guardé el resultado en `/etc/zabbix/zabbix_agentd.psk`. El proceso del agente necesita permiso de lectura sobre el fichero. La identidad `PSK 001` permite asociar esa clave con la configuración del host. [Configuración de PSK en Zabbix 7.2](https://www.zabbix.com/documentation/7.2/en/manual/encryption/using_pre_shared_keys)

En `/etc/zabbix/zabbix_agentd.conf` configuré el servidor y los dos sentidos de la comunicación.

```ini
Server=192.168.124.38
ServerActive=192.168.124.38
Hostname=bernawazuh
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=PSK 001
TLSPSKFile=/etc/zabbix/zabbix_agentd.psk
```

`TLSConnect` define cómo se conecta el agente al servidor en las comprobaciones activas. `TLSAccept` define qué conexiones acepta cuando el servidor consulta al agente. Tras reiniciar y habilitar el servicio, creé el equipo en el grupo `Linux servers` con la plantilla `Linux by Zabbix agent`. En la pestaña **Cifrado** seleccioné PSK en ambos sentidos e introduje la misma identidad y clave.

[![Pestaña Cifrado con PSK habilitada en ambos sentidos, la identidad visible y la clave oculta.](img/60-cifrado-del-equipo.png)](img/60-cifrado-del-equipo.png)

*La pantalla conserva la identidad y las opciones de cifrado. El valor secreto está oculto.*

Comprobé que `192.168.124.17:10050` aparecía disponible y que el tablero mostraba la ocupación del sistema de ficheros raíz.

[![Tablero Filesystems del cliente Linux con la ocupación y la evolución del sistema de ficheros ext4 de la raíz.](img/62-disco-linux.png)](img/62-disco-linux.png)

<details>
<summary>Instalación, generación de la clave y parámetros del agente Linux</summary>

```bash
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb
sudo apt update
sudo apt install zabbix-agent
```

[![Descarga del repositorio Zabbix 7.2 para el agente de Ubuntu 24.04.](img/47-descarga-repositorio-linux.png)](img/47-descarga-repositorio-linux.png)

[![Actualización del paquete de repositorio a la rama 7.2 y de los índices de APT.](img/48-alta-repositorio-linux.png)](img/48-alta-repositorio-linux.png)

[![Instalación de zabbix-agent en el cliente Linux.](img/49-paquete-agente-linux.png)](img/49-paquete-agente-linux.png)

[![Generación de una clave precompartida con OpenSSL y comprobación de la ruta del fichero.](img/50-generacion-psk.png)](img/50-generacion-psk.png)

[![Parámetro ServerActive del agente Linux con la IP del servidor Zabbix.](img/51-destino-comprobaciones-activas.png)](img/51-destino-comprobaciones-activas.png)

[![Parámetro Server del agente Linux que identifica el servidor autorizado.](img/52-servidor-autorizado.png)](img/52-servidor-autorizado.png)

[![Nombre bernawazuh configurado como Hostname del agente Linux.](img/53-nombre-agente-linux.png)](img/53-nombre-agente-linux.png)

[![TLSConnect configurado en psk para las conexiones salientes del agente.](img/54-tlsconnect-psk.png)](img/54-tlsconnect-psk.png)

[![TLSAccept configurado en psk para las conexiones entrantes al agente.](img/55-tlsaccept-psk.png)](img/55-tlsaccept-psk.png)

[![Identidad PSK 001 configurada en el agente Linux.](img/56-identidad-psk.png)](img/56-identidad-psk.png)

[![Ruta del fichero local de la clave en TLSPSKFile.](img/57-ruta-clave-psk.png)](img/57-ruta-clave-psk.png)

</details>

<details>
<summary>Arranque del agente, plantilla de Linux y comprobación de disponibilidad</summary>

[![Reinicio del servicio zabbix-agent y habilitación de su arranque.](img/58-servicio-agente-linux.png)](img/58-servicio-agente-linux.png)

[![Equipo bernawazuh con su interfaz de agente, el grupo Linux servers y la plantilla de Linux.](img/59-plantilla-linux.png)](img/59-plantilla-linux.png)

[![Indicador ZBX en verde para el agente Linux en 192.168.124.17:10050.](img/61-disponibilidad-linux.png)](img/61-disponibilidad-linux.png)

</details>

## Notificaciones por correo

En **Alertas → Tipos de medios** configuré `Email` para enviar desde una cuenta de Gmail del laboratorio. Elegí `Generic SMTP`, servidor `smtp.gmail.com`, puerto `587`, seguridad `STARTTLS`, autenticación de usuario con contraseña de aplicación y mensaje en texto plano.

Primero probé el canal por separado. Pulsé **Probar**, envié «Asunto de la prueba» al buzón del laboratorio y comprobé tanto la confirmación de Zabbix como la recepción en Gmail.

<details>
<summary>Configuración SMTP, prueba de envío y mensaje recibido</summary>

[![Acceso a Alertas → Tipos de medios para configurar el correo.](img/63-menu-tipos-medios.png)](img/63-menu-tipos-medios.png)

[![Medio Email con smtp.gmail.com, puerto 587, STARTTLS y autenticación por usuario y contraseña.](img/64-parametros-smtp.png)](img/64-parametros-smtp.png)

[![Medio Email activado con el enlace Probar.](img/65-probar-tipo-medio.png)](img/65-probar-tipo-medio.png)

[![Formulario de prueba del medio con asunto, mensaje y destinatario oculto.](img/66-enviar-correo-prueba.png)](img/66-enviar-correo-prueba.png)

[![Confirmación de Zabbix de que la prueba de correo ha sido exitosa.](img/67-resultado-prueba-smtp.png)](img/67-resultado-prueba-smtp.png)

[![Correo de prueba recibido en Gmail con el asunto y el mensaje configurados.](img/68-recepcion-correo-prueba.png)](img/68-recepcion-correo-prueba.png)

</details>

Después habilité una acción de iniciador llamada `Report problems to Zabbix operator`. En su pestaña **Operaciones**, la configuración guardada asigna destinos distintos según el tipo de evento.

| Momento | Destinatarios que muestra la configuración |
| --- | --- |
| Inicio de un problema | Envío inmediato al grupo `Zabbix administrators`. |
| Recuperación | Envío al grupo `Operadores` y notificación a los implicados. |

Asigné un medio de correo a `Admin` y a `Operador` usando el mismo buzón de pruebas. El horario cubría todos los días y las casillas incluían todas las gravedades. En el listado de acciones comprobé que la nueva regla estaba **activada**.

[![Operación de problema para administradores y operaciones de recuperación para Operadores y los implicados.](img/71-operaciones-accion.png)](img/71-operaciones-accion.png)

<details>
<summary>Creación y activación de la acción y asignación del correo a las cuentas</summary>

[![Acceso a Crear acción desde Acciones de iniciador.](img/69-lista-acciones.png)](img/69-lista-acciones.png)

[![Acción denominada Report problems to Zabbix operator.](img/70-nombre-accion.png)](img/70-nombre-accion.png)

[![La acción creada aparece activada en el listado de acciones de iniciador.](img/72-accion-habilitada.png)](img/72-accion-habilitada.png)

[![Medio Email activo para todas las severidades y todos los días en la cuenta del laboratorio.](img/73-destinatario-usuario.png)](img/73-destinatario-usuario.png)

</details>

## Prueba de apagado y reinicio

El **27 de abril de 2025** apagué el cliente Ubuntu y volví a encenderlo. Estos son los dos eventos que llegaron por correo. Las horas corresponden al inicio del problema que figura en cada mensaje.

| Hora | Qué detectó Zabbix | Evidencia |
| --- | --- | --- |
| 18:58:18 | Agente de Linux sin responder durante tres minutos. | `not available (0)`, gravedad `Average`, evento `73`. |
| 19:00:16 | El equipo había arrancado hacía menos de diez minutos. | `uptime 00:00:54`, gravedad `Warning`, evento `75`. |

[![Correo de Zabbix que registra tres minutos de indisponibilidad del agente Linux con gravedad Average.](img/74-alerta-agente-inaccesible.png)](img/74-alerta-agente-inaccesible.png)

*Primer aviso. La condición «Zabbix agent is not available (for 3m)» se activó al perder contacto con el agente.*

[![Correo de reinicio reciente de bernawazuh con gravedad Warning y un tiempo de actividad de 54 segundos.](img/75-alerta-reinicio-linux.png)](img/75-alerta-reinicio-linux.png)

*Segundo aviso. El asunto «has been restarted» y los 54 segundos de actividad identifican un nuevo problema de tipo reinicio. Un mensaje de recuperación del primer evento tendría un significado distinto.*

Los identificadores `73` y `75` permiten localizar ambos problemas en Zabbix y contrastar el correo recibido con el historial del equipo.
