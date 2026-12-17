
# 04 - Administración y monitoreo del sistema

## Descripción

Este módulo reúne comandos para supervisar el funcionamiento del servidor Linux, consultar procesos activos y revisar el consumo de recursos del sistema.

## 1. Administración de procesos

### Consultar procesos activos

```bash
ps aux
```

Muestra los procesos que se están ejecutando en el sistema.

Entre la información presentada se encuentra:

- Usuario propietario del proceso.
- PID (identificador del proceso).
- Porcentaje de CPU utilizado.
- Porcentaje de memoria utilizado.
- Comando que inició el proceso.

### Monitoreo con htop

```bash
htop
```

Permite visualizar los procesos en tiempo real y supervisar el consumo de CPU, memoria y otros recursos.

Si no está instalado:

```bash
sudo apt install htop -y
```

## 2. Administración de almacenamiento

### Consultar espacio disponible

```bash
df -h
```

Muestra el espacio total, utilizado y disponible de los sistemas de archivos.

La opción `-h` presenta los valores en unidades legibles como GB y MB.

### Consultar tamaño de directorios

```bash
du -sh /var/www
```

Permite conocer cuánto espacio ocupa un directorio específico.

- `-s`: Muestra un resumen.
- `-h`: Presenta el tamaño en unidades legibles.

## 3. Administración de memoria

### Consultar memoria RAM

```bash
free -h
```

Muestra información sobre:

- Memoria total.
- Memoria utilizada.
- Memoria disponible.
- Memoria compartida.
- Memoria Swap.

## 4. Administración de servicios con systemd

Systemd permite administrar los servicios que se ejecutan en Linux.

### Consultar el estado de un servicio

```bash
sudo systemctl status ssh
```

Permite comprobar si un servicio está activo, detenido o presenta errores.

### Iniciar un servicio

```bash
sudo systemctl start nombre_servicio
```

Inicia el servicio indicado.

### Detener un servicio

```bash
sudo systemctl stop nombre_servicio
```

Detiene el servicio indicado.

### Reiniciar un servicio

```bash
sudo systemctl restart nombre_servicio
```

Reinicia el servicio.

### Habilitar un servicio al iniciar el sistema

```bash
sudo systemctl enable nombre_servicio
```

Configura el servicio para que se inicie automáticamente durante el arranque.

### Deshabilitar inicio automático

```bash
sudo systemctl disable nombre_servicio
```

Evita que el servicio se inicie automáticamente.

## Objetivo del módulo

Comprender cómo supervisar procesos, administrar recursos de hardware y gestionar servicios mediante systemd para mantener el servidor Linux operativo.
