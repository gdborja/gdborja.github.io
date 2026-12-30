# Servidor de correo seguro con Postfix y Dovecot

**Laboratorio de ciberseguridad | Ubuntu · Postfix · Dovecot · BIND9 · Roundcube · SPF/DKIM/DMARC · Amavis · ClamAV · SpamAssassin · MailCleaner**

> Proyecto realizado durante el Curso de Especialización en Ciberseguridad en Tecnologías de la Información (2024–2025), en el módulo **Bastionado de Redes y Sistemas**.

## Resumen

Diseñé y configuré un entorno de correo electrónico en Ubuntu para aprender a integrar los servicios de transferencia y recepción de mensajes, el acceso webmail y distintos controles de autenticación, análisis de contenido y filtrado antispam. Como ampliación, desplegué una máquina virtual independiente con **MailCleaner** para estudiar su administración y sus políticas de filtrado.

La actividad se desarrolló en una **red privada de laboratorio**. Se realizaron pruebas locales con mensajes, cabeceras SMTP y registros de servicios. El flujo completo a través de MailCleaner **no llegó a validarse extremo a extremo**, al trabajar con dominios ficticios y direcciones IP privadas.

### Tecnologías utilizadas

| Capa | Tecnología | Función |
| --- | --- | --- |
| Sistema | Ubuntu Server | Servidor principal del laboratorio |
| Resolución DNS | BIND9 | Zona DNS y registros A, MX, SPF, DKIM y DMARC |
| Transferencia SMTP | Postfix | Recepción y envío de mensajes |
| Buzones y autenticación | Dovecot (IMAP/POP3/LMTP) | Acceso y entrega a buzones Maildir |
| Webmail | Roundcube, Apache, PHP, MariaDB | Acceso al correo desde navegador |
| Autenticación de dominio | SPF, OpenDKIM, DMARC | Publicación de políticas y firma de mensajes |
| Filtrado | Amavis, ClamAV, SpamAssassin | Procesamiento, antivirus y detección de spam |
| Pasarela externa | MailCleaner (VM) | Evaluación de una solución antispam independiente |
| Pruebas | Swaks, `postconf`, `systemctl`, logs | Verificación de mensajes, puertos y servicios |

## Arquitectura del laboratorio

```text
               DNS local (BIND9)
             A / MX / SPF / DKIM / DMARC
                        │
                        ▼
                 ┌────────────┐
  Cliente SMTP ──►  Postfix   │◄── OpenDKIM (firma)
                 └─────┬──────┘
                       │ Filtro de contenido
                       ▼
                 ┌────────────┐
                 │   Amavis   │
                 │ ClamAV     │
                 │ SpamAssassin
                 └─────┬──────┘
                       │ Reinyección SMTP
                       ▼
                    Postfix
                       │ LMTP
                       ▼
                 Dovecot / Maildir
                       ▲ IMAP/TLS
                       │
             Roundcube + Apache

  MailCleaner: pasarela externa configurada en VM aparte;
  el tránsito completo de mensajes no se comprobó.
```

**Datos principales del entorno de pruebas:** dominio `cursobastionado.com`, FQDN `mail.cursobastionado.com` e IP privada del servidor `192.168.124.153`. Estos valores son identificadores del laboratorio y **no representan un servidor público en funcionamiento**.

## Desarrollo de la actividad

### 1. Preparación de Ubuntu y configuración DNS

Se asignó un FQDN al servidor, se revisó `/etc/hosts` y se definió una IP estática. Después, con BIND9, se configuró la zona `cursobastionado.com`, incluyendo el registro MX que apunta al servidor de correo.

```bash
sudo hostnamectl set-hostname mail.cursobastionado.com
hostname -f
sudo apt install bind9 -y
sudo nano /etc/bind/named.conf.local
sudo systemctl restart bind9
```

Ejemplo simplificado de la zona usada en el ejercicio:

```dns
$TTL 604800
@    IN SOA mail.cursobastionado.com. root.localhost. (
          2 604800 86400 2419200 604800 )
@    IN NS  mail.cursobastionado.com.
@    IN MX  10 mail.cursobastionado.com.
mail IN A   192.168.124.153
```

![Zona DNS configurada en BIND9](assets/capturas/captura-007.png)

La resolución interna se comprobó con `ping mail.cursobastionado.com`. Para un despliegue real sería necesario publicar y verificar los registros en DNS público, configurar PTR/rDNS y revisar la conectividad y reputación SMTP.

### 2. Instalación y validación de Postfix

Se instaló **Postfix** como MTA, seleccionando *Sitio de Internet* y el dominio de correo durante el asistente. En las evidencias se observa **Postfix 3.8.6**. Después se revisaron sus sockets, su registro de actividad y las rutas de entrega local.

```bash
sudo apt install postfix
postconf mail_version
sudo ss -lnpt | grep master
postconf mail_spool_directory
sudo systemctl status postfix
```

También se efectuó un envío de prueba a un usuario local mediante la interfaz de `sendmail`:

```bash
printf 'Subject: Prueba local\n\nMensaje de prueba\n' | sendmail operador@cursobastionado.com
sudo cat /var/mail/operador
```

![Comprobación de recepción del correo en el buzón local](assets/capturas/captura-015.png)

Posteriormente se trabajó con la configuración de `main.cf`, dominios de buzones virtuales y el servicio **Submission (587)** en `master.cf`. La actividad utilizó asimismo un archivo `main.cf` facilitado en la plataforma formativa; ese contenido completo no se incluye como archivo de configuración reproducible.

### 3. Dovecot: buzones virtuales y acceso IMAP

Se instalaron los componentes de Dovecot y se estableció almacenamiento **Maildir** para los dominios virtuales, con un usuario de servicio `vmail`. Se configuraron los servicios IMAP/IMAPS, POP3/POP3S y LMTP, así como un socket de autenticación para integrar Postfix con Dovecot.

```bash
sudo apt install -y dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd
sudo mkdir -p /var/mail/vhosts/cursobastionado.com
sudo systemctl restart postfix dovecot
sudo systemctl status postfix dovecot
```

