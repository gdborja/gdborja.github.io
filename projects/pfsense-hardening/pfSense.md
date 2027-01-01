<h1 align="center">Diseño de una red corporativa con pfSense</h1>

<p align="center">Segmentación por VLAN, filtrado entre redes, DMZ y publicación de servicios<br>
Módulo de Bastionado de redes y sistemas · Práctica realizada en equipo de tres</p>

## Índice

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Diseño de red](#2-diseño-de-red)
3. [Máquina virtual e instalación](#3-máquina-virtual-e-instalación)
4. [VLANs e interfaces](#4-vlans-e-interfaces)
5. [DHCP](#5-dhcp)
6. [Alias](#6-alias)
7. [Reglas implementadas](#7-reglas-implementadas)
8. [NAT](#8-publicación-de-servicios-nat)
9. [Revisión de seguridad](#9-revisión-de-seguridad)
10. [Configuración corregida](#10-configuración-corregida-propuesta)
11. [Plan de pruebas](#11-plan-de-pruebas)
12. [Bastionado pendiente](#12-bastionado-pendiente)
13. [Conclusiones](#13-conclusiones)

## Resumen ejecutivo

Se ha desplegado pfSense como firewall perimetral e interno de una red corporativa virtualizada, con ocho VLAN, una DMZ con cinco servicios y publicación de puertos hacia el exterior. La revisión posterior detectó **dos hallazgos críticos** (reglas de permiso con origen erróneo y acceso desde la DMZ hacia la red interna), además de fallos en alias, DNS y cifrado de servicios. El informe incluye la configuración corregida y el plan para validarla. **Estado: correcciones pendientes de aplicar y probar.**

## 1. Objetivo y alcance

Instalar y configurar **pfSense CE 2.8.1** en VirtualBox para segmentar una red corporativa, controlar el tráfico entre departamentos y publicar servicios alojados en una DMZ, partiendo de un plan de subneteo previo.

Tras la práctica hice una **auditoría de la configuración** (apartado 9). Las capturas muestran lo implementado; las correcciones del apartado 10 están propuestas y pendientes de validar.

## 2. Diseño de red

Red base `192.168.3.0/24` dividida con VLSM:

| VLAN | Red | Subred | Gateway | Hosts útiles |
|---:|---|---|---|---:|
| 30 | WiFi corporativa | 192.168.3.0/26 | .1 | 62 |
| 50 | VozIP | 192.168.3.64/27 | .65 | 30 |
| 60 | Desarrollo | 192.168.3.96/27 | .97 | 30 |
| 20 | WiFi invitados | 192.168.3.128/27 | .129 | 30 |
| 80 | DMZ | 192.168.3.160/27 | .161 | 30 |
| — | LAN (gestión) | 192.168.3.192/27 | .222 | 30 |
| 70 | I+D | 192.168.3.224/28 | .225 | 14 |
| 40 | Administrativo | 192.168.3.240/29 | .241 | 6 |
| 10 | Comercial | 192.168.3.248/29 | .249 | 6 |

Servidores en la DMZ: Web `.162`, Correo `.163`, Contabilidad `.164`, FTP `.165`, NAS `.166`.

### Topología

```mermaid
flowchart TB
  I((Internet)) --- W[WAN le0]
  W --- F{{pfSense}}
  F --- L[LAN gestión<br>192.168.3.192/27]
  F ---|le2, troncal 802.1Q| S[Switch]
  S --- U[Usuarios<br>VLAN 10, 40, 60, 70]
  S --- R[WiFi<br>VLAN 20, 30]
  S --- V[VozIP<br>VLAN 50]
  S --- D[DMZ VLAN 80<br>servidores .162 a .166]
```

### Matriz de comunicaciones objetivo

| Origen | Servicios DMZ | Internet | Otras redes internas |
|---|---|---|---|
| Departamentos y WiFi corporativa | NAS, FTP, web, contabilidad, correo | Sí | No |
| WiFi invitados | Solo web | Solo web | No |
| VozIP | No | Solo SIP/RTP, DNS y NTP | No |
| DMZ | Misma subred (no pasa por el firewall) | Actualizaciones, DNS y NTP | No |
| LAN gestión | Puertos de gestión | Sí | Según necesidad |

> **Nota de diseño:** las redes /29 solo admiten 5 equipos además del gateway. En producción reservaría margen de crecimiento usando un bloque mayor, por ejemplo `10.0.0.0/16` con una /24 por VLAN.

## 3. Máquina virtual e instalación

Creamos un adaptador virtual en VirtualBox para conectar el host con pfSense.

<img src="img/1.png" alt="Redes solo anfitrión en VirtualBox" width="400">

| Adaptador | Modo | Función |
|---|---|---|
| 1 (`le0`) | Puente | WAN, salida a Internet |
| 2 (`le1`) | Solo anfitrión | LAN de administración |
| 3 (`le2`) | Solo anfitrión | Troncal 802.1Q (interfaz padre de las VLAN) |

<img src="img/2.png" alt="Adaptador 3 de la máquina virtual" width="400">

> Para probar las VLAN con clientes virtuales es preferible usar **Red interna** en el adaptador troncal, con modo promiscuo permitido, porque el adaptador solo anfitrión puede no conservar las etiquetas 802.1Q según el sistema anfitrión.

Seleccionamos **Install pfSense**, con el *keymap* por defecto.

<img src="img/3.png" alt="Menú del instalador" width="500">

Elegimos ZFS en modo **stripe**: la máquina tiene un único disco virtual y un *mirror* o RAID-Z necesita varios. Stripe no ofrece redundancia, y la redundancia tampoco sustituye a las copias de seguridad.

<img src="img/4.png" alt="Tipo de dispositivo virtual ZFS" width="500">
<img src="img/5.png" alt="Selección de disco" width="500">

Desde la consola (opción 2) configuramos la WAN por DHCP y la LAN con IP estática.

<img src="img/6.png" alt="Interfaces WAN y LAN en consola" width="500">

Accedemos a `https://192.168.3.222` con las credenciales de fábrica.

<img src="img/7.png" alt="Acceso a la interfaz web" width="500">

> ⚠️ Las credenciales de fábrica (`admin` / `pfsense`) deben cambiarse en el primer acceso.

## 4. VLANs e interfaces

En **Interfaces → Assignments → VLANs** creamos cada VLAN sobre `le2`, la interfaz que en un entorno físico iría a un puerto *trunk* del switch.

<img src="img/8.png" alt="Menú de VLANs" width="500">
<img src="img/9.png" alt="Creación de la VLAN 10" width="500">

En **Interface Assignments** pulsamos **Add** para convertir cada VLAN en una interfaz lógica (OPTx) con su propia IP, reglas y servicios.

<img src="img/10.png" alt="Añadir la interfaz le2" width="500">
<img src="img/11.png" alt="Interfaz le2 añadida" width="500">
<img src="img/12.png" alt="Añadir la VLAN 10" width="500">
<img src="img/13.png" alt="VLAN 10 asignada a OPT2" width="500">

Repetimos el proceso con el resto.

<img src="img/14.png" alt="Listado de VLANs" width="500">
<img src="img/15.png" alt="Asignación de interfaces" width="500">

En cada interfaz la habilitamos, la renombramos y asignamos la IP de gateway. OPT1 (`le2`) no lleva IP porque solo transporta las VLAN.

<img src="img/16.png" alt="Selección de interfaz" width="500">
<img src="img/17.png" alt="IP de la interfaz Comercial" width="500">
<img src="img/18.png" alt="Interfaz habilitada" width="500">
<img src="img/19.png" alt="Resumen de interfaces" width="500">

## 5. DHCP

En **Services → DHCP Server** activamos DHCP (backend Kea) en las dos redes WiFi. Las redes cableadas requieren direccionamiento estático o su propio ámbito DHCP.

<img src="img/20.png" alt="Menú DHCP" width="500">

**WiFi corporativa**

<img src="img/21.png" alt="DHCP WiFi corporativa" width="500">

**WiFi invitados**

<img src="img/22.png" alt="DHCP WiFi invitados" width="500">

## 6. Alias

Los alias (**Firewall → Aliases**) permiten escribir reglas legibles y cambiar una IP o un puerto en un solo sitio.

<img src="img/23.png" alt="Menú de alias" width="500">
<img src="img/24.png" alt="Alias Redes_internas" width="500">
<img src="img/25.png" alt="Alias creado" width="500">
<img src="img/26.png" alt="Alias por red" width="500">
<img src="img/27.png" alt="Alias de servidores" width="500">
<img src="img/28.png" alt="Alias por servidor" width="500">

**Puertos**

<img src="img/29.png" alt="Puertos de correo" width="500">
<img src="img/30.png" alt="Puertos de gestión" width="500">
<img src="img/31.png" alt="Puertos del NAS" width="500">
<img src="img/32.png" alt="Listado de alias de puertos" width="500">

## 7. Reglas implementadas

pfSense evalúa las reglas en la interfaz **por la que entra** el tráfico, de arriba abajo, y se aplica la primera coincidencia. Lo que no coincide se bloquea.

La intención era: cada departamento accede a NAS, FTP, Web, Contabilidad y Correo, no accede a otras VLAN y sí sale a Internet. Invitados solo debía llegar al servidor web. Las capturas corresponden a la entrega original.

<details><summary>LAN</summary><img src="img/reglas_lan.png" alt="Reglas LAN"></details>
<details><summary>Administrativo</summary><img src="img/reglas_administrativo.png" alt="Reglas Administrativo"></details>
<details><summary>Comercial</summary><img src="img/reglas_comercial.png" alt="Reglas Comercial"></details>
<details><summary>Desarrollo</summary><img src="img/reglas_desarrollo.png" alt="Reglas Desarrollo"></details>
<details><summary>I+D</summary><img src="img/reglas_id.png" alt="Reglas I+D"></details>
<details><summary>WiFi corporativa</summary><img src="img/reglas_wifi_corp.png" alt="Reglas WiFi corporativa"></details>
<details><summary>WiFi invitados</summary><img src="img/reglas_wifi_inv.png" alt="Reglas WiFi invitados"></details>
<details><summary>DMZ</summary><img src="img/reglas_dmz.png" alt="Reglas DMZ"></details>
<details><summary>VozIP</summary><img src="img/reglas_vozip.png" alt="Reglas VozIP"></details>

## 8. Publicación de servicios (NAT)

En **Firewall → NAT → Port Forward** publicamos FTP (21), SMTP (25), POP3 (110), IMAP (143), HTTP (80) y HTTPS (443).

<img src="img/nat.png" alt="Reglas de port forwarding" width="700">

## 9. Revisión de seguridad

| Severidad | Hallazgo | Impacto |
|---|---|---|
| Crítica | Las reglas de permiso usan como origen `X address` (la IP del propio pfSense) en vez de `X subnets` | Los clientes no coinciden con ellas y el bloqueo posterior les impide llegar a los servidores |
| Crítica | La DMZ tiene permisos hacia `Redes_internas` | Un servidor comprometido podría atacar la red interna |
| Alta | `Redes_internas` contiene `192.168.3.192/28` en lugar de I+D (`.224/28`) y no cubre toda la LAN (`.192/27`) | I+D y parte de la LAN, incluido `.222`, quedan fuera del bloqueo |
| Alta | El permiso hacia el gateway abre todos los puertos TCP | Cualquier VLAN, incluida la de invitados si usa `subnets`, podría alcanzar la administración del firewall |
| Alta | Las reglas solo permiten TCP | El DNS por UDP 53 queda bloqueado y falla la navegación por nombre |
| Alta | FTP, POP3 e IMAP publicados sin cifrar | Credenciales expuestas a interceptación |
| Media | Invitados no tiene regla de salida a Internet | La red no cumple su función |
| Media | VozIP solo permite TCP al gateway | No hay reglas para DNS, NTP, SIP ni RTP |
| Media | El alias `Red_ID` apunta a `192.168.3.64/27` (VozIP) | Cualquier regla que lo use afectaría a la red equivocada |
| Baja | La regla de gestión de la LAN usa `LAN address` y queda cubierta por *allow any* | No restringe ni aporta nada |

Los contadores `0/0 B` de las reglas de las VLAN indican que no habían procesado tráfico al tomar las capturas. **Una regla creada no es una regla verificada.**

## 10. Configuración corregida (propuesta)

**Alias:** `Red_ID` = `192.168.3.224/28`; `Redes_internas` con I+D `.224/28` y LAN `.192/27`; nuevo alias `RFC1918` = `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

**Departamentos y WiFi corporativa** (`X` = cada interfaz):

| # | Acción | Protocolo | Origen | Destino | Puerto |
|---:|---|---|---|---|---|
| 1 | Pass | TCP/UDP | X subnets | X address | 53 |
| 2 | Pass | ICMP echo | X subnets | X address | — |
| 3 | Pass | TCP | X subnets | Servidor_NAS | Puertos_NAS |
| 4 | Pass | TCP | X subnets | Servidor_FTP | Puerto_FTP |
| 5 | Pass | TCP | X subnets | Servidor_Web, Servidor_Contabilidad (una regla por cada uno) | Puertos_WEB |
| 6 | Pass | TCP | X subnets | Servidor_Correo | Puertos_Servidor_Correo |
| 7 | Block + log | any | X subnets | This Firewall (self) | any |
| 8 | Block + log | any | X subnets | RFC1918 | any |
| 9 | Pass | any | X subnets | any | any |

**Invitados:** reglas 1, web (80/443), 7 y 8; después, salida a Internet por TCP 80/443 (y UDP 443 para QUIC).

**VozIP:** reglas 1, 7 y 8, más NTP (UDP 123) y SIP/RTP solo hacia la centralita o proveedor (pendiente de definir).

**DMZ:** regla 1, regla 7, regla 8 y salida limitada para actualizaciones (TCP 80/443) y NTP. Ningún permiso hacia redes internas.

**LAN:** permitir `LAN subnets` → `Servidores` en `Puertos_Gestion`. Como siguiente paso, sustituir el *allow any* por permisos concretos.

El FTP interno (regla 4) también viaja sin cifrar: conviene migrarlo a SFTP.

**NAT:** mantener 80, 443 y 25 (recepción de correo entre servidores). Sustituir 110/143 por 995/993, usar 587 con autenticación para el envío de clientes y reemplazar FTP por SFTP o acceso por VPN. Estos cambios exigen configurar TLS en los servidores y actualizar los alias y las reglas.

## 11. Plan de pruebas

| Prueba (desde) | Comando | Esperado | Resultado |
|---|---|---|---|
| Comercial | `nslookup example.com 192.168.3.249` | Resuelve | Pendiente |
| Comercial | `nc -vz 192.168.3.162 443` | Conecta | Pendiente |
| Comercial | `nc -vz 192.168.3.241 443` | Bloqueado | Pendiente |
| Invitados | `curl -I https://example.com` | Responde | Pendiente |
| Invitados | `nc -vz 192.168.3.166 445` | Bloqueado | Pendiente |
| Invitados | `nc -vz 192.168.3.129 443` | Bloqueado | Pendiente |
| DMZ | `nc -vz 192.168.3.222 443` | Bloqueado | Pendiente |
| Exterior (WAN) | `nmap -Pn <IP_WAN>` | Solo puertos publicados | Pendiente |

Evidencias a recoger: salida del comando, **Status → System Logs → Firewall** y contadores de cada regla. Los servicios de destino deben estar en marcha para distinguir un bloqueo de un puerto cerrado.

> En este laboratorio la WAN usa una IP privada. Para probar el NAT desde esa red hay que desactivar *Block private networks* en la WAN, solo en el laboratorio.

## 12. Bastionado pendiente

- Cambiar la contraseña de `admin`, crear usuarios nominales y permitir la administración solo desde la LAN.
- Mantener SSH desactivado o con autenticación por clave.
- Acceso remoto mediante VPN (WireGuard u OpenVPN).
- Enviar los logs a un syslog remoto o SIEM y sincronizar la hora por NTP.
- Guardar copias cifradas de `config.xml` y mantener el sistema actualizado.
- Valorar IDS/IPS (Suricata) y filtrado por reputación (pfBlockerNG).
- Aislar a los clientes entre sí en el punto de acceso de invitados: el tráfico de una misma subred no pasa por el firewall.

## 13. Conclusiones

La práctica cubre el ciclo completo de segmentación: VLANs, direccionamiento, DHCP, alias, filtrado y NAT. La revisión posterior mostró que una configuración puede parecer correcta en pantalla y no cumplir la política: la diferencia entre `address` y `subnets`, un alias mal escrito o una DMZ con acceso hacia dentro cambian por completo el resultado. Por eso cada regla debe validarse con pruebas positivas y negativas.
