# Instalación de un servidor de correo seguro

**Autor:** Borja García Dévora  
**Formación:** Curso de Especialización en Ciberseguridad en Tecnologías de la Información (2024-2025)  
**Módulo:** Bastionado de Redes y Sistemas

## Resumen

Servidor de correo sobre Ubuntu con **Postfix** y **Dovecot**, DNS con **Bind**, webmail **Roundcube**, autenticación **SPF, DKIM y DMARC**, filtrado con **Amavis, ClamAV y SpamAssassin**, y una pasarela antispam externa (**MailCleaner**).

## Índice

1. [Preparación del entorno](#entorno)
2. [Postfix](#postfix)
3. [Dovecot](#dovecot)
4. [Roundcube](#roundcube)
5. [SPF](#spf)
6. [DKIM](#dkim)
7. [DMARC](#dmarc)
8. [Amavis, ClamAV y SpamAssassin](#amavis)
9. [MailCleaner](#mailcleaner)
10. [Conclusión](#conclusion)

<a id="entorno"></a>
## 1. Preparación del entorno

### Nombre del servidor

Postfix se identifica ante otros servidores con su *hostname*, que debe ser un FQDN. Lo comprobamos y lo cambiamos:

```bash
hostname -f
sudo hostnamectl set-hostname mail.cursobastionado.com
```

![Captura](img/correo-03.png)

![Captura](img/correo-04.png)


Añadimos el nombre en `/etc/hosts` y reiniciamos.

![Captura](img/correo-05.png)


### DNS con Bind

En un entorno real los registros se configuran en el proveedor del dominio; en el laboratorio usamos Bind.

```bash
sudo apt install bind9
```

![Captura](img/correo-06.png)


Declaramos la zona en `/etc/bind/named.conf.local`.

![Captura](img/correo-07.png)


Creamos el fichero de zona a partir de `db.local`.

![Captura](img/correo-08.png)


Registros principales de `/etc/bind/cursobastionado.db` (los nombres completos, como el destino del MX, terminan en punto):

```dns
@     IN NS    mail.cursobastionado.com.
@     IN MX 10 mail.cursobastionado.com.
mail  IN A     192.168.124.153
```

![Captura](img/correo-10.png)


Asignamos una IP estática y comprobamos la resolución.

![Captura](img/correo-11.png)

![Captura](img/correo-12.png)


<a id="postfix"></a>
## 2. Instalación de Postfix

```bash
sudo apt install postfix
```

Elegimos **Sitio de Internet** y el dominio `cursobastionado.com`.

![Captura](img/correo-13.png)

![Captura](img/correo-14.png)


Comprobamos la versión y el puerto de escucha.

![Captura](img/correo-15.png)

![Captura](img/correo-16.png)


Enviamos un correo de prueba y revisamos el buzón del usuario local:

```bash
echo "test email" | sendmail operador@cursobastionado.com
```

![Captura](img/correo-17.png)


Directorio de buzones y log (`/var/log/mail.log`):

![Captura](img/correo-18.png)

![Captura](img/correo-19.png)


Guardamos una copia del `main.cf` original y lo sustituimos por el proporcionado en el curso.

![Captura](img/correo-20.png)

![Captura](img/correo-21.png)

![Captura](img/correo-22.png)


Declaramos el dominio virtual y lo procesamos con `postmap`.

![Captura](img/correo-23.png)

![Captura](img/correo-24.png)


Activamos el servicio *submission* (puerto 587) en `master.cf`, para que los clientes de correo puedan enviar.

![Captura](img/correo-25.png)

![Captura](img/correo-26.png)


### Puertos del firewall

En el laboratorio el firewall estaba desactivado. Con UFW activo habría que abrir:

```bash
sudo ufw allow 25,80,443,587,465,143,993/tcp
sudo ufw allow 110,995/tcp   # solo si se usa POP3
```

![Captura](img/correo-27.png)


<a id="dovecot"></a>
## 3. Instalación y configuración de Dovecot

```bash
sudo apt install -y dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd
```

![Captura](img/correo-28.png)


En `10-mail.conf` definimos la ubicación de los buzones: `mail_location = maildir:/var/mail/vhosts/%d/%n`.

![Captura](img/correo-29.png)


Creamos el directorio del dominio y el usuario `vmail`, y le asignamos los permisos.

```bash
sudo mkdir -p /var/mail/vhosts/cursobastionado.com
sudo groupadd -g 5000 vmail
sudo useradd -r -g vmail -u 5000 vmail -d /var/mail/vhosts -c "virtual mail user"
sudo chown -R vmail:vmail /var/mail/vhosts/
```

![Captura](img/correo-30.png)

![Captura](img/correo-31.png)

![Captura](img/correo-32.png)

![Captura](img/correo-33.png)


En `10-master.conf` configuramos IMAPS, POP3S, LMTP y la autenticación SMTP para Postfix.

![Captura](img/correo-34.png)

![Captura](img/correo-35.png)

![Captura](img/correo-36.png)

![Captura](img/correo-37.png)


En `10-auth.conf` deshabilitamos la autenticación en texto plano sin cifrado y añadimos el mecanismo `login`.

![Captura](img/correo-38.png)

![Captura](img/correo-39.png)


Sustituimos la autenticación por usuarios del sistema por un fichero de contraseñas.

![Captura](img/correo-40.png)

![Captura](img/correo-41.png)


Creamos `/etc/dovecot/dovecot-users`.

![Captura](img/correo-42.png)


> En este laboratorio las contraseñas se guardan en claro. En producción deben almacenarse con hash, generado por ejemplo con `doveadm pw -s SHA512-CRYPT`, ajustando el esquema en la configuración.

Exigimos SSL en `10-ssl.conf` (`ssl = required`) y reiniciamos.

![Captura](img/correo-43.png)

![Captura](img/correo-44.png)

![Captura](img/correo-45.png)


<a id="roundcube"></a>
## 4. Webmail con Roundcube

Instalamos Apache, PHP y MariaDB.

![Captura](img/correo-46.png)

![Captura](img/correo-47.png)

![Captura](img/correo-48.png)

![Captura](img/correo-49.png)

![Captura](img/correo-50.png)

![Captura](img/correo-51.png)


Instalamos Roundcube.

![Captura](img/correo-52.png)

![Captura](img/correo-53.png)


Creamos el sitio HTTPS en Apache (con certificado autofirmado de laboratorio) y lo activamos.

![Captura](img/correo-54.png)

![Captura](img/correo-55.png)

![Captura](img/correo-56.png)

![Captura](img/correo-57.png)


En el equipo Windows añadimos el nombre al fichero `hosts` y accedemos a `https://webmail.cursobastionado.com/mail`.

![Captura](img/correo-58.png)

![Captura](img/correo-59.png)


<a id="spf"></a>
## 5. SPF

SPF publica en el DNS qué servidores pueden enviar correo en nombre del dominio.

### Correo saliente

Registro en la zona:

```dns
@ IN TXT "v=spf1 ip4:192.168.124.153 a:mail.cursobastionado.com -all"
```


### Correo entrante

Instalamos el verificador y lo conectamos con Postfix.

```bash
sudo apt install postfix-policyd-spf-python
```

![Captura](img/correo-61.png)


En `master.cf`:

![Captura](img/correo-62.png)


En `main.cf`:

![Captura](img/correo-63.png)

![Captura](img/correo-64.png)


### Verificación

Enviamos un correo con **swaks**, ya que así podemos comprobar las cabeceras.

![Captura](img/mc-01.png)


En las primeras pruebas el resultado era `Received-SPF: None`. En una prueba posterior la cabecera ya muestra `Received-SPF: Pass`.

![Captura](img/mc-02.png)


<a id="dkim"></a>
## 6. DKIM

DKIM firma los mensajes para autenticar al emisor y garantizar que no se han modificado.

```bash
sudo apt install opendkim opendkim-tools
sudo gpasswd -a postfix opendkim
```

![Captura](img/correo-67.png)

![Captura](img/correo-68.png)


Configuramos `/etc/opendkim.conf` (la directiva correcta es `AutoRestart`; en la captura aparece sin la «t» final).

![Captura](img/correo-69.png)

![Captura](img/correo-70.png)


Creamos la estructura de claves y las tablas de firma.

![Captura](img/correo-71.png)

![Captura](img/correo-72.png)

![Captura](img/correo-73.png)

![Captura](img/correo-74.png)


Generamos el par de claves (para un entorno real se recomiendan 2048 bits).

![Captura](img/correo-75.png)

![Captura](img/correo-76.png)


Publicamos la clave pública en la zona, con el nombre relativo `default._domainkey`, copiando el valor generado en `default.txt`:

```dns
default._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; " "p=CLAVE_PUBLICA_DE_default.txt" )
```

Conectamos OpenDKIM con Postfix mediante un *socket*.

![Captura](img/correo-78.png)

![Captura](img/correo-79.png)

![Captura](img/correo-80.png)


### Verificación

Reiniciamos ambos servicios y comprobamos que los mensajes salen firmados.

![Captura](img/correo-81.png)


<a id="dmarc"></a>
## 7. DMARC

DMARC indica al destinatario qué hacer con un correo que no supera SPF ni DKIM de forma alineada con el dominio del remitente.

Registro en la zona (con el nombre relativo `_dmarc`, al que Bind añade el dominio):

```dns
_dmarc IN TXT "v=DMARC1; p=quarantine; sp=quarantine; rua=mailto:admin@cursobastionado.com; adkim=r; aspf=r;"
```

Tras editar la zona hay que incrementar el *serial*, validar, reiniciar Bind y consultar el registro:

```bash
sudo named-checkzone cursobastionado.com /etc/bind/cursobastionado.db
sudo systemctl restart bind9
dig TXT _dmarc.cursobastionado.com @192.168.124.153
```

<a id="amavis"></a>
## 8. Amavis, ClamAV y SpamAssassin

### Amavis

```bash
sudo apt install amavisd-new -y
```

![Captura](img/correo-83.png)


Escucha en el puerto 10024. Comprobamos el servicio, lo habilitamos y revisamos el log.

![Captura](img/correo-84.png)

![Captura](img/mc-04.png)

![Captura](img/correo-86.png)


Instalamos las utilidades para analizar adjuntos comprimidos.

```bash
sudo apt install arj bzip2 cabextract cpio rpm2cpio file gzip lhasa nomarch pax rar unrar p7zip-full unzip zip lrzip lzip liblz4-tool lzop unrar-free
```

![Captura](img/correo-87.png)


Indicamos el FQDN en `/etc/amavis/conf.d/05-node_id`.

![Captura](img/correo-88.png)

![Captura](img/correo-89.png)


### Integración con Postfix

En `main.cf`:

![Captura](img/mc-05.png)


En `master.cf`:

![Captura](img/mc-06.png)

![Captura](img/correo-92.png)


### ClamAV

![Captura](img/correo-93.png)

![Captura](img/correo-94.png)

![Captura](img/mc-07.png)


Activamos el análisis antivirus en `/etc/amavis/conf.d/15-content_filter_mode`:

```perl
@bypass_virus_checks_maps = (
   \%bypass_virus_checks, \@bypass_virus_checks_acl, \$bypass_virus_checks_re);
```

Añadimos el usuario `clamav` al grupo `amavis` y reiniciamos.

![Captura](img/correo-97.png)

![Captura](img/correo-98.png)

![Captura](img/mc-08.png)


Enviamos un correo con swaks. La cabecera muestra `X-Virus-Scanned` y `dkim=pass`.

![Captura](img/mc-09.png)


### SpamAssassin

![Captura](img/mc-10.png)


Activamos el análisis de spam en el mismo fichero de Amavis y reiniciamos.

![Captura](img/mc-11.png)

![Captura](img/mc-12.png)


En el log se ve el escáner ClamAV y el mensaje de prueba aceptado como limpio.

![Captura](img/mc-13.png)


<a id="mailcleaner"></a>
## 9. Pasarela antispam externa: MailCleaner

Descargamos la máquina virtual de [MailCleaner](https://www.mailcleaner.org) y la importamos.

![Captura](img/mc-14.png)

![Captura](img/mc-15.png)


Le asignamos un adaptador en modo puente (WAN) y otro en solo anfitrión (administración).

![Captura](img/mc-16.png)


Las credenciales iniciales son las públicas del producto (usuarios `admin` y `root`), y deben cambiarse en el primer arranque.

![Captura](img/mc-17.png)


Configuramos la red: `192.168.124.154` en la primera interfaz y `192.168.3.221` en la segunda.

![Captura](img/mc-18.png)

![Captura](img/mc-19.png)

![Captura](img/mc-20.png)

![Captura](img/mc-21.png)


Accedemos al asistente web en `https://192.168.3.221:4242` y completamos los pasos.

![Captura](img/mc-22.png)

![Captura](img/mc-23.png)

![Captura](img/mc-24.png)

![Captura](img/mc-25.png)

![Captura](img/mc-26.png)


Añadimos `192.168.3.221 mailcleaner.dominio1.com` al fichero `hosts` de Windows y entramos en el panel.

![Captura](img/mc-27.png)

![Captura](img/mc-28.png)


### Configuración general

Red, DNS, localización y direcciones de informes.

![Captura](img/mc-29.png)

![Captura](img/mc-30.png)

![Captura](img/mc-31.png)

![Captura](img/mc-32.png)


### Dominio

Damos de alta `dominio1.com`.

![Captura](img/mc-33.png)

![Captura](img/mc-34.png)

![Captura](img/mc-35.png)


Indicamos el servidor de entrega, la verificación de direcciones, la acción ante spam y la autenticación de usuarios.

El servidor de destino del dominio es `mail.dominio1.com`, puerto 25.

![Captura](img/mc-37.png)

![Captura](img/mc-38.png)

![Captura](img/mc-39.png)


Ajustamos el filtrado y las listas de IP.

![Captura](img/mc-40.png)

![Captura](img/mc-41.png)


### SMTP, antispam y contenido

![Captura](img/mc-42.png)

![Captura](img/mc-43.png)

![Captura](img/mc-44.png)


### Gestión y monitorización

Desde **Management** se revisan las cuarentenas y la traza de mensajes; en **Monitoring**, los logs y el estado de los servicios.

![Captura](img/mc-45.png)

![Captura](img/mc-46.png)

![Captura](img/mc-47.png)


> No se pudo probar el filtrado de extremo a extremo: el dominio es ficticio y las IP son internas. Haría falta un segundo servidor de correo y resolución DNS entre ambos.

<a id="conclusion"></a>
## 10. Conclusión

El proyecto integra Postfix y Dovecot con webmail Roundcube y capas de seguridad: en las pruebas se comprobaron SPF, la firma DKIM y el análisis antivirus y antispam con Amavis. Quedan como mejoras validar DMARC, probar MailCleaner de extremo a extremo y endurecer el almacenamiento de contraseñas y el tamaño de las claves.