Configuración esencial documentada en `/etc/dovecot/conf.d/10-mail.conf`:

```ini
mail_location = maildir:/var/mail/vhosts/%d/%n
```

Se habilitó `ssl = required` y se trabajó con autenticación basada en un fichero de usuarios de prueba. **Este último enfoque se empleó para el ejercicio; no debe trasladarse a producción con contraseñas en claro**. En un entorno real utilizaría hashes robustos, permisos mínimos y certificados TLS válidos.

![Estado de los servicios Postfix y Dovecot](assets/capturas/captura-043.png)

### 4. Roundcube: interfaz web de correo

La siguiente fase incorporó **Apache2**, extensiones de **PHP**, **MariaDB** y **Roundcube**, de modo que el laboratorio pudiera acceder a los buzones a través de una interfaz web. Se creó un VirtualHost HTTPS, se activó `mod_ssl` y se añadió resolución local en el equipo Windows de pruebas.

```bash
sudo apt install apache2 -y
sudo apt install mariadb-server mariadb-client -y
sudo apt install roundcube -y
sudo a2enmod ssl
sudo a2ensite cursobastionado.com-ssl.conf
sudo systemctl reload apache2
```

La actividad empleó un certificado de prueba (*snakeoil*), por lo que el navegador podía advertir de que la conexión no era de confianza. El uso de HTTPS no implica que un certificado de laboratorio sea válido para un servicio público.

![Acceso a Roundcube en el laboratorio](assets/capturas/captura-057.png)

### 5. Autenticación de mensajes: SPF, DKIM y DMARC

Se incorporaron tres mecanismos complementarios para reducir la suplantación del dominio y mejorar el tratamiento de mensajes:

**SPF.** Se creó un registro TXT con los emisores autorizados y se añadió la política `postfix-policyd-spf-python` para comprobar el SPF de mensajes entrantes.

```dns
@ IN TXT "v=spf1 ip4:192.168.124.153 a:mail.cursobastionado.com -all"
```

```bash
sudo apt install postfix-policyd-spf-python
sudo systemctl restart postfix
```

Se utilizó **Swaks** para enviar correos de prueba y examinar sus cabeceras. Una de las capturas muestra expresamente `Received-SPF: Pass` para la IP privada del laboratorio.

![Cabecera de correo con resultado Received-SPF Pass](assets/capturas/captura-064.png)

**DKIM.** Se instaló **OpenDKIM**, se generó un par de claves para el dominio, se publicó la clave pública en DNS y se enlazó el firmador con Postfix mediante un socket Milter.

```bash
sudo apt install opendkim opendkim-tools -y
sudo gpasswd -a postfix opendkim
# Se crearon los ficheros signing.table, key.table y trusted.hosts.
# La clave privada quedó almacenada localmente; no se publica aquí.
```

Fragmento de `main.cf` documentado en el ejercicio:

```ini
milter_default_action = accept
milter_protocol = 6
smtpd_milters = local:opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```

Se comprobó la presencia de una cabecera `DKIM-Signature` en los mensajes enviados. Esto acredita que **se añadía una firma**, aunque no equivale por sí solo a una validación `dkim=pass` realizada por otro receptor.

![Cabecera DKIM-Signature en un mensaje de prueba](assets/capturas/captura-079.png)

**DMARC.** Se configuró una política DNS de cuarentena para el dominio y sus subdominios, con alineación relajada y dirección para informes agregados:

```dns
_dmarc IN TXT "v=DMARC1; p=quarantine; sp=quarantine; rua=mailto:admin@cursobastionado.com; adkim=r; aspf=r;"
```

El ejemplo anterior usa el nombre relativo `_dmarc` dentro de la zona de BIND9; el documento original muestra el mismo objetivo de política con el nombre completo. No se documentó una prueba externa completa de cumplimiento DMARC.

### 6. Filtrado de contenido: Amavis, ClamAV y SpamAssassin

Se instaló **Amavis** como intermediario en el procesamiento del correo y se conectó con Postfix a través de SMTP local. Después se añadió **ClamAV** para el análisis antivirus y **SpamAssassin** para la puntuación y detección de spam.

```bash
sudo apt install amavisd-new -y
sudo apt install clamav clamav-daemon -y
sudo apt install spamassassin -y
sudo systemctl restart amavis postfix
```

Parámetros utilizados en `/etc/postfix/main.cf` para enviar los mensajes a Amavis:

```ini
content_filter = smtp-amavis:[127.0.0.1]:10024
smtpd_proxy_options = speed_adjust
```

La documentación también contiene la configuración del transporte de reinyección en `master.cf`, la activación del análisis de virus desde Amavis y pruebas usando **Swaks** y los logs del servicio.

![Captura de las verificaciones de filtrado con SpamAssassin y Amavis](assets/capturas/captura-102.png)

### 7. MailCleaner: estudio de una pasarela antispam externa

Como ampliación de la actividad, se importó una máquina virtual de **MailCleaner** y se configuraron dos adaptadores de red: uno para comunicar la pasarela con la red de correo y otro para acceder a su interfaz administrativa.

![Máquina virtual MailCleaner utilizada en la práctica](assets/capturas/captura-103.png)

En la consola y el panel web se revisaron la configuración de interfaces y DNS, el dominio gestionado, el servidor de entrega, las políticas de spam y adjuntos, las listas blancas y negras, las cuarentenas, el rastreo y la monitorización.

![Configuración del dominio de ejemplo en MailCleaner](assets/capturas/captura-122.png)

**Limitación importante:** se completó la configuración administrativa, pero no se verificó el paso completo de mensajes reales a través de la pasarela porque no existía resolución pública del dominio ni conectividad SMTP desde Internet. Por tanto, no se presenta como un sistema antispam probado en producción.

## Evidencias y resultados

