# Implementación y explotación del SIEM Wazuh

**Autor:** Borja García Dévora  
**Formación:** Curso de Especialización en Ciberseguridad en Tecnologías de la Información (2024-2025)  
**Módulo:** Incidentes de Seguridad

## Resumen

Despliegue de **Wazuh 4.11** en un laboratorio con un servidor (Ubuntu), dos agentes (Windows 10 y Ubuntu) y un atacante (Kali). Incluye análisis de incidentes RDP y SSH, reglas propias, notificaciones por correo, monitorización de integridad de archivos, integración con **Suricata** y detección de malware.

> Las reglas de este documento están revisadas frente al *ruleset* de Wazuh 4.11.1 y van en `local_rules.xml`. Varias son correcciones posteriores a la práctica original: las que no llevan captura de resultado están **pendientes de validar en laboratorio**.

## Índice

1. [Instalación del servidor](#servidor)
2. [Agentes](#agentes)
3. [Análisis de incidentes en el panel](#analisis)
4. [Umbrales, correo e informes](#correo)
5. [Reglas para RDP](#rdp)
6. [Integridad de archivos](#fim)
7. [Reglas para SSH](#ssh)
8. [Suricata](#suricata)
9. [Detección de malware](#malware)
10. [Incidente compuesto](#compuesto)
11. [Estadísticas e informes](#estadisticas)
12. [Conclusión](#conclusion)

<a id="servidor"></a>
## 1. Instalación del servidor

```bash
sudo apt update
sudo apt install gnupg2 curl wget -y
```

![Captura 1.2](img/parte1-02.png)


Usamos la [instalación rápida](https://documentation.wazuh.com/current/quickstart.html), que despliega todos los componentes. También existen la [instalación por módulos](https://documentation.wazuh.com/current/installation-guide/index.html) y la [máquina virtual OVA](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html).

```bash
curl -sO https://packages.wazuh.com/4.11/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

![Captura 1.3](img/parte1-03.png)


Al terminar se muestra la contraseña del usuario `admin`.

![Captura 1.4](img/parte1-04.png)


Comprobamos los componentes.

![Captura 1.5](img/parte1-05.png)

![Captura 1.6](img/parte1-06.png)

![Captura 1.7](img/parte1-07.png)

![Captura 1.8](img/parte1-08.png)


Accedemos a `https://IP_DEL_SERVIDOR`.

![Captura 1.9](img/parte1-09.png)

![Captura 1.10](img/parte1-10.png)


Los agentes también se pueden gestionar con `sudo /var/ossec/bin/manage_agents`.

![Captura 1.11](img/parte1-11.png)


<a id="agentes"></a>
## 2. Agentes

### Windows 10

Instalamos el [agente para Windows](https://packages.wazuh.com/4.x/windows/wazuh-agent-4.11.1-1.msi) y lo registramos desde `C:\Program Files (x86)\ossec-agent`:

```powershell
.\agent-auth.exe -m 192.168.124.13 -A windows10wazuh
```

![Captura 1.12](img/parte1-12.png)

![Captura 1.13](img/parte1-13.png)


Desde `win32ui.exe` comprobamos que está en ejecución.

![Captura 1.14](img/parte1-14.png)

![Captura 1.15](img/parte1-15.png)

![Captura 1.16](img/parte1-16.png)


### Ubuntu

Añadimos el repositorio de Wazuh, instalamos el agente y lo registramos.

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt install wazuh-agent
sudo /var/ossec/bin/agent-auth -m 192.168.124.13 -A borjagservidor
```

![Captura 1.47](img/parte1-47.png)

![Captura 1.48](img/parte1-48.png)


Indicamos la IP del servidor en `/var/ossec/etc/ossec.conf` y habilitamos el servicio.

![Captura 1.49](img/parte1-49.png)

![Captura 1.50](img/parte1-50.png)

![Captura 1.51](img/parte1-51.png)


<a id="analisis"></a>
## 3. Análisis de incidentes en el panel

Simulamos un acceso no autorizado por escritorio remoto. Activamos RDP en Windows y lanzamos un ataque de diccionario desde Kali.

![Captura 1.17](img/parte1-17.png)

![Captura 1.18](img/parte1-18.png)


```bash
hydra -l cyberA -P passwords.lst rdp://192.168.124.14
```

![Captura 1.19](img/parte1-19.png)


En **Threat Hunting → Events** aparecen los intentos fallidos y la alerta de fallos múltiples.

![Captura 1.20](img/parte1-20.png)

![Captura 1.21](img/parte1-21.png)

![Captura 1.22](img/parte1-22.png)

![Captura 1.23](img/parte1-23.png)

![Captura 1.24](img/parte1-24.png)


La interfaz actual busca mediante filtros. Filtramos la regla `60204` y el nivel 10, y añadimos las columnas necesarias.

![Captura 1.25](img/parte1-25.png)

![Captura 1.26](img/parte1-26.png)

![Captura 1.27](img/parte1-27.png)

![Captura 1.28](img/parte1-28.png)

![Captura 1.29](img/parte1-29.png)


El detalle de la alerta muestra la IP del atacante y la técnica MITRE (*Brute Force*).

![Captura 1.30](img/parte1-30.png)

![Captura 1.31](img/parte1-31.png)

![Captura 1.32](img/parte1-32.png)

![Captura 1.33](img/parte1-33.png)

![Captura 1.34](img/parte1-34.png)

![Captura 1.35](img/parte1-35.png)


### Personalizar la regla 60204

Los ficheros de `/var/ossec/ruleset/rules` **se sobrescriben al actualizar**, así que no se editan. Para cambiar una regla se copia en `/var/ossec/etc/rules/local_rules.xml` con `overwrite="yes"`. Pedimos nivel 9, 5 intentos en 1 minuto y descripción en castellano:

```xml
<group name="windows,windows_security,">
  <rule id="60204" level="9" frequency="5" timeframe="60" overwrite="yes">
    <if_matched_group>authentication_failed</if_matched_group>
    <same_field>win.eventdata.ipAddress</same_field>
    <description>Alerta: intento de acceso no autorizado a Windows</description>
    <options>no_full_log</options>
    <group>authentication_failures,</group>
    <mitre><id>T1110</id></mitre>
  </rule>
</group>
```

```bash
sudo systemctl restart wazuh-manager
```

Resultado obtenido en la práctica con la descripción y el nivel nuevos (entonces con una ventana de 240 s):

![Captura 1.38](img/parte1-38.png)


Las reglas disponibles se consultan también en **Server management → Rules**.

![Captura 1.39](img/parte1-39.png)

![Captura 1.40](img/parte1-40.png)

![Captura 1.41](img/parte1-41.png)


<a id="correo"></a>
## 4. Umbrales, correo e informes

### Umbral de alertas

Por defecto se registran las alertas de nivel 3 o superior. Subimos `log_alert_level` a 7 en `/var/ossec/etc/ossec.conf`.

![Captura 2.2](img/parte2-02.png)

![Captura 2.3](img/parte2-03.png)

![Captura 2.4](img/parte2-04.png)


**Al terminar este apartado hay que devolverlo a 3.** Con el umbral en 7 no se ven los fallos de SSH (nivel 5), los accesos correctos (nivel 3) ni las alertas de Suricata (nivel 3), y parece que las reglas no funcionan.

### Correo con Gmail

Activamos la verificación en dos pasos y creamos una [contraseña de aplicación](https://support.google.com/accounts/answer/185833).

![Captura 2.5](img/parte2-05.png)

![Captura 2.6](img/parte2-06.png)


Instalamos Postfix y configuramos el reenvío por Gmail en `/etc/postfix/main.cf`.

![Captura 2.7](img/parte2-07.png)

![Captura 2.8](img/parte2-08.png)


Guardamos las credenciales, generamos el mapa y protegemos ambos ficheros.

![Captura 2.9](img/parte2-09.png)


```bash
sudo postmap /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
sudo systemctl restart postfix
```

Enviamos correo para las alertas de nivel 9 o superior.

![Captura 2.12](img/parte2-12.png)

![Captura 2.13](img/parte2-13.png)

![Captura 2.14](img/parte2-14.png)


### Informe diario

Al final de `ossec.conf`, con la dirección real de destino:

```xml
<ossec_config>
  <reports>
    <level>10</level>
    <title>Informe diario de alertas de nivel 10 o superior</title>
    <email_to>TU_CORREO@example.com</email_to>
  </reports>
</ossec_config>
```

![Captura 2.16](img/parte2-16.png)


<a id="rdp"></a>
## 5. Reglas para RDP

### Fuerza bruta contra el usuario privilegiado

Nivel máximo si la misma IP falla 8 veces en 1 minuto contra `profesor`:

```xml
<group name="local,windows,rdp,">
  <rule id="100011" level="16" frequency="8" timeframe="60">
    <if_matched_sid>60122</if_matched_sid>
    <same_field>win.eventdata.ipAddress</same_field>
    <field name="win.eventdata.targetUserName">^profesor$</field>
    <description>¡ALERTA!: fuerza bruta RDP contra $(win.eventdata.targetUserName) desde $(win.eventdata.ipAddress)</description>
    <group>authentication_failures,</group>
  </rule>
</group>
```

```bash
hydra -l profesor -P passwords.lst rdp://192.168.124.14
```

![Captura 1.43](img/parte1-43.png)


### Inicio de sesión con usuario privilegiado

En este laboratorio el usuario privilegiado es `cyberA`. La regla filtra inicios de sesión de red o remotos (tipos 3 y 10):

```xml
<group name="local,windows,rdp,">
  <rule id="100012" level="10">
    <if_group>authentication_success</if_group>
    <field name="win.eventdata.logonType">^3$|^10$</field>
    <field name="win.eventdata.targetUserName" type="pcre2">(?i)^(Administrador|profesor|cyberA)$</field>
    <description>¡ALERTA!: inicio de sesión remoto del usuario privilegiado $(win.eventdata.targetUserName)</description>
  </rule>
</group>
```

![Captura 2.18](img/parte2-18.png)


En la práctica, una primera versión de la regla generó esta alerta:

![Captura 2.19](img/parte2-19.png)


<a id="fim"></a>
## 6. Integridad de archivos (FIM)

Detectamos creaciones, cambios y borrados en el equipo Windows. En `internal_options.conf` ajustamos `windows.debug=2`, `rootcheck.sleep=0` y `syscheck.sleep=0` (para que los cambios sobrevivan a una actualización conviene ponerlos en `local_internal_options.conf`).

![Captura 2.20](img/parte2-20.png)

![Captura 2.21](img/parte2-21.png)

![Captura 2.22](img/parte2-22.png)


Creamos `C:\datos1` y `C:\datos2`.

![Captura 2.23](img/parte2-23.png)


En la configuración del agente monitorizamos ambas carpetas en tiempo real:

![Captura 2.24](img/parte2-24.png)


```xml
<syscheck>
  <disabled>no</disabled>
  <scan_on_start>yes</scan_on_start>
  <frequency>300</frequency>
  <directories check_all="yes" realtime="yes" report_changes="yes">C:\datos1</directories>
  <directories check_all="yes" realtime="yes">C:\datos2</directories>
</syscheck>
```

Reiniciamos el agente y probamos a crear, modificar y borrar archivos.

![Captura 2.26](img/parte2-26.png)

![Captura 2.27](img/parte2-27.png)

![Captura 2.28](img/parte2-28.png)


### Reglas propias

```xml
<group name="local,syscheck,">
  <rule id="100050" level="7">
    <if_sid>554</if_sid>
    <field name="uname">^cyberA$</field>
    <description>¡ALERTA!: el usuario cyberA ha creado un archivo</description>
  </rule>
  <rule id="100051" level="7">
    <if_sid>550</if_sid>
    <field name="changed_fields" type="pcre2">permission|attributes</field>
    <description>¡ALERTA!: modificados los permisos o atributos de un archivo</description>
  </rule>
  <rule id="100052" level="7">
    <if_sid>553</if_sid>
    <field name="file">\.pdf$</field>
    <description>¡ALERTA!: se ha borrado un archivo PDF</description>
  </rule>
</group>
```

En las pruebas se generaron las alertas de creación y de borrado de PDF:

![Captura 2.30](img/parte2-30.png)

![Captura 2.31](img/parte2-31.png)


<a id="ssh"></a>
## 7. Reglas para SSH

### Preparación del agente Ubuntu

```bash
sudo apt install ssh
```

![Captura 1.52](img/parte1-52.png)

![Captura 1.53](img/parte1-53.png)


Subimos `MaxAuthTries` a 10 en `/etc/ssh/sshd_config` y reiniciamos con `sudo systemctl restart ssh`.

![Captura 1.54](img/parte1-54.png)


Un primer ataque contra un usuario **inexistente** solo genera alertas de la regla `5710`:

![Captura 1.55](img/parte1-55.png)

![Captura 1.56](img/parte1-56.png)


### Por qué no saltaban las reglas

- En Wazuh 4.11 un `Failed password` activa la regla **5760** (hija de 5716), por lo que la 5720 que proponía el enunciado no salta. La equivalente actual es la **5763**.
- Con usuarios que no existen se activan las reglas 5710 y 5712, no las de contraseña errónea.
- Con `log_alert_level` en 7, las alertas de nivel bajo no se muestran.

### Alerta de fuerza bruta mejorada

Personalizamos la 5763 y silenciamos la 5551 de PAM para no duplicar alertas:

```xml
<group name="syslog,sshd,">
  <rule id="5763" level="10" frequency="8" timeframe="120" ignore="60" overwrite="yes">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>¡ALERTA!: ataque al login SSH desde $(srcip)</description>
    <group>authentication_failures,</group>
    <mitre><id>T1110</id></mitre>
  </rule>
</group>
<group name="pam,syslog,">
  <rule id="5551" level="0" frequency="8" timeframe="180" overwrite="yes">
    <if_matched_sid>5503</if_matched_sid>
    <same_source_ip />
    <description>PAM: fallos múltiples (silenciada)</description>
  </rule>
</group>
```

Prueba contra un usuario que sí existe y con más de 8 contraseñas erróneas:

```bash
hydra -l borjag -P passwords.lst -t 4 ssh://192.168.124.15
```

### Acceso fuera del horario laboral

Alerta si `Administrador`, `profesor` o `usuario` inician sesión entre las 21:00 y las 06:30 desde otro equipo. Los usuarios deben existir en el agente (`sudo adduser usuario`).

```xml
<group name="local,syslog,sshd,">
  <rule id="100021" level="10">
    <if_sid>5715</if_sid>
    <user>^Administrador$|^profesor$|^usuario$</user>
    <srcip negate="yes">192.168.124.15</srcip>
    <time>21:00-06:30</time>
    <description>¡ALERTA!: sesión SSH de $(dstuser) fuera de horario desde $(srcip)</description>
  </rule>
</group>
```

La prueba debe hacerse dentro de esa franja (o cambiando temporalmente `<time>`) y con uno de esos tres usuarios.

<a id="suricata"></a>
## 8. Suricata

Wazuh Agent es un HIDS que se complementa con Suricata como sistema de detección de red.

### Instalación

```bash
sudo add-apt-repository ppa:oisf/suricata-stable
sudo apt install suricata
```

![Captura 2.43](img/parte2-43.png)

![Captura 2.44](img/parte2-44.png)


En `/etc/suricata/suricata.yaml` ajustamos `HOME_NET` y la interfaz.

![Captura 2.45](img/parte2-45.png)

![Captura 2.46](img/parte2-46.png)

![Captura 2.47](img/parte2-47.png)


Creamos una regla de prueba en `/var/lib/suricata/rules/suricata.rules`, validamos y comprobamos el registro.

![Captura 2.48](img/parte2-48.png)

![Captura 2.49](img/parte2-49.png)

![Captura 2.50](img/parte2-50.png)

![Captura 2.51](img/parte2-51.png)

![Captura 2.52](img/parte2-52.png)


### Integración con Wazuh

El fichero `eve.json` debe declararse con formato **json** en el `ossec.conf` del agente:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

![Captura 2.54](img/parte2-54.png)

![Captura 2.55](img/parte2-55.png)


Las alertas llegan a Wazuh con la regla `86601`.

![Captura 2.56](img/parte2-56.png)


### Reglas de detección

Webs prohibidas (HTTP y HTTPS) e inundación ICMP:

```text
alert http $HOME_NET any -> any any (msg:"BLOQUEO WEB as.com"; http.host; dotprefix; content:".as.com"; endswith; sid:1001001; rev:1;)
alert tls  $HOME_NET any -> any any (msg:"BLOQUEO WEB as.com (TLS)"; tls.sni; dotprefix; content:".as.com"; nocase; endswith; sid:1001011; rev:1;)
alert http $HOME_NET any -> any any (msg:"BLOQUEO WEB facebook.com"; http.host; dotprefix; content:".facebook.com"; endswith; sid:1001002; rev:1;)
alert tls  $HOME_NET any -> any any (msg:"BLOQUEO WEB facebook.com (TLS)"; tls.sni; dotprefix; content:".facebook.com"; nocase; endswith; sid:1001012; rev:1;)
alert http $HOME_NET any -> any any (msg:"BLOQUEO WEB game.com"; http.host; dotprefix; content:".game.com"; endswith; sid:1001003; rev:1;)
alert tls  $HOME_NET any -> any any (msg:"BLOQUEO WEB game.com (TLS)"; tls.sni; dotprefix; content:".game.com"; nocase; endswith; sid:1001013; rev:1;)
alert icmp any any -> $HOME_NET any (msg:"ATAQUE DOS ICMP FLOOD"; itype:8; threshold: type both, track by_src, count 20, seconds 10; sid:1001004; rev:1;)
```

```bash
sudo suricata -T && sudo systemctl restart suricata
curl -L https://www.as.com
ping -f IP_DEL_AGENTE   # inundación, solo en el laboratorio
```

![Captura 2.60](img/parte2-60.png)


### Clasificación en Wazuh

Dos reglas de nivel 10 distinguen el tipo de alerta y se silencia el resto de eventos de Suricata:

```xml
<group name="local,suricata,">
  <rule id="86601" level="0" overwrite="yes">
    <if_sid>86600</if_sid>
    <field name="event_type">^alert$</field>
    <description>Suricata: Alert - $(alert.signature)</description>
    <options>no_full_log</options>
  </rule>
  <rule id="100040" level="10">
    <if_sid>86601</if_sid>
    <field name="alert.signature">^BLOQUEO WEB</field>
    <description>¡ALERTA Suricata!: visitado un sitio prohibido</description>
  </rule>
  <rule id="100041" level="10">
    <if_sid>86601</if_sid>
    <field name="alert.signature">^ATAQUE DOS</field>
    <description>¡ALERTA Suricata!: ataque DoS por ICMP flood</description>
  </rule>
</group>
```

Alertas clasificadas obtenidas en la práctica:

![Captura 2.63](img/parte2-63.png)

![Captura 2.65](img/parte2-65.png)


<a id="malware"></a>
## 9. Detección de malware

Reducimos a 60 segundos la frecuencia de *rootcheck* en el agente Linux.

![Captura 2.66](img/parte2-66.png)

![Captura 2.67](img/parte2-67.png)


Hacemos una copia de `du` e inyectamos en el binario una cadena sospechosa, **solo en una máquina de laboratorio**.

![Captura 2.68](img/parte2-68.png)

![Captura 2.69](img/parte2-69.png)

![Captura 2.70](img/parte2-70.png)


Wazuh genera una alerta de anomalía *rootcheck*.

![Captura 2.71](img/parte2-71.png)


Al terminar restauramos el binario y la frecuencia original:

```bash
sudo cp -p /usr/bin/du.copia /usr/bin/du
```

<a id="compuesto"></a>
## 10. Incidente compuesto

Un incidente formado por varios eventos: intentos fallidos de SSH seguidos de un acceso correcto desde la misma IP.

```xml
<group name="local,syslog,sshd,">
  <rule id="100030" level="10" frequency="5" timeframe="60">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>SSH: múltiples autenticaciones fallidas desde $(srcip)</description>
    <group>authentication_failures,</group>
  </rule>
  <rule id="100031" level="12" timeframe="240">
    <if_group>authentication_success</if_group>
    <if_matched_group>authentication_failures</if_matched_group>
    <same_source_ip />
    <description>¡ALERTA!: acceso correcto tras un ataque de fuerza bruta desde $(srcip)</description>
  </rule>
</group>
```

Antes de reiniciar el servidor conviene probar las reglas con `sudo /var/ossec/bin/wazuh-logtest`.

<a id="estadisticas"></a>
## 11. Estadísticas e informes

El panel resume el estado del SIEM, y **Server management → Statistics** muestra la actividad del servidor.

![Captura 1.57](img/parte1-57.png)

![Captura 1.58](img/parte1-58.png)

![Captura 1.59](img/parte1-59.png)


Cada agente tiene sus estadísticas e inventario, con exportación a PDF.

![Captura 1.60](img/parte1-60.png)

![Captura 1.61](img/parte1-61.png)

![Captura 1.62](img/parte1-62.png)

![Captura 1.63](img/parte1-63.png)


<a id="conclusion"></a>
## 12. Conclusión

El laboratorio cubre el ciclo completo de un SIEM: despliegue, registro de agentes, análisis de ataques, notificación por correo, integridad de archivos, integración con Suricata y detección de anomalías. También muestra que las reglas dependen de la versión: conviene revisar qué regla genera cada evento y personalizarlo en `local_rules.xml`. Queda pendiente validar las reglas corregidas de RDP, SSH y del incidente compuesto.
