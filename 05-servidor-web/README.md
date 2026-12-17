# 05 - Instalación y configuración de un servidor web

## Descripción

En este módulo se documenta la instalación y configuración de Apache en Ubuntu Server, así como el despliegue de páginas web y la administración de archivos del servidor.

## 1. Instalación de Apache

Apache es un servidor web HTTP que permite publicar páginas y aplicaciones web.

### Instalar Apache

```bash
sudo apt update
sudo apt install apache2 -y
```

### Iniciar el servicio

```bash
sudo systemctl start apache2
```

### Habilitar inicio automático

```bash
sudo systemctl enable apache2
```

Permite que Apache se inicie automáticamente cuando arranque el servidor.

### Verificar el estado

```bash
sudo systemctl status apache2
```

### Comprobar funcionamiento desde la terminal

```bash
curl http://localhost
```

Si Apache está funcionando correctamente, se recibirá una respuesta HTTP con el contenido de la página configurada.

También se puede ingresar desde el navegador utilizando la dirección IP del servidor:

```text
http://192.168.56.101
```

La dirección debe ser reemplazada por la IP real del servidor.

## 2. Directorio predeterminado de Apache

En Ubuntu, el directorio predeterminado para almacenar archivos web es:

```bash
/var/www/html
```

Para ingresar al directorio:

```bash
cd /var/www/html
```

Los archivos HTML almacenados en este directorio pueden publicarse mediante Apache.

## 3. Despliegue de una página web

Se puede utilizar Git para obtener el código fuente de un proyecto.

### Clonar un repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

Este comando descarga una copia del repositorio en el directorio actual.

### Publicar los archivos generados

En proyectos que utilizan herramientas de construcción como Vite, los archivos de producción suelen generarse en una carpeta llamada `dist`.

Ejemplo:

```bash
sudo mv dist /var/www/html/mi-sitio
```

Mueve la carpeta `dist` al directorio de publicación de Apache.

Para acceder al sitio:

```text
http://192.168.56.101/mi-sitio/
```

Se debe comprobar que los archivos generados estén correctamente ubicados.

## 4. Administración de archivos y directorios

### Mover archivos o directorios

```bash
sudo mv origen destino
```

Permite mover o cambiar el nombre de archivos y directorios.

### Eliminar un directorio y su contenido

```bash
sudo rm -r nombre_directorio
```

Elimina un directorio y su contenido de forma recursiva.

**Precaución:** `rm -r` puede eliminar información permanentemente. Verifica siempre la ruta antes de ejecutarlo.

## 5. Verificar el funcionamiento del servidor

Consultar el estado:

```bash
sudo systemctl status apache2
```

Comprobar la configuración:

```bash
sudo apache2ctl configtest
```

Recargar Apache después de modificar configuraciones:

```bash
sudo systemctl reload apache2
```

## Objetivo del módulo

Implementar un servidor web funcional, comprender el funcionamiento de Apache y realizar el despliegue de páginas web dentro de un servidor Ubuntu.