| Comprobación | Resultado documentado |
| --- | --- |
| Resolución del FQDN local | Respuesta de `mail.cursobastionado.com` en la red privada |
| Postfix | Instalación y arranque; envío y recepción de correo local |
| Dovecot | Servicio en ejecución y configuración de buzones virtuales |
| Roundcube | Acceso al webmail mediante navegador en el laboratorio |
| SPF | Captura de cabecera `Received-SPF: Pass` en una prueba local |
| DKIM | Captura con cabecera `DKIM-Signature` |
| DMARC | Registro TXT de política incorporado a la zona |
| Amavis / ClamAV / SpamAssassin | Integración configurada, registros y pruebas documentados |
| MailCleaner | Interfaz y políticas configuradas; **flujo extremo a extremo no comprobado** |

**Nota sobre SPF:** el texto de la memoria original habla en un punto de `SPF: none`, mientras que la captura correspondiente muestra `Received-SPF: Pass`. Se mantiene aquí la evidencia visual y se señala la discrepancia para no dar por hecha una validación más amplia que la mostrada.

## Consideraciones de seguridad y mejoras

Se trata de un laboratorio educativo realizado en 2025, no de una receta de producción. Como siguiente iteración habría que:

1. Publicar el dominio en DNS real, validar MX, A/AAAA, PTR, SPF, DKIM y DMARC con consultas externas, y verificar entregabilidad hacia proveedores reales.
2. Sustituir los certificados de ejemplo por certificados TLS de confianza y limitar puertos y exposición mediante un cortafuegos activo.
3. Eliminar credenciales de demostración y autenticación con contraseñas en texto claro; aplicar hashes, permisos mínimos y gestión segura de secretos.
4. Confirmar las rutas de correo, el estado real de los filtros y los resultados de pruebas negativas con **EICAR** y patrones de spam de prueba, evitando atribuir verificaciones que no figuran en la memoria.
5. Montar dos servidores de correo de laboratorio para probar el tránsito y las cuarentenas de MailCleaner de extremo a extremo, y documentar registros, rechazos, falsos positivos y recuperación.

## Documentación paso a paso con todas las imágenes

Esta sección reproduce la actividad original en su secuencia de trabajo e **incluye las 136 capturas** junto a las instrucciones y comprobaciones correspondientes. Las imágenes son las extraídas del documento Word de la práctica; puedes ampliar cualquier captura desde GitHub o desde la página del proyecto.

> **Contexto:** es una práctica formativa realizada en 2025. Algunas decisiones (certificados de laboratorio, configuración de usuarios, DNS interno) no serían apropiadas para producción. Los resultados y limitaciones deben interpretarse como pruebas del laboratorio.

<!-- INICIO_DOCUMENTACION_COMPLETA -->

### 1 · Introducción

En la presente actividad se ha lleva cabo la instalación y configuración de un servidor de correo seguro en un entorno Ubuntu, integrando de forma conjunta tanto el agente de transferencia de correo (MTA) Postfix como el agente de entrega (MDA) Dovecot. El proceso abarca desde la preparación del entorno –incluyendo la definición del FQDN, la configuración de DNS con Bind y ajustes de red mediante Netplan– hasta la implementación de mecanismos de seguridad avanzados como SPF, DKIM y DMARC, que garantizan la autenticidad y protección de los mensajes. Asimismo, se integrarán soluciones de antivirus y antispam mediante Amavis, ClamAV y SpamAssassin, complementando la infraestructura con un sistema de webmail basado en Roundcube y, opcionalmente, la instalación de un sistema antispam externo (Mailcleaner).

### 2 · Desarrollo

#### 2.1 · Preparación de entorno

Antes de instalar Postfix vamos a realizar una serie de modificaciones en el sistema para que esté todo correcto.

##### 2.1.1 · Poner un hostname correcto al servidor

Postfix utiliza el hostname del servidor para identificarse al comunicarse con otros MTAs. Este hostname puede ser una simple palabra, común en PCs, o un FQDN, necesario para servidores de correo en internet. El FQDN, como mail.midominio.com, aparece en el banner del servidor smtpd. Algunos MTAs rechazarán mensajes si el banner no es un FQDN e incluso comprobarán con el DNS si el FQDN resuelve a la IP del servidor de correo.

Utilizaremos el comando **hostname –f** para saber que hostname tiene nuestro servidor.

![Captura 001 — 2.1.1 — Poner un hostname correcto al servidor](assets/capturas/captura-001.png)

Tras ver que nuestro servidor no se asemeja a un FQDN, utilizamos el comando **hostnamectl set-hostname** para asignarle uno**.**

![Captura 002 — 2.1.1 — Poner un hostname correcto al servidor](assets/capturas/captura-002.png)

Además, deberíamos tener en cuenta el fichero **/etc/hosts** para indicar que el dominio se resuelva. Acabamos reiniciando la máquina.

![Captura 003 — 2.1.1 — Poner un hostname correcto al servidor](assets/capturas/captura-003.png)

##### 2.1.2 · Configurar registros DNS para servidor de correos

Se necesita configurar los registros DNS, incluyendo entradas MX para los servidores de correo. Esto suele hacerse con el proveedor de hosting, pero en este caso se configurará en una máquina Ubuntu utilizando Bind para ofrecer el servicio DNS.

Para instalar bind utilizaremos el comando **sudo apt install bind9**

![Captura 004 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-004.png)

A continuación, configuraremos bind9. Localizaremos y editaremos el archivo **/etc/bind/named.conf.local** para indicarle como se llama nuestra “zona” y configurarla. Aquí estableceremos cual va a ser nuestro dominio. En nuestro caso hemos elegido el dominio “cursobastionado.com”. Tener en cuenta el uso de comillas ""

![Captura 005 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-005.png)

