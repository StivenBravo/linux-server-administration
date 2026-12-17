# 02 - Redes y SSH

## 1. Administración del servicio SSH

OpenSSH permite administrar remotamente un servidor Linux mediante conexiones cifradas.

### Verificar el estado del servicio

```bash
sudo systemctl status ssh
```

Permite comprobar si el servicio SSH está activo, detenido o presenta errores.

### Conectarse mediante puerto redireccionado

```bash
ssh -p 2222 stiven@127.0.0.1
```

Conecta al servidor desde el equipo anfitrión utilizando el puerto 2222, previamente configurado en el redireccionamiento de puertos de VirtualBox.

### Conectarse mediante dirección IP

```bash
ssh stiven@192.168.56.101
```

Permite conectarse directamente al servidor utilizando su dirección IP de red.

## 2. Administración de interfaces de red

### Mostrar interfaces de red

```bash
ip link show
```

Muestra las interfaces de red disponibles, por ejemplo `enp0s3`.

### Consultar direcciones IP

```bash
ip addr show
```

Permite visualizar las direcciones IP asignadas a las interfaces.

### Consultar rutas y puerta de enlace

```bash
ip route
```

Muestra la tabla de enrutamiento, incluida la puerta de enlace predeterminada.

### Configuración de Netplan

Archivo de configuración de ejemplo:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

Netplan permite configurar interfaces, direcciones IP, rutas y servidores DNS mediante archivos YAML.

> La ruta y el nombre del archivo pueden variar según la instalación.

## 3. Herramientas de red

### cURL

```bash
curl http://localhost
```

Permite realizar solicitudes HTTP y HTTPS desde la terminal.

### net-tools

Herramientas tradicionales para consultar y administrar información de red.

### Instalación

```bash
sudo apt install curl net-tools -y
```

## 4. Conceptos importantes

- **IP:** Identifica una interfaz dentro de una red.
- **Gateway:** Dirección del dispositivo que permite salir hacia otras redes.
- **DNS:** Traduce nombres de dominio a direcciones IP.
- **NAT:** Permite compartir una conexión de red mediante traducción de direcciones.
- **SSH:** Protocolo de acceso remoto cifrado.
- **Netplan:** Herramienta de configuración de red en Ubuntu.
