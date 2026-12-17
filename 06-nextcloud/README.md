# 06 - Implementación de una nube privada con Nextcloud

## Descripción

Nextcloud es una plataforma de código abierto que permite implementar un servicio de almacenamiento y gestión de archivos en la nube privada.

En este módulo se documenta la preparación del entorno, instalación de dependencias, configuración de MariaDB y despliegue de Nextcloud sobre Apache.

## 1. Arquitectura de implementación

La implementación utiliza los siguientes componentes:

| Componente | Función |
|---|---|
| Ubuntu Server | Sistema operativo del servidor. |
| Apache | Servidor web. |
| PHP | Entorno de ejecución de Nextcloud. |
| MariaDB | Sistema de gestión de bases de datos. |
| Nextcloud | Plataforma de almacenamiento en la nube. |

## 2. Instalación de dependencias PHP

PHP permite ejecutar la aplicación Nextcloud.

Instalar PHP y sus extensiones:

```bash
sudo apt update

sudo apt install php libapache2-mod-php \
php-gd php-mysql php-curl php-mbstring \
php-intl php-gmp php-bcmath php-xml \
php-imagick php-zip php-apcu -y
```

Estas extensiones proporcionan funcionalidades necesarias para el procesamiento de imágenes, conexiones con bases de datos, compresión y otras operaciones de Nextcloud.

## 3. Instalación de MariaDB

MariaDB es un sistema de gestión de bases de datos relacional.

Instalación:

```bash
sudo apt install mariadb-server -y
```

Verificar el servicio:

```bash
sudo systemctl status mariadb
```

Habilitar inicio automático:

```bash
sudo systemctl enable mariadb
```

## 4. Creación de la base de datos

Ingresar a MariaDB:

```bash
sudo mariadb
```

### Crear la base de datos

```sql
CREATE DATABASE nextcloud;
```

### Crear el usuario

```sql
CREATE USER 'nextclouduser'@'localhost'
IDENTIFIED BY 'TU_CONTRASEÑA_SEGURA';
```

### Asignar privilegios

```sql
GRANT ALL PRIVILEGES ON nextcloud.*
TO 'nextclouduser'@'localhost';
```

### Aplicar cambios

```sql
FLUSH PRIVILEGES;
```

Salir de MariaDB:

```sql
EXIT;
```

**Importante:** Utilizar una contraseña segura y no publicar las credenciales reales en GitHub.

## 5. Descargar Nextcloud

Se utiliza wget para descargar el paquete de instalación.

Instalar las herramientas necesarias:

```bash
sudo apt install wget bzip2 -y
```

Descargar Nextcloud:

```bash
wget https://download.nextcloud.com/server/releases/latest.tar.bz2
```

### Descomprimir el archivo

```bash
sudo tar -xjf latest.tar.bz2 -C /var/www/
```

El contenido se extraerá en:

```bash
/var/www/nextcloud
```

## 6. Configurar propietario y permisos

Asignar el directorio al usuario del servidor web:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud/
```

Configurar permisos iniciales:

```bash
sudo chmod -R 750 /var/www/nextcloud/
```

El usuario `www-data` es utilizado habitualmente por Apache para acceder a los archivos web.

## 7. Configuración de Apache

Crear un archivo de configuración para Nextcloud:

```bash
sudo nano /etc/apache2/sites-available/nextcloud.conf
```

Agregar la siguiente configuración:

```apache
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot /var/www/nextcloud

    <Directory /var/www/nextcloud/>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
```

Guardar los cambios.

## 8. Habilitar módulos y sitio web

Habilitar el módulo rewrite:

```bash
sudo a2enmod rewrite
```

Habilitar el sitio de Nextcloud:

```bash
sudo a2ensite nextcloud.conf
```

Comprobar la configuración de Apache:

```bash
sudo apache2ctl configtest
```

Si el resultado es `Syntax OK`, reiniciar o recargar Apache:

```bash
sudo systemctl reload apache2
```

## 9. Configuración desde el navegador

Ingresar desde el navegador utilizando la dirección IP del servidor:

```text
http://192.168.56.101
```

En la pantalla inicial de Nextcloud se debe configurar:

- Usuario administrador.
- Contraseña del administrador.
- Directorio de datos.
- Motor de base de datos: MySQL/MariaDB.
- Nombre de la base de datos: nextcloud.
- Usuario de base de datos: nextclouduser.
- Contraseña configurada anteriormente.
- Servidor de base de datos: localhost.

Finalizar la instalación desde la interfaz web.

## 10. Resultado esperado

Al completar la instalación, se obtiene una plataforma de nube privada accesible mediante el navegador, que permite administrar archivos y usuarios desde el servidor propio.

## Consideraciones de seguridad

- No publicar contraseñas de la base de datos.
- Configurar HTTPS antes de exponer el servicio a Internet.
- Mantener actualizado Ubuntu y Nextcloud.
- Restringir el acceso a los servicios mediante firewall.
- Realizar copias de seguridad de archivos y base de datos.

## Objetivo del módulo

Implementar un servicio de almacenamiento privado utilizando Nextcloud, Apache, PHP y MariaDB, comprendiendo la integración entre los diferentes componentes de infraestructura.