Creamos un archivo llamado "cursobastionado.db" en la carpeta **/etc/bind/**, copiando y renombrando el archivo **db.local**. Esto facilitará la edición de datos sin tener que escribir todo el archivo desde cero.

![Captura 006 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-006.png)

Editamos el fichero cursobastionado.db para que contenga lo siguiente.

![Captura 007 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-007.png)

Reiniciamos bind para aplicar los cambios.

![Captura 008 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-008.png)

Establecemos una dirección IP estática.

![Captura 009 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-009.png)

Si ahora hacemos un ping a mail.cursobastionado.com responderá la propia máquina Ubuntu. Tener en cuenta el fichero /etc/hosts

![Captura 010 — 2.1.2 — Configurar registros DNS para servidor de correos](assets/capturas/captura-010.png)

#### 2.2 · Instalación de Postfix

Comenzaremos ejecutando el comando sudo apt install postfix para instalar el servidor de correo Postfix y seguidamente nos saldrá una ventana con el instalador.

![Captura 011 — 2.2 — Instalación de Postfix](assets/capturas/captura-011.png)

Establecemos el nombre de dominio cursobastionado.com

![Captura 012 — 2.2 — Instalación de Postfix](assets/capturas/captura-012.png)

Tras finalizar la instalación mostramos la versión de Postfix que hemos instalado.

![Captura 013 — 2.2 — Instalación de Postfix](assets/capturas/captura-013.png)

Mostramos el puerto de escucha que abre el servidor.

![Captura 014 — 2.2 — Instalación de Postfix](assets/capturas/captura-014.png)

Cuando instalamos Postfix, el binario de sendmail se encuentra en **/usr/sbin/sendmail**. Podemos utilizar este binario para enviar un correo al usuario local operador.

echo “test email” \| sendmail <operador@cursobastionado.com> y comprobaremos la recepción en el fichero **/var/mail/operador.** También es posible encontrar el buzón en el directorio **/var/spool/mail**

![Captura 015 — 2.2 — Instalación de Postfix](assets/capturas/captura-015.png)

Para conocer el buzón de los usuarios utilizaremos el comando **postconf mail_spool_directory.**

![Captura 016 — 2.2 — Instalación de Postfix](assets/capturas/captura-016.png)

El log de Postfix se almacena en **/var/log/mail.log**.

![Captura 017 — 2.2 — Instalación de Postfix](assets/capturas/captura-017.png)

Para agilizar la configuración y evitar fallos durante la modificación de postfix, vamos a descargarnos el fichero **main.cf** de la plataforma y lo cambiaremos por el que tenemos por defecto en nuestra máquina Ubuntu.

En el directorio **/etc/postfix** vamos a crear una copia del fichero **main.cf** original.

![Captura 018 — 2.2 — Instalación de Postfix](assets/capturas/captura-018.png)

Copiamos el fichero descargado en el directorio.

![Captura 019 — 2.2 — Instalación de Postfix](assets/capturas/captura-019.png)

Reiniciamos el servicio para que se apliquen los cambios realizados.

![Captura 020 — 2.2 — Instalación de Postfix](assets/capturas/captura-020.png)

Para enviar correos desde múltiples dominios en el servidor, se deben configurar los virtual_mailbox. Editaremos o crearemos el fichero /**etc/postfix/virtual_mailbox_domains** e introducimos en este nuestro dominio.

![Captura 021 — 2.2 — Instalación de Postfix](assets/capturas/captura-021.png)

Usamos el comando **postmap** para cambiar el fichero creado a un formato reconocible por Postfix.

![Captura 022 — 2.2 — Instalación de Postfix](assets/capturas/captura-022.png)

Ahora vamos a instalar **dovecot** para permitir que los clientes gestores de correo tipo Outlook o incluso gestores de webmail puedan enviar y recibir correo utilizando nuestro servidor, para ello, primero necesitamos descomentar la línea submission del fichero master.cf para activar el servicio SMTP.

![Captura 023 — 2.2 — Instalación de Postfix](assets/capturas/captura-023.png)

Reiniciamos el servicio para que se apliquen los cambios.

![Captura 024 — 2.2 — Instalación de Postfix](assets/capturas/captura-024.png)

#### 2.3 · Instalación y configuración de dovecot

##### 2.3.1 · Abrir puertos en el firewall

Ubuntu no lleva activado el firewall por defecto. Si lo tenemos activado, necesitamos abrir los puertos siguientes para acceder a webmail, recibir y enviar correo.

**sudo ufw allow 80,443,587,465,143,993/tcp**

Si utilizamos POP3 para gestionar el correo, necesitamos abrir también el puerto 110 y 995.

**sudo ufw allow 110,995/tcp**

En nuestro caso no tenemos el firewall habilitado.

Si viéramos ahora los puertos en escucha de postfix veríamos el puerto 587 (Submission) escuchando, el cual permitiría conexiones mediante encriptación TLS utilizando certificados

![Captura 025 — 2.3.1 — Abrir puertos en el firewall](assets/capturas/captura-025.png)

##### 2.3.2 · Instalación de Dovecot

Instalamos los paquetes necesarios; **sudo apt install -y dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd**

![Captura 026 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-026.png)

Cambiamos la línea que viene por defecto ya que antes hemos activado los virtual_mailbox del fichero **/etc/dovecot/conf.d/10-mail.conf** por **mail_location = maildir:/var/mail/vhosts/%d/%n**

![Captura 027 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-027.png)

Ahora debemos de crear el subdirectorio del dominio dentro de **/var/mail/vhosts**.

![Captura 028 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-028.png)

Creamos el usuario y grupo **Vmail** para el servicio de dovecot.

![Captura 029 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-029.png)

![Captura 030 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-030.png)

Asignamos los derechos del directorio al usuario y grupo creado.

![Captura 031 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-031.png)

Editamos el fichero **/etc/dovecot/conf.d/10-master.conf** y activamos los servicios imaps, pop3s y lmpt.

![Captura 032 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-032.png)

![Captura 033 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-033.png)

Para el servicio lmtp ponemos el siguiente código.

![Captura 034 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-034.png)

Localizamos la configuración de autenticación de Dovecot que se encuentra comentada en la sección **Postfix smtp-auth** y lo cambiamos por el siguiente código.

![Captura 035 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-035.png)

Configuramos Dovecot para usar autenticación segura. Editamos el fichero **/etc/dovecot/conf.d/10-auth.conf** y buscamos la línea \# disable_plaintext_auth = yes y la descomentamos.

