# Implantación de un sistema de monitorización con Zabbix

**Autor:** Borja García Dévora  
**Formación:** Curso de Especialización en Ciberseguridad en Tecnologías de la Información (2024-2025)  
**Módulo:** Bastionado de Redes y Sistemas

## Resumen

Despliegue de **Zabbix** sobre Ubuntu 24.04 (MySQL y Apache) para monitorizar un firewall pfSense, un equipo Windows 11 y un equipo Linux. Incluye gestión de usuarios, cifrado PSK en el agente Linux y alertas por correo electrónico.

## Índice

1. [Introducción](#introduccion)
2. [Instalación de Zabbix](#instalacion)
3. [Configuración inicial](#configuracion)
4. [Usuarios y grupos](#usuarios)
5. [Monitorización de pfSense](#pfsense)
6. [Monitorización de Windows](#windows)
7. [Monitorización de Linux](#linux)
8. [Notificaciones por correo](#correo)
9. [Alertas](#alertas)
10. [Conclusión](#conclusion)

<a id="introduccion"></a>
## 1. Introducción

Zabbix es un software de monitorización de código abierto que supervisa redes, servidores y aplicaciones en tiempo real. Permite monitorizar con o sin agente, cifrar la comunicación y almacenar los datos en bases de datos como MySQL o PostgreSQL.

<a id="instalacion"></a>
## 2. Instalación de Zabbix

He seguido la [guía oficial de instalación](https://www.zabbix.com/download?os_distribution=ubuntu).

Descargamos el paquete del repositorio oficial.

![Captura 3](img/zabbix-03.png)


Instalamos el paquete y actualizamos los repositorios.

```bash
sudo dpkg -i zabbix-release_6.4-1+ubuntu24.04_all.deb
sudo apt update
```

![Captura 4](img/zabbix-04.png)

![Captura 5](img/zabbix-05.png)


Instalamos el servidor, la interfaz web y el agente.

```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

![Captura 6](img/zabbix-06.png)


Instalamos MySQL y aplicamos la configuración de seguridad inicial.

```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```

![Captura 7](img/zabbix-07.png)

![Captura 8](img/zabbix-08.png)


Creamos la base de datos, el usuario y sus credenciales (la contraseña de la captura es de laboratorio; en producción debe ser robusta).

![Captura 9](img/zabbix-09.png)


Importamos el esquema y los datos iniciales (ruta correspondiente a Zabbix 7.2):

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

En `/etc/zabbix/zabbix_server.conf` añadimos la contraseña de la base de datos.

![Captura 11](img/zabbix-11.png)


Reiniciamos los servicios y los habilitamos para que arranquen con el sistema.

![Captura 12](img/zabbix-12.png)


Comprobamos el acceso al panel web en `http://IP_DEL_SERVIDOR/zabbix`.

![Captura 13](img/zabbix-13.png)


<a id="configuracion"></a>
## 3. Configuración inicial

En el asistente web elegimos el idioma español.

![Captura 14](img/zabbix-14.png)


El asistente comprueba los requisitos previos.

![Captura 15](img/zabbix-15.png)


Configuramos la conexión con la base de datos.

![Captura 16](img/zabbix-16.png)


Establecemos el nombre del servidor y la zona horaria.

![Captura 17](img/zabbix-17.png)


Revisamos el resumen y finalizamos.

![Captura 18](img/zabbix-18.png)

![Captura 19](img/zabbix-19.png)


Iniciamos sesión con el usuario `Admin` (contraseña por defecto `zabbix`, que debe cambiarse tras el primer acceso) y comprobamos el panel.

![Captura 20](img/zabbix-20.png)


<a id="usuarios"></a>
## 4. Usuarios y grupos

Los usuarios se gestionan en **Usuarios → Usuarios**.

![Captura 21](img/zabbix-21.png)

![Captura 22](img/zabbix-22.png)


Creamos el grupo «Operadores» para clasificar a los usuarios y asignarles permisos.

![Captura 23](img/zabbix-23.png)

![Captura 24](img/zabbix-24.png)


Damos permiso de lectura sobre los grupos de plantillas. Para que los operadores vean los equipos hay que añadir además lectura en **Permisos del equipo**.

![Captura 25](img/zabbix-25.png)


Creamos un usuario dentro del grupo.

![Captura 26](img/zabbix-26.png)

![Captura 27](img/zabbix-27.png)


En la pestaña **Medio** añadimos el correo como método de notificación y en **Permisos** asignamos el rol de usuario.

![Captura 28](img/zabbix-28.png)

![Captura 29](img/zabbix-29.png)


<a id="pfsense"></a>
## 5. Monitorización de pfSense

Los equipos se crean desde **Monitorización → Equipos → Crear equipo**.

![Captura 30](img/zabbix-30.png)


Añadimos a la máquina Zabbix un segundo adaptador en modo solo anfitrión, en la misma red que la LAN de pfSense.

![Captura 31](img/zabbix-31.png)


Le asignamos una IP dentro del rango y comprobamos la conectividad.

![Captura 32](img/zabbix-32.png)


En pfSense instalamos el paquete del agente desde el gestor de paquetes.

![Captura 33](img/zabbix-33.png)

![Captura 34](img/zabbix-34.png)


Habilitamos el agente e indicamos la IP del servidor y el nombre del equipo.

![Captura 35](img/zabbix-35.png)


Creamos una regla en la LAN que permita al servidor Zabbix conectar por el puerto TCP 10050.

![Captura 36](img/zabbix-36.png)


Añadimos el equipo en Zabbix con la plantilla **FreeBSD by Zabbix agent**.

![Captura 37](img/zabbix-37.png)


Comprobamos la disponibilidad y abrimos sus tableros.

![Captura 38](img/zabbix-38.png)

![Captura 39](img/zabbix-39.png)

![Captura 40](img/zabbix-40.png)


<a id="windows"></a>
## 6. Monitorización de Windows

Descargamos el [agente de Zabbix 7.2 para Windows](https://www.zabbix.com/download_agents).

![Captura 41](img/zabbix-41.png)


En el instalador indicamos la IP del servidor.

![Captura 42](img/zabbix-42.png)


Si el servicio no se inicia, se puede instalar y arrancar desde PowerShell:

```powershell
.\zabbix_agentd.exe --config .\zabbix_agentd.conf --install
Start-Service "Zabbix Agent"
```

Creamos las reglas del firewall de Windows para el puerto 10050.

![Captura 43](img/zabbix-43.png)


Añadimos el equipo con la plantilla **Windows by Zabbix agent**.

![Captura 44](img/zabbix-44.png)


Comprobamos la disponibilidad y el tablero.

![Captura 45](img/zabbix-45.png)

![Captura 46](img/zabbix-46.png)


<a id="linux"></a>
## 7. Monitorización de Linux con cifrado PSK

Descargamos el repositorio de Zabbix 7.2 siguiendo la [guía oficial](https://www.zabbix.com/download), lo instalamos e instalamos el agente.

![Captura 47](img/zabbix-47.png)

![Captura 48](img/zabbix-48.png)

![Captura 49](img/zabbix-49.png)


Generamos una clave precompartida (PSK) para proteger la conexión:

```bash
sh -c "openssl rand -hex 32 > /etc/zabbix/zabbix_agentd.psk"
```

![Captura 50](img/zabbix-50.png)


Conviene restringir la lectura de la clave al usuario del agente:

```bash
chown zabbix:zabbix /etc/zabbix/zabbix_agentd.psk
chmod 600 /etc/zabbix/zabbix_agentd.psk
```

En `/etc/zabbix/zabbix_agentd.conf` indicamos el servidor y el nombre del equipo.

![Captura 51](img/zabbix-51.png)

![Captura 52](img/zabbix-52.png)

![Captura 53](img/zabbix-53.png)


Activamos el cifrado PSK para las conexiones salientes (`TLSConnect`) y entrantes (`TLSAccept`).

![Captura 54](img/zabbix-54.png)

![Captura 55](img/zabbix-55.png)


Definimos la identidad de la clave (`TLSPSKIdentity`) y la ruta del fichero (`TLSPSKFile`).

![Captura 56](img/zabbix-56.png)

![Captura 57](img/zabbix-57.png)


Reiniciamos y habilitamos el agente.

![Captura 58](img/zabbix-58.png)


En el servidor creamos el equipo con la plantilla **Linux by Zabbix agent**, en el grupo *Linux servers*.

![Captura 59](img/zabbix-59.png)


En la pestaña **Cifrado** seleccionamos PSK e introducimos la identidad y la clave.

![Captura 60](img/zabbix-60.png)


Comprobamos la disponibilidad y el tablero.

![Captura 61](img/zabbix-61.png)

![Captura 62](img/zabbix-62.png)


<a id="correo"></a>
## 8. Notificaciones por correo electrónico

En **Alertas → Tipos de medios** configuramos el medio *Email* con el SMTP de Gmail (puerto 587, STARTTLS) y una contraseña de aplicación.

![Captura 63](img/zabbix-63.png)

![Captura 64](img/zabbix-64.png)


Enviamos un correo de prueba y comprobamos que llega.

![Captura 65](img/zabbix-65.png)

![Captura 66](img/zabbix-66.png)

![Captura 67](img/zabbix-67.png)

![Captura 68](img/zabbix-68.png)


<a id="alertas"></a>
## 9. Alertas

En **Alertas → Acciones** creamos una acción nueva.

![Captura 69](img/zabbix-69.png)

![Captura 70](img/zabbix-70.png)


En **Operaciones**, los avisos de problema se envían al grupo *Zabbix administrators* y los de recuperación al grupo *Operadores*.

![Captura 71](img/zabbix-71.png)

![Captura 72](img/zabbix-72.png)


Asignamos el correo a los usuarios. Al ser un laboratorio usé la misma dirección para todos; en un entorno real cada usuario tendría la suya.

![Captura 73](img/zabbix-73.png)


Apagamos la máquina Linux y llega la alerta de agente no disponible.

![Captura 74](img/zabbix-74.png)


Al iniciarla de nuevo llega el aviso de reinicio.

![Captura 75](img/zabbix-75.png)


<a id="conclusion"></a>
## 10. Conclusión

Esta práctica recorre el despliegue de una solución de monitorización: instalación del servidor con MySQL y Apache, incorporación de agentes en sistemas heterogéneos (pfSense, Windows y Linux), cifrado PSK en el agente Linux, reglas de firewall, gestión de usuarios y notificaciones por correo. Las pruebas muestran que Zabbix detecta incidencias y avisa automáticamente, lo que permite responder con rapidez.
