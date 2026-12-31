# Mitigación de ataques DoS y de fuerza bruta con Fail2ban

**Autor:** Borja García Dévora · Curso de Especialización en Ciberseguridad en Tecnologías de la Información · Módulo de Bastionado de Redes y Sistemas · Curso 2024-2025

> Práctica realizada en un laboratorio virtual propio. Lanzar estos ataques contra sistemas sin autorización es ilegal.

## Índice

1. [Resumen](#resumen)
2. [Entorno de laboratorio](#entorno-de-laboratorio)
3. [Instalación y configuración base](#instalación-y-configuración-base)
4. [Jails y filtros](#jails-y-filtros)
5. [Pruebas y validación](#pruebas-y-validación)
6. [Limitaciones y mejoras](#limitaciones-y-mejoras)
7. [Propuesta de bastionado](#propuesta-de-bastionado)
8. [Conclusiones](#conclusiones)

## Resumen

Configuro Fail2ban en un servidor Ubuntu con Apache y SSH para detectar patrones de ataque en los registros y bloquear con `iptables` la IP de origen. Pruebo cuatro escenarios desde Kali Linux.

```mermaid
flowchart LR
    A[Atacante] --> B[Servidor Ubuntu]
    B --> C[Registros]
    C --> D[Filtro de Fail2ban]
    D --> E{Supera maxretry?}
    E -- Sí --> F[Bloqueo con iptables]
```

### Objetivos

- Desplegar Fail2ban y adaptar sus jails a distintos patrones de ataque.
- Verificar la detección y el bloqueo mediante ataques controlados.
- Identificar las limitaciones de la solución y proponer mejoras.

### Amenazas tratadas

| Amenaza | Capa | Qué agota o compromete | MITRE ATT&CK |
| --- | --- | --- | --- |
| SYN flood | Transporte | Cola de conexiones del servidor | T1499.001 |
| Peticiones masivas HTTP | Aplicación | CPU y procesos del servidor web | T1499.002 |
| Slowloris | Aplicación | Conexiones simultáneas disponibles | T1499.002 |
| Fuerza bruta SSH | Acceso | Credenciales | T1110.001 |

## Entorno de laboratorio

| Elemento | Detalle |
| --- | --- |
| Servidor | Ubuntu 24.04 en VirtualBox, `192.168.124.12` |
| Servicios | Apache 2.4 y SSH |
| Atacante | Kali Linux |
| Herramientas | Fail2ban, iptables, hping3, ApacheBench, Slowloris |

## Instalación y configuración base

```bash
sudo apt install fail2ban -y
sudo systemctl status fail2ban
sudo cp /etc/fail2ban/jail.{conf,local}
```

![Instalación](img/instalacion.png)
![Servicio activo](img/servicio.png)
![jail.local](img/jail-local.png)



Se trabaja sobre `jail.local` para que las actualizaciones no sobrescriban los cambios.

> **Comentario profesional:** separar la configuración propia de la distribuida facilita el mantenimiento y permite auditar qué se ha cambiado respecto a los valores por defecto.

| Parámetro | Función | Valor general |
| --- | --- | --- |
| `ignoreip` | IPs que nunca se bloquean | Direcciones de confianza |
| `bantime` | Duración del bloqueo | 10 min |
| `findtime` | Ventana en la que se cuentan los fallos | 10 min |
| `maxretry` | Fallos permitidos antes del bloqueo | 5 |

![ignoreip](img/ignoreip.png)
![Tiempos](img/tiempos.png)

Cada **jail** vigila un servicio y combina un registro, un filtro (en `/etc/fail2ban/filter.d/`) y una acción.

![Ejemplo de jail y filtro](img/filtros.png)

Comandos de gestión:

```bash
sudo fail2ban-client status <jail>
sudo fail2ban-client set <jail> banip <IP>
sudo fail2ban-client set <jail> unbanip <IP>
```

## Jails y filtros

### SYN flood

`iptables` registra las conexiones nuevas al puerto 80 con el prefijo `DOSError` y el jail lee esas líneas en `kern.log`.

```bash
sudo iptables -A INPUT -p tcp --dport 80 -m state --state NEW -j LOG --log-prefix "DOSError: " --log-level 4
```

> En la captura de este comando falta la palabra `state` tras `-m`. El de arriba es el correcto.

![Regla de registro](img/iptables.png)
![Jail syn-dos](img/jail-syn.png)
![Filtro syn-dos](img/filtro-syn.png)

```ini
# /etc/fail2ban/jail.local (configuración probada)
[syn-dos]
enabled  = true
filter   = syn-dos
# Registro donde escribe la regla LOG de iptables
logpath  = /var/log/kern.log
# Una sola coincidencia provoca el bloqueo (umbral muy agresivo)
maxretry = 1
findtime = 600
# Bloqueo de 1 hora
bantime  = 3600
action   = iptables[name=syn-dos, port=http, protocol=all]

# /etc/fail2ban/filter.d/syn-dos.conf
[Definition]
# <HOST> captura la IP de origen que sigue a SRC=
failregex = DOSError:.*SRC=<HOST>
ignoreregex =
```

### ApacheBench

El filtro busca el agente de usuario `ApacheBench` en `access.log`. Bloquea tras 5 peticiones en 60 segundos.

![Jail apache-ab](img/jail-ab.png)
![Filtro apache-ab](img/filtro-ab.png)

```ini
# Jail
[apache-ab]
enabled  = true
port     = http,https
filter   = apache-ab
logpath  = /var/log/apache2/access.log
maxretry = 5
findtime = 60
bantime  = 3600

# Filtro: identifica la herramienta por su agente de usuario
[Definition]
failregex = ^<HOST> .* ".*" "ApacheBench/.*"
ignoreregex =
```

### Slowloris

El filtro cuenta respuestas `408 Request Timeout`, típicas de conexiones que se mantienen abiertas sin completar la petición. Bloquea tras 3 en 60 segundos.

![Jail slowloris](img/jail-slowloris.png)
![Filtro slowloris](img/filtro-slowloris.png)

```ini
# Jail
[slowloris]
enabled  = true
port     = http,https
filter   = slowloris
logpath  = /var/log/apache2/access.log
maxretry = 3
findtime = 60
bantime  = 3600

# Filtro: cuenta peticiones que terminan en 408 (tiempo agotado)
[Definition]
failregex = ^<HOST> - - \[.*\] ".*" 408 .*
ignoreregex =
```

### Fuerza bruta en SSH

Utilizo el jail `sshd` y su filtro incluidos en Fail2ban.

![Jail sshd](img/jail-sshd.png)

> La directiva correcta es `enabled = true`; en la captura aparece como `enable`.

## Pruebas y validación

### 1. SYN flood con hping3

```bash
sudo hping3 -S --flood -V -p 80 192.168.124.12
```

El jail `syn-dos` registra como bloqueada la IP atacante, `192.168.124.14`.

![Ataque hping3](img/hping3.png)
![Bloqueo syn-dos](img/ban-syn.png)

> **Análisis:** el jail acumula 413.593 coincidencias, lo que muestra el volumen que genera `--flood` y el coste de registrar cada conexión. En un entorno real habría que limitar ese registro para que no se convierta en otro problema de disponibilidad.

### 2. Saturación con ApacheBench

```bash
ab -n 10000 -c 100 http://192.168.124.12/
```

La primera ejecución completa las 10.000 peticiones en poco más de un segundo. La siguiente se corta con `Connection refused` tras 941, señal de que el bloqueo ya está activo.

![ApacheBench](img/ab.png)
![access.log](img/access-log.png)

> **Análisis:** el bloqueo no es instantáneo. Fail2ban actúa después de leer el registro, por lo que una ráfaga corta puede completarse antes. Conviene combinarlo con limitación de tasa, que actúa en el momento.

### 3. Slowloris

```bash
python3 slowloris.py -s 100 -v 192.168.124.12
```

El jail `slowloris` contabiliza 100 coincidencias y bloquea la IP `192.168.124.100`.

![Bloqueo slowloris](img/ban-slowloris.png)
![Conexiones en el servidor](img/netstat-slowloris.png)

> **Análisis:** la respuesta 408 se registra cuando la conexión ya ha agotado su tiempo, así que la detección es reactiva. La prevención principal debe estar en los tiempos de espera del servidor web.

### 4. Fuerza bruta en SSH

Tras 5 intentos fallidos, el jail `sshd` bloquea la IP `192.168.124.100`.

![Bloqueo SSH](img/ban-ssh.png)

> **Análisis:** el control limita los intentos de adivinación desde una IP, pero no protege frente a ataques distribuidos ni frente a credenciales ya robadas.

## Limitaciones y mejoras

| Limitación | Mejora propuesta |
| --- | --- |
| `syn-dos` con `maxretry = 1` bloquea a cualquier cliente con una sola conexión nueva, también a los legítimos | Subir el umbral, acortar `findtime` y limitar la tasa con `iptables` |
| La acción de `syn-dos` usa `protocol=all` junto con un puerto | Usar `protocol=tcp` y comprobar la regla con `iptables -L -n` |
| El filtro de ApacheBench depende del agente de usuario, fácil de falsificar | Detectar por volumen de peticiones o usar `limit_req` / `mod_evasive` |
| Las IP de origen de un SYN flood pueden estar falsificadas | Activar SYN cookies |
| Fail2ban actúa en el propio servidor y no frena un DDoS que sature el enlace | Protección del proveedor, CDN o servicio anti-DDoS |

## Propuesta de bastionado

Estas medidas son una propuesta posterior a la práctica y **no se han probado en el laboratorio**. Los umbrales son orientativos y deben ajustarse al tráfico real.

```bash
# SYN cookies frente a la saturación de la cola de conexiones
sudo sysctl -w net.ipv4.tcp_syncookies=1

# Descartar SYN que superen la tasa permitida por IP de origen
sudo iptables -I INPUT -p tcp --dport 80 --syn -m hashlimit \
  --hashlimit-above 50/second --hashlimit-burst 100 \
  --hashlimit-mode srcip --hashlimit-name http-syn -j DROP
```

```apache
# Apache (mod_reqtimeout): cortar peticiones demasiado lentas
RequestReadTimeout header=20-40,MinRate=500 body=20,MinRate=500
```

```text
# /etc/ssh/sshd_config: acceso solo con clave (configurar la clave antes)
PasswordAuthentication no
PermitRootLogin no
```

Además, conviene hacer persistentes las reglas de `iptables`, vigilar los bloqueos de Fail2ban y probar la configuración tras cada cambio.

## Conclusiones

Fail2ban permitió detectar y bloquear en el laboratorio los cuatro patrones probados. Es una buena capa de defensa frente a fuerza bruta y ataques desde pocas direcciones, pero no sustituye a una protección anti-DDoS de red. La práctica muestra además que los umbrales deben ajustarse para no bloquear a usuarios legítimos.