![Captura 036 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-036.png)

Buscamos la línea auth_mechanisms = plain y la cambiamos por auth_mechanisms = plain login

![Captura 037 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-037.png)

Desactivamos el método de autenticación por defecto de Dovecot que requiere que los usuarios tengan una cuenta del sistema para utilizar el servicio de email comentando la línea **!include auth-system.conf.ext** y descomentando **!include auth-passwdfile.conf.ext**

![Captura 038 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-038.png)

Continuamos editando el fichero **/etc/dovecot/conf.d/auth-passwdfile.conf.ext** de contraseñas de Dovecot.

![Captura 039 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-039.png)

Creamos el fichero de contraseñas **/etc/dovecot/dovecot-users**. Este fichero es una base de datos en texto sin cifrar.

![Captura 040 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-040.png)

Configuramos Dovecot para usar el certificado SSL. Abrimos el fichero **/etc/dovecot/conf.d/10-ssl.conf** y cambiamos la línea ssl = yes por ssl = required

![Captura 041 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-041.png)

Salvamos y reiniciamos los servicios.

![Captura 042 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-042.png)

![Captura 043 — 2.3.2 — Instalación de Dovecot](assets/capturas/captura-043.png)

#### 2.4 · Instalación y configuración de roundcube

Para probar el servidor de correo instalaremos un gestor de correo webmail llamado rouncube. Para poder instalar un servidor de correo en Ubuntu que sea accesible vía web es indispensable instalar Apache.

Lanzaremos el comando **sudo apt install apache2**

![Captura 044 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-044.png)

Comprobamos que tenemos acceso al servidor vía web

![Captura 045 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-045.png)

Ahora instalaremos los paquetes necesarios de php para el cliente de correo roundcube.

![Captura 046 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-046.png)

Y para finalizar las dependencias necesarias, instalaremos el servidor de bases de datos, por ejemplo, maría-db.

![Captura 047 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-047.png)

Activamos MariaDB para que se ejecute en el inicio.

![Captura 048 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-048.png)

Securizamos la instalación de maría-db

![Captura 049 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-049.png)

Seguidamente podemos realizar la instalación del cliente dovecot.

![Captura 050 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-050.png)

![Captura 051 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-051.png)

Creamos el fichero **/etc/apache2/sites-available/cursobastionado.com-ssl.conf** de configuración ssl para nuestro dominio en el servidor apache

![Captura 052 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-052.png)

Activamos SSL

![Captura 053 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-053.png)

Activamos el sitio.

![Captura 054 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-054.png)

Reiniciamos el servidor apache.

![Captura 055 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-055.png)

En nuestra máquina Windows editamos nuestro fichero host dentro de c:\windows\system32\drivers\etc\hosts añadiendo la dirección IP del servidor y el nombre del sitio para que pueda traducir este último.

![Captura 056 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-056.png)

Probamos a entrar `https://webmail.cursobastionado.com/mail` (URL interna del laboratorio)

![Captura 057 — 2.4 — Instalación y configuración de roundcube](assets/capturas/captura-057.png)

#### 2.5 · Protocolos de suplantación de identidad en correos electrónicos.

Las herramientas SPF, DKIM y DMARC tienen la misión conjunta de comprobar la autenticidad y veracidad de los correos entrantes. De esta forma se garantiza, en la medida de lo posible, la suplantación de identidad. En esta segunda parte procederemos a estudiar estos tres protocolos SPF, DKIM, DMARC.

##### 2.5.1 · Configuración de Sender Policy Framework SPF para correo enviado.

La protección SPF verifica qué servidores están autorizados a enviar correos en nombre de un dominio. El servidor receptor consulta el DNS del dominio para obtener la lista de equipos permitidos. Para habilitar SPF, debes registrar en el DNS de tu dominio cuáles equipos están autorizados a enviar correos.

Un ejemplo simple para la configuración SPF en el servidor DNS de cursobastionado.com podría ser el siguiente, donde se indican en los parámetros ip4 los equipos autorizados.

**v=spf1 +ip4:192.168.124.153 +a:mail.cursobastionado.com -all**

Vamos a editar el fichero **/etc/bind/cursobastionado.db** y vamos a añadir la línea SPF anterior.

; BIND data file for cursobastionado.com

$TTL 604800

@ IN SOA mail.cursobastionado.com. root.localhost. (

2 ; Serial

604800 ; Refresh

86400 ; Retry

2419200 ; Expire

604800 ; Negative Cache TTL

)

; Registros NS

@ IN NS mail.cursobastionado.com.

; Registro MX

@ IN MX 10 mail.cursobastionado.com.

; Registros A

@ IN A 192.168.124.153

mail IN A 192.168.124.153

; Registro SPF

@ IN TXT "v=spf1 ip4:192.168.124.153 a:mail.cursobastionado.com -all"

![Captura 058 — 2.5.1 — Configuración de Sender Policy Framework SPF para correo enviado.](assets/capturas/captura-058.png)

##### 2.5.2 · Configuración de Sender Policy Framework SPF para correo recibido.

También necesitamos que nuestro servidor Postfix chequee los registros SPF de los correos recibidos de otros dominios.

Primero, instalaremos los paquetes requeridos

**sudo apt install postfix-policyd-spf-python**

![Captura 059 — 2.5.2 — Configuración de Sender Policy Framework SPF para correo recibido.](assets/capturas/captura-059.png)

Editaremos el fichero de Postfix

**sudo nano /etc/postfix/master.cf** y añadiremos las siguientes líneas al final del fichero, las cuales le dicen a Postfix que inicie el demonio SPF policy cuando inicie Postfix.

**policyd-spf unix - n n - 0 spawn user=policyd-spf argv=/usr/bin/policyd-spf**

![Captura 060 — 2.5.2 — Configuración de Sender Policy Framework SPF para correo recibido.](assets/capturas/captura-060.png)

