# Implementación de un SIEM con Stack ELK y Suricata

**Autor:** Borja García Dévora  
**Formación:** Curso de Especialización en Ciberseguridad en Tecnologías de la Información (2024-2025)  
**Módulo:** Incidentes de Seguridad

## Resumen

Construcción de un SIEM (Sistema de Gestión de Información y Eventos de Seguridad) con **Elasticsearch, Logstash y Kibana**, integrado con el sistema de detección de intrusiones **Suricata**, sobre Linux Ubuntu. El laboratorio incluye:

- Instalación y configuración del stack ELK.
- Reglas propias de Suricata: ping, DNS, SSH, dominios prohibidos y tráfico con países prohibidos (GeoIP).
- Ingesta de los logs de Suricata y SSH mediante Logstash y patrones Grok.
- Visualización de los eventos en dashboards de Kibana.

## Índice

1. [Preparación del entorno](#preparacion)
2. [Instalación de Elasticsearch](#elasticsearch)
3. [Instalación de Kibana](#kibana)
4. [Instalación de Logstash](#logstash)
5. [Configuración inicial de ELK](#configuracion)
6. [IDS Suricata](#suricata)
7. [Ingesta de datos en ELK](#ingesta)
8. [Consulta de eventos](#consulta)
9. [Dashboards](#dashboards)
10. [Reglas avanzadas: dominios y países prohibidos](#reglas)
11. [Integración de eventos SSH](#ssh)
12. [Dashboard de seguridad](#dashboard-final)
13. [Conclusión](#conclusion)

<a id="preparacion"></a>
## 1. Preparación del entorno

Instalamos la plataforma Java 8, necesaria para el stack.

![Captura 1.1](img/parte1-01.png)

![Captura 1.2](img/parte1-02.png)


Instalamos el servidor web nginx para Kibana.

![Captura 1.3](img/parte1-03.png)


Añadimos el repositorio de Elastic para instalar la última versión estable de la rama 7.x (en mi caso ya estaba instalado de otras prácticas):

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | apt-key add -
apt-get install apt-transport-https
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | tee -a /etc/apt/sources.list.d/elastic-7.x.list
apt-get update
```

<a id="elasticsearch"></a>
## 2. Instalación de Elasticsearch

```bash
sudo apt install elasticsearch
```

Editamos `/etc/elasticsearch/elasticsearch.yml`:

```yaml
network.host: 0.0.0.0
discovery.type: single-node
```

![Captura 1.4](img/parte1-04.png)

![Captura 1.5](img/parte1-05.png)


Limitamos el consumo de RAM de la JVM en `/etc/elasticsearch/jvm.options`:

```text
-Xms512m
-Xmx512m
```

![Captura 1.6](img/parte1-06.png)


Habilitamos, iniciamos y comprobamos el servicio. Los logs de errores están en `/var/log/elasticsearch/`.

![Captura 1.7](img/parte1-07.png)


Comprobamos el funcionamiento desde el navegador en `http://IP:9200`.

![Captura 1.8](img/parte1-08.png)


<a id="kibana"></a>
## 3. Instalación de Kibana

```bash
apt install kibana
```

![Captura 1.9](img/parte1-09.png)


Editamos `/etc/kibana/kibana.yml`:

```yaml
server.host: 0.0.0.0
elasticsearch.hosts: ["http://localhost:9200"]
```

![Captura 1.10](img/parte1-10.png)


Habilitamos, iniciamos y comprobamos el servicio. Si surge un problema, revisar `/var/log/kibana/kibana.log`.

![Captura 1.11](img/parte1-11.png)


Accedemos con el navegador a `http://IPelk:5601`.

![Captura 1.12](img/parte1-12.png)


<a id="logstash"></a>
## 4. Instalación de Logstash

```bash
sudo apt install logstash
```

![Captura 1.13](img/parte1-13.png)


Ajustamos la memoria de la JVM en `/etc/logstash/jvm.options`:

```text
-Xms512m
-Xmx512m
```

![Captura 1.14](img/parte1-14.png)


Habilitamos, iniciamos y comprobamos el servicio. El log de errores está en `/var/log/logstash/logstash-plain.log`.

![Captura 1.15](img/parte1-15.png)


Comprobamos el conjunto del stack:

```bash
systemctl status elasticsearch kibana logstash nginx
```

![Captura 1.16](img/parte1-16.png)


Visitamos `http://ipelk:5601/status`.

![Captura 1.17](img/parte1-17.png)


<a id="configuracion"></a>
## 5. Configuración inicial de ELK

Accedemos a `http://ipelk:5601/` y, la primera vez, elegimos **Explore on my own**.

![Captura 1.18](img/parte1-18.png)


La interfaz todavía no muestra datos porque no hay fuentes de eventos de seguridad.

![Captura 1.19](img/parte1-19.png)


<a id="suricata"></a>
## 6. Generación de eventos: IDS Suricata

Añadimos el repositorio e instalamos Suricata.

![Captura 1.20](img/parte1-20.png)

![Captura 1.21](img/parte1-21.png)


Comprobamos el servicio. El log de errores está en `/var/log/suricata/suricata.log`.

![Captura 1.22](img/parte1-22.png)


En `/etc/suricata/suricata.yaml` ajustamos:

- `HOME_NET`: la red local (por ejemplo, `192.168.1.0/24`).
- `af-packet` → `interface`: la interfaz que capturará el tráfico (`enp0s3`).

![Captura 1.23](img/parte1-23.png)

![Captura 1.24](img/parte1-24.png)


Creamos el directorio y el fichero de reglas.

![Captura 1.25](img/parte1-25.png)

![Captura 1.26](img/parte1-26.png)


Añadimos las reglas en `/var/lib/suricata/rules/suricata.rules`:

```text
alert icmp any any -> any any (msg:"Ping detectado"; sid:200001;)
alert dns any any -> any 53 (msg:"Peticion DNS a google detectada"; dns_query; content:"google"; nocase; sid:200002;)
alert tcp any any -> any 22 (msg:"Conexion SSH detectada"; sid:200003;)
```

![Captura 1.27](img/parte1-27.png)


Verificamos la sintaxis con `suricata -T` y reiniciamos el servicio.

![Captura 1.28](img/parte1-28.png)

![Captura 1.29](img/parte1-29.png)


Generamos tráfico de prueba: un ping a `1.1.1.1`, `nslookup www.google.nl` y una conexión SSH.

![Captura 1.30](img/parte1-30.png)


Comprobamos las alertas con `tail -f /var/log/suricata/fast.log`.

![Captura 1.31](img/parte1-31.png)


<a id="ingesta"></a>
## 7. Ingesta de datos en ELK

Configuramos Logstash para que lea en tiempo real los eventos de Suricata.

**1.** Copiamos una línea cualquiera de `/var/log/suricata/fast.log` para analizar su formato.

**2.** En Kibana, abrimos **Management → Dev Tools → Grok Debugger** y la pegamos en *Sample Data*.

![Captura 1.32](img/parte1-32.png)


**3.** Diseñamos un patrón Grok que separe los campos que nos interesan y pulsamos **Simulate**.

![Captura 1.33](img/parte1-33.png)


Añadimos el patrón en `/etc/logstash/conf.d/eventos.conf`, dentro de `match => {...}`.

![Captura 1.34](img/parte1-34.png)


Damos a Logstash únicamente permiso de lectura sobre el log, a través del grupo `adm`:

```bash
sudo usermod -a -G adm logstash
sudo chgrp adm /var/log/suricata/fast.log
sudo chmod 640 /var/log/suricata/fast.log
```

Reiniciamos Logstash y Kibana.

![Captura 1.36](img/parte1-36.png)


En **Management → Stack Management → Index Patterns** pulsamos **Create index pattern**.

![Captura 1.37](img/parte1-37.png)


Creamos el patrón de índice `eventos*` con el campo de tiempo `@timestamp`.

![Captura 1.38](img/parte1-38.png)


<a id="consulta"></a>
## 8. Consulta de eventos en el SIEM

En **Analytics → Discover** vemos los eventos capturados. Se pueden ordenar por la columna *Time* y elegir el periodo (últimos 15 minutos, última hora, último día…).

![Captura 1.39](img/parte1-39.png)


Con la barra de búsqueda filtramos, por ejemplo, las alertas que contienen `Ping detectado`.

![Captura 1.42](img/parte1-42.png)


También se pueden combinar campos, por ejemplo `srcip: 10.0.2.15 and srcport: 33791`.

![Captura 1.43](img/parte1-43.png)


<a id="dashboards"></a>
## 9. Dashboards

En **Analytics → Dashboard** pulsamos **Create new dashboard** y después **Create visualization**.

![Captura 1.44](img/parte1-44.png)

![Captura 1.45](img/parte1-45.png)


### Historial de eventos (barras)

- Eje horizontal: *Date histogram* de `@timestamp`.
- Eje vertical: *Count* de *Records*, con el nombre «Cantidad de eventos».

![Captura 1.46](img/parte1-46.png)

![Captura 1.47](img/parte1-47.png)


Añadimos una segunda serie filtrada por `Conexion SSH detectada` para compararla con el total.

![Captura 1.48](img/parte1-48.png)

![Captura 1.49](img/parte1-49.png)


### Evolución de los pings detectados (líneas)

- Eje horizontal: *Date histogram* de `@timestamp`.
- Eje vertical: *Count* de *Records*, filtrado por `Ping detectado`, con el nombre «Cantidad de pings».

![Captura 1.50](img/parte1-50.png)


### Total de eventos por tipo (tabla)

- Filas: *Top values* de `evento.keyword` (5 valores).
- Métrica: *Count* de *Records*.

![Captura 1.51](img/parte1-51.png)


### Contadores (métricas)

Cantidad total de eventos:

![Captura 1.52](img/parte1-52.png)


Cantidad de conexiones SSH detectadas:

![Captura 1.53](img/parte1-53.png)


### Porcentaje de eventos por tipo (donut)

Segmentado con filtros para `Ping detectado`, `Conexion SSH detectada` y `Peticion DNS a google detectada`.

![Captura 1.54](img/parte1-54.png)


### Resultado

![Captura 1.55](img/parte1-55.png)


Kibana permite crear varios dashboards, y con **Visualize Library** se pueden reutilizar los gráficos entre ellos.

![Captura 1.57](img/parte1-57.png)


<a id="reglas"></a>
## 10. Reglas avanzadas: dominios y países prohibidos

Para esta fase se usa una máquina virtual con Ubuntu 20.04.

### Dominios con la palabra «hack»

Regla para detectar visitas a sitios cuyo dominio contenga la palabra prohibida:

```text
alert http any any -> any any (msg:"Acceso a dominio prohibido hack"; content:"hack"; http_header; nocase; classtype:policy-violation; sid:1000001; rev:1;)
```

![Captura 2.3](img/parte2-03.png)


Esta regla inspecciona cabeceras HTTP, por lo que no ve el dominio en conexiones HTTPS. Para cubrirlas se puede añadir una regla sobre el SNI del protocolo TLS (propuesta de mejora, no incluida en las capturas):

```text
alert tls any any -> any any (msg:"Acceso HTTPS a dominio prohibido hack"; tls.sni; content:"hack"; nocase; classtype:policy-violation; sid:1000002; rev:1;)
```

### Tráfico con países prohibidos (GeoIP)

Creamos una cuenta en [MaxMind](https://www.maxmind.com/) y descargamos la base de datos **GeoLite2 Country**.

![Captura 2.4](img/parte2-04.png)


La descomprimimos y copiamos `GeoLite2-Country.mmdb` en `/var/lib/suricata/`.

![Captura 2.5](img/parte2-05.png)

![Captura 2.6](img/parte2-06.png)


En `/etc/suricata/suricata.yaml` indicamos su ruta:

```yaml
geoip-database: /var/lib/suricata/GeoLite2-Country.mmdb
```

![Captura 2.7](img/parte2-07.png)


Añadimos la regla para el tráfico hacia o desde Rusia, China y Corea del Norte:

```text
alert ip any any <> any any (msg:"Detectado trafico con un pais prohibido"; geoip:RU,CN,KP; sid:2000005;)
```

![Captura 2.8](img/parte2-08.png)


Validamos y reiniciamos:

```bash
sudo suricata -T && systemctl restart suricata
```

![Captura 2.9](img/parte2-09.png)


### Pruebas

Visitamos sitios con la palabra «hack»:

```bash
curl -L http://www.hacking.es https://elhacker.net
```

![Captura 2.10](img/parte2-10.png)


Generamos tráfico con países prohibidos (en la captura, el último dominio se escribió como `kcna.k`, por eso no resuelve):

```bash
ping -c3 www.amazon.cn
ping -c3 www.game.ru
ping -c3 kcna.kp
```

![Captura 2.11](img/parte2-11.png)


Consultamos las alertas en `/var/log/suricata/fast.log`.

![Captura 2.12](img/parte2-12.png)


<a id="ssh"></a>
## 11. Integración de eventos SSH

Instalamos el servidor SSH en el equipo ELK.

![Captura 2.13](img/parte2-13.png)


Realizamos una conexión de prueba para generar eventos.

![Captura 2.14](img/parte2-14.png)


Los eventos quedan registrados en `/var/log/auth.log`.

![Captura 2.15](img/parte2-15.png)


En el **Grok Debugger** probamos una línea del log:

```text
Feb 28 14:31:04 borjag sshd[2835]: Accepted password for borjag from 192.168.124.9 port 50568 ssh2
```

con el patrón:

```text
%{GREEDYDATA}: %{GREEDYDATA:evento} for %{USER:usuario} from %{IP:srcip} port %{INT:srcport} %{GREEDYDATA}
```

![Captura 2.16](img/parte2-16.png)


Modificamos `/etc/logstash/conf.d/eventos.conf` para leer también `auth.log`. Se añade un campo `nivel` de peligrosidad 5 y se descartan los eventos SSH que no contengan `Accepted password`.

![Captura 2.17](img/parte2-17.png)


Para que Logstash pueda leer `auth.log`, lo añadimos al grupo `adm` (propietario del fichero), lo ponemos como grupo primario y damos permiso de lectura al grupo. Sin esto, el SIEM muestra los eventos de Suricata pero no los de SSH.

```bash
sudo usermod -a -G adm logstash
sudo usermod -g adm logstash
sudo chmod g+r /var/log/auth.log
```

![Captura 2.18](img/parte2-18.png)


Reiniciamos Logstash.

![Captura 2.19](img/parte2-19.png)


Borramos el patrón de índice anterior y lo creamos de nuevo para que recoja los campos nuevos.

![Captura 2.20](img/parte2-20.png)

![Captura 2.21](img/parte2-21.png)


Generamos tráfico nuevo.

![Captura 2.22](img/parte2-22.png)


Pulsamos **Refresh** en **Analytics → Discover**.

![Captura 2.23](img/parte2-23.png)


<a id="dashboard-final"></a>
## 12. Dashboard de seguridad

**a)** Porcentaje de tráfico por protocolo (TCP, UDP, ICMP):

![Captura 2.24](img/parte2-24.png)


**b)** Evolución temporal de las conexiones SSH:

![Captura 2.25](img/parte2-25.png)


**c)** Las 10 direcciones IP de destino más frecuentes:

![Captura 2.26](img/parte2-26.png)


**d)** Contador de webs prohibidas visitadas:

![Captura 2.27](img/parte2-27.png)


**Panel completo:**

![Captura 2.28](img/parte2-28.png)


<a id="conclusion"></a>
## 13. Conclusión

La implementación del stack ELK junto con Suricata ha demostrado ser una herramienta potente para detectar y analizar eventos de seguridad en una red. Se definieron reglas específicas para vigilar dominios prohibidos y tráfico con países no autorizados, y las alertas de este último quedaron registradas en el log de Suricata. Como mejora, queda ampliar y validar la detección de dominios en conexiones HTTPS. La integración de esos eventos con la actividad del servidor SSH en un dashboard de Kibana ofrece una visión clara de las amenazas potenciales. El stack no solo permite recopilar y analizar datos de seguridad, sino también que el equipo de seguridad responda a los incidentes en tiempo real.