Ahora, editamos el fichero **main.cf** de Postfix y añadiremos las siguientes líneas al final del fichero. La primera línea especifica el timeout, las siguientes líneas imponen una restricción a los mensajes entrantes, rechazando los mensajes no autorizados y chequeando los registros SPF.

![Captura 061 — 2.5.2 — Configuración de Sender Policy Framework SPF para correo recibido.](assets/capturas/captura-061.png)

Reiniciamos el servicio.

![Captura 062 — 2.5.2 — Configuración de Sender Policy Framework SPF para correo recibido.](assets/capturas/captura-062.png)

Ahora la próxima vez que recibamos un email de un dominio que tenga un registro SPF podremos ver el resultado del chequeo en la cabecera del email recibido tal y como se muestra en la siguiente línea. ”Received-SPF: Pass (sender SPF authorized).”

###### 2.5.2.1 · Verificación SPF

Para realizar esta prueba utilizaremos la herramienta **SWaks** para enviar un correo desde la línea de comando ya que desde el panel de **RoundCube** no muestra información SPF en la cabecera.

![Captura 063 — 2.5.2.1 — Verificación SPF](assets/capturas/captura-063.png)

Comprobamos la cabecera del mensaje y aún con la configuración que hemos realizado, vemos que la verificación SPF es none lo que significa que no se realizó una verificación SPF para el dominio o que el servidor que envió el correo no tiene un registro SPF configurado.

![Captura 064 — 2.5.2.1 — Verificación SPF](assets/capturas/captura-064.png)

##### 2.5.3 · Configuración de DomainKeys Identified Mail DKIM.

La protección DKIM se encarga de firmar el mensaje para autenticar el emisor, haciendo uso de un par de claves pública-privada. A parte de ello, pretende garantizar la integridad del mensaje, es decir, que no sea modificado por ninguna entidad intermedia.

Comenzamos instalando **opendkim** utilizando el comando **sudo apt install opendkim opendkim-tools**

![Captura 065 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-065.png)

Ahora añadimos al usuario postfix al grupo opendkim.

![Captura 066 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-066.png)

Editamos el archivo **/etc/opendkim.conf** y descomentamos las líneas "Mode y SubDomains" y Añadimos las siguientes líneas.

![Captura 067 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-067.png)

Del mismo modo, añadimos las siguientes líneas al final del fichero.

![Captura 068 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-068.png)

Continuamos creando la estructura de directorios donde se guardan las claves privadas y configurando directorios y permisos para OpenDkim

![Captura 069 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-069.png)

Añadimos el dominio cursobastionado.com al fichero signing.table.

![Captura 070 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-070.png)

Indicamos donde estará la llave privada.

![Captura 071 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-071.png)

De la misma forma, lo añadimos a trusted.hosts.

![Captura 072 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-072.png)

Creamos el directorio **/etc/opendkim/keys/cursobastionado.com** donde generamos las claves para el dominio cursobastionado.com y establecemos como propietario a opendkim del fichero de las claves.

![Captura 073 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-073.png)

Listamos el fichero /etc/opendkim/keys/cursobastionado.com/default.txt que contiene la clave pública DKIM para el dominio.

![Captura 074 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-074.png)

Ahora debemos copiar el contenido anterior quitando los paréntesis y dejando solo la doble comilla que engloba de la versión del DKIM y el final de la clave y pegarlo al final del fichero **/etc/bind/cursobastionado.db**

![Captura 075 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-075.png)

Para finalizar, nos faltaría conectar postfix con opendkim para firmar todos los correos salientes.

![Captura 076 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-076.png)

Volvemos a editar el fichero de configuración **/etc/opendkim.conf** y cambiamos la línea **Socket local:/run/opendkim/opendkim.sock** por **Socket local:/var/spool/postfix/opendkim/opendkim.sock**

![Captura 077 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-077.png)

Editamos el fichero **/etc/postfix/main.cf** y al final de todo añadimos las líneas.

![Captura 078 — 2.5.3 — Configuración de DomainKeys Identified Mail DKIM.](assets/capturas/captura-078.png)

##### 2.5.3.1 · Verificación DKIM

Reiniciamos opendkim y postfix y finalizamos enviando un mensaje como hicimos anteriormente para comprobar la cabecera.

![Captura 079 — 2.5.3.1 — Verificación DKIM](assets/capturas/captura-079.png)

##### 2.5.4 · Configuration de Domain-based Message Authentication, Reporting & Conformance DMARC

La protección DMARC se encarga de indicar al servidor destinatario qué hacer con el correo si las valoraciones dadas por SPF y DKIM han determinado que el mensaje es una suplantación de identidad. Por lo tanto, para que un mensaje sea validado por DMARC, debe pasar la autenticación SPF y/o la autenticación DKIM. Al contrario que podríamos pensar, esta decisión no la toma exclusivamente el servidor destino. Si yo soy el propietario del dominio cursobastionado.com

Comenzamos añadiendo lo siguiente al final del fichero **/etc/bind/cursobastionado.db**

**_dmarc.cursobastionado.com IN TXT "v=DMARC1; p=quarantine; sp=quarantine; rua=mailto:admin@cursobastionado.com; adkim=r; aspf=r;"**

![Captura 080 — 2.5.4 — Configuration de Domain-based Message Authentication, Reporting & Conformance DMARC](assets/capturas/captura-080.png)

##### 2.5.5 · Configuration de Clam, Amavis, SpamAssassin

En esta sección vamos a mejorar la seguridad de nuestro servidor de correo añadiéndole un antivirus y un sistema antispam

##### 2.5.5.1 · Instalación de Amavis

Para instalar amavis ejecutaremos el siguiente comando **sudo apt install amavisd-new –y**

![Captura 081 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-081.png)

Una vez que se ha instalado, arranca automáticamente. Podemos comprobarlo con el comando **systemctl status amavis.** Por defecto escucha en el puerto 10024 y se ejecuta con el usuario “amavis”.

![Captura 082 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-082.png)

Activamos el arranque automático al inicio del sistema.

![Captura 083 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-083.png)

Para ver los logs de Amavis podemos utilizar el comando **sudo journalctl -eu amavis.**

![Captura 084 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-084.png)

Para que Amavis pueda trabajar con ficheros adjuntos de los correos instalaremos los siguientes paquetes: **sudo apt install arj bzip2 cabextract cpio rpm2cpio file gzip lhasa nomarch pax rar unrar p7zip-full unzip zip lrzip lzip liblz4-tool lzop unrar-free.clea**

![Captura 085 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-085.png)

Si el servidor no tiene un nombre (FQDN), Amavis falla al iniciar, por lo tanto, es recomendado ponerle un nombre directamente en el fichero de configuración. sudo **nano /etc/amavis/conf.d/05-node_id**

![Captura 086 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-086.png)

Reiniciamos para aplicar los cambios.

![Captura 087 — 2.5.5.1 — Instalación de Amavis](assets/capturas/captura-087.png)

##### 2.5.5.2 · Integrar Postfix con Amavis

Amavis trabaja como un proxy SMTP. Los correos llegan a Amavis a través de smtp, los procesa y los devuelve al MTA mediante otra conexión smtp.

Editamos el fichero de configuración de postfix /etc/postfix/main.cf y añadimos las siguientes líneas al final del fichero.

![Captura 088 — 2.5.5.2 — Integrar Postfix con Amavis](assets/capturas/captura-088.png)

Continuamos editando el fichero **/etc/postfix/master.cf** para añadirles las siguientes líneas al final del fichero.

![Captura 089 — 2.5.5.2 — Integrar Postfix con Amavis](assets/capturas/captura-089.png)

Finalizamos reiniciando el servicio de postfix para que se habilite toda la configuración realizada.

![Captura 090 — 2.5.5.2 — Integrar Postfix con Amavis](assets/capturas/captura-090.png)

##### 2.5.5.3 · Integrar Amavis con ClamAV

Ahora que Postfix puede pasar los mensajes entrantes a Amavis, necesitamos instalar el antivirus CalmAV e integrarlo con Amavis para que los mensajes entrantes sean escaneados.

Comenzamos instalando ClamAV.

![Captura 091 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-091.png)

Comprobamos el estado del servicio encargado de actualizar el antivirus

![Captura 092 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-092.png)

Comprobamos el servicio del antivirus.

![Captura 093 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-093.png)

Continuamos editando el fichero **/etc/amavis/conf.d/15-content_filter_mode** para activar el chequeo de virus en Amavis. Descomentamos las siguientes líneas.

![Captura 094 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-094.png)

Seguimos añadiendo el usuario clamv al grupo amavis.

![Captura 095 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-095.png)

Reiniciamos Amavis y ClamAV para que se apliquen los cambios.

![Captura 096 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-096.png)

Podemos ver que ahora Amavis está usando ClamAV para escanear virus

![Captura 097 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-097.png)

Enviamos un mail con Swaks y comprobamos la cabecera.

![Captura 098 — 2.5.5.3 — Integrar Amavis con ClamAV](assets/capturas/captura-098.png)

##### 2.5.5.4 · Integrar Spam Filtering (SpamAssassin) en Amavis

SpamAssassin filtrará el spam en los correos. Lo instalaremos y configuraremos con Amavis.

Comenzamos instalando spamassasin y sus dependencias

![Captura 099 — 2.5.5.4 — Integrar Spam Filtering (SpamAssassin) en Amavis](assets/capturas/captura-099.png)

Editamos el fichero de configuración de Amavis y descomentamos las líneas @bypass_spam_checks_maps = ( \\bypass_spam_checks, \\bypass_spam_checks_acl, \\bypass_spam_checks_re);

![Captura 100 — 2.5.5.4 — Integrar Spam Filtering (SpamAssassin) en Amavis](assets/capturas/captura-100.png)

Reiniciamos Amavis.

![Captura 101 — 2.5.5.4 — Integrar Spam Filtering (SpamAssassin) en Amavis](assets/capturas/captura-101.png)

Enviamos un correo con Swak y comprobamos los logs de de amavis.

![Captura 102 — 2.5.5.4 — Integrar Spam Filtering (SpamAssassin) en Amavis](assets/capturas/captura-102.png)

#### 2.6 · Instalación de un sistema antispam externo.

En este apartado vamos a realizar la configuración de un sistema antispam externo al servidor del correo electrónico que hemos configurado anteriormente

Para este caso vamos a utilizar una distribución específica opensource llamada mailcleaner que descargaremos de la página [www.mailcleaner.org](https://www.mailcleaner.org) Nos descargaremos directamente la máquina virtual y la importaremos

![Captura 103 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-103.png)

![Captura 104 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-104.png)

Descargada la máquina, le asignaremos una tarjeta de red en modo puente, nuestra WAN, y una tarjeta en Adaptador solo anfitrión, por la cual nos conectaremos al panel administrativo.

![Captura 105 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-105.png)

Iniciamos la máquina con las credenciales por defecto.

- Account for web interface access: admin

- Account for shell access: root

- All passwords: MCPassw0rd

La primera vez que iniciamos la máquina se nos muestra un pequeño configurador de esta, donde podremos cambiar la distribución del teclado y la configuración de red.

![Captura 106 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-106.png)

En el primer adaptado le asignare la dirección 192.168.124.154

![Captura 107 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-107.png)

Para asignarle una configuración de red al segundo adaptador primero realizaremos una copia se seguridad al fichero **/etc/network/interfaces.d/configif.conf**

![Captura 108 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-108.png)

Continuamos editando el fichero con la siguiente configuración.

![Captura 109 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-109.png)

De la misma forma editamos el fichero **/etc/network/interfaces** para habilitar y configurar la interfaz eth1. Finalizamos reiniciando la máquina.

![Captura 110 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-110.png)

Cuando arrancamos la máquina virtual podemos acceder al configurador vía web `https://192.168.3.221:4242/` (dirección privada del laboratorio)

![Captura 111 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-111.png)

Seguimos el asistente, primero cambiamos la contraseña de administrador y pulsamos sobre el botón “Submit” para aplicar el cambio. Y modificamos la contraseña de acceso ssh de root y pulsamos el botón “Submit”.

![Captura 112 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-112.png)

En la pantalla de cambio de password de la base de datos no sería necesario realizar ningún cambio.

![Captura 113 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-113.png)

Asignaremos un número de Host ID a la instalación.

![Captura 114 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-114.png)

Asignamos un nombre a nuestra nueva máquina. Le he puesto mailcleaner.dominio1.com

![Captura 115 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-115.png)

Finalizada la configuración, tendremos que añadir la entrada dns 192.168.3.131 mailcleaner.dominio1.com en nuestro fichero hosts de Windows para que nos resuelva el nombre a la dirección ip.

![Captura 116 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-116.png)

Ahora podremos acceder a su configuración mediante la siguiente URL.

![Captura 117 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-117.png)

**Configuración**

Procedemos ahora a la configuración de mailcleaner. Primero configuraremos las opciones generales del programa. Podremos los datos de la tarjeta de red eth1

![Captura 118 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-118.png)

Seleccionaremos los servidores DNS.

![Captura 119 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-119.png)

En la sección Localization seleccionaremos “Madrid” y podremos registrar nuestro sistema con un código gratuito que podemos conseguir en la página oficial de mailcleaner.

![Captura 120 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-120.png)

Seguidamente pasamos a “General Settings” y configuramos la dirección de email donde vamos a recibir la información de reportes del sistema, etc.

![Captura 121 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-121.png)

Pasamos a la parte más importante de configuración. Ahora daremos de alta en el sistema a nuestro dominio “dominio1.com”.

![Captura 122 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-122.png)

![Captura 123 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-123.png)

![Captura 124 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-124.png)

En la siguiente sección de configuración debemos de especificar el servidor de correo al que mailcleaner enviará los correos del dominio dominio1.com después de que los haya comprobado.

![Captura 125 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-125.png)

![Captura 126 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-126.png)

En la siguiente pantalla de configuración elegiremos qué queremos que haga mailclenaner con los mensajes que detecte con virus o spam, las opciones son que solamente los marque con una etiqueta y que los entregue, que los guarde temporalmente como spam en el propio mailcleaner para su posterior análisis o directamente que los rechace.

![Captura 127 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-127.png)

En la pantalla siguiente podremos configurar cómo queremos que mailcleaner loguee a los usuarios en el sistema, de tal forma que un usuario podrá conectar vía web a mailcleaner para ver sus correos que estén bloqueados por spam, etc

![Captura 128 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-128.png)

En el siguiente apartado configuraremos el comportamiento del filtrado que se realiza, por ejemplo, podemos decirle que deje pasar todo el correo que sea catalogado como “newsletter”.

![Captura 129 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-129.png)

En la siguiente pantalla no modificaremos nada, pero podemos poner direcciones ip de servidores de correo en lista blanca o lista negra si lo vemos conveniente para nuestro caso.

![Captura 130 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-130.png)

El apartado de la pestaña “SMTP” dejaremos todas las demás opciones por defecto.

![Captura 131 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-131.png)

Apartado de la pestaña “Anti-Spam”. Activamos las dos opciones marcadas en amarillo para poder introducir direcciones de email o “cuenta@nombrededominio” o dominios enteros “\*@nombrededominio” en listas blancas o listas negras.

![Captura 132 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-132.png)

En la siguiente pestaña “Content protection” podemos elegir si queremos que bloque correos que lleven cierto tipo de adjuntos como, por ejemplo, ejecutables, zip comprimidos con contraseñas, etc

![Captura 133 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-133.png)

Ahora que lo tenemos configurado, si quisiéramos ver qué ocurre con los correos que van llegando a nuestro dominio podemos verlo desde “Management”.

En la sección “Spam quarantines” veremos los correos que están bloqueados por spam tendremos la posibilidad de desbloquearlos.

![Captura 134 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-134.png)

En la sección “Content quarantines” aparecerán los correos que están bloqueados porque llevan un adjunto que no está permitido. En la sección “Tracing” podemos hacer un seguimiento de todo el correo que ha pasado por el sistema, desde que entra en mailcleaner hasta que es entregado al servidor correspondiente.

Para finalizar tenemos “Monitoring” donde podremos ver los logs del sistema y los servicios de mailcleaner.

![Captura 135 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-135.png)

En el apartado status.

![Captura 136 — 2.6 — Instalación de un sistema antispam externo.](assets/capturas/captura-136.png)

Para comprobar el funcionamiento de mailcleaner en nuestros sistemas de pruebas lo tenemos muy difícil ya que, por una parte, el domino que estamos utilizando no existe en internet y por otra parte, las direcciones ips de nuestros servidores son internas y no tienen puertos en escucha desde el exterior. Tendríamos que montar un segundo servidor de correo para poder enviar emails entre servidores y hacer que pasen por mailcleaner y hacer que la resolución dns funcione en los servidores para que sepan dónde está nuestro dominio ficticio.

### 3 · Conclusión

La actividad realizada ha permitido consolidar una infraestructura de correo electrónico robusta y segura, en la que se han configurado correctamente los componentes fundamentales para el envío, recepción y almacenamiento de mensajes. La integración de Postfix y Dovecot garantiza un flujo de correo eficiente, mientras que la implementación de SPF, DKIM y DMARC, junto con las medidas antivirus y antispam, refuerza la seguridad contra fraudes y amenazas. Además, la incorporación de un entorno webmail mediante Roundcube ofrece a los usuarios un acceso intuitivo a sus buzones. En conjunto, este proyecto demuestra la importancia de combinar configuraciones básicas y avanzadas en un servidor de correo, proporcionando una solución escalable y adaptable a las necesidades de comunicación empresarial y personal.

<!-- FIN_DOCUMENTACION_COMPLETA -->

---

**Autor:** Borja García Dévora · **Curso:** 2024–2025 · **Área:** Administración de sistemas y ciberseguridad
