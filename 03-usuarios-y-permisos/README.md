
# 03 - Gestión de usuarios, grupos y permisos

## Descripción

Linux permite administrar múltiples usuarios y grupos para controlar el acceso al sistema y los recursos disponibles.

Este módulo documenta la creación de usuarios, asignación de grupos y administración de permisos sobre archivos y directorios.

## 1. Creación de usuarios

### Crear un usuario

```bash
sudo adduser ana
```

Crea un nuevo usuario llamado `ana`.

Durante el proceso se solicita establecer una contraseña y completar información opcional.

### Acceso mediante SSH

Una vez creado el usuario, puede conectarse al servidor mediante SSH si el servicio y las políticas de acceso lo permiten.

```bash
ssh ana@192.168.56.101
```

## 2. Administración de grupos

### Agregar un usuario al grupo sudo

```bash
sudo usermod -aG sudo ana
```

Agrega al usuario `ana` al grupo `sudo`, permitiéndole ejecutar comandos administrativos mediante sudo.

- `-a`: Agrega el grupo sin eliminar los grupos suplementarios existentes.
- `-G`: Especifica los grupos suplementarios.

### Consultar grupos de un usuario

```bash
groups ana
```

Muestra los grupos a los que pertenece el usuario.

También se puede consultar la información mediante:

```bash
id ana
```

## 3. Administración de permisos

Linux utiliza permisos para controlar las operaciones que pueden realizar los usuarios sobre archivos y directorios.

Los permisos principales son:

| Permiso | Significado |
|---|---|
| r | Lectura |
| w | Escritura |
| x | Ejecución |

### Modificar permisos con chmod

```bash
sudo chmod 700 archivo
```

Asigna los siguientes permisos:

- Propietario: lectura, escritura y ejecución.
- Grupo: sin permisos.
- Otros usuarios: sin permisos.

### Interpretación de permisos

| Número | Permiso |
|---|---|
| 7 | Lectura, escritura y ejecución |
| 6 | Lectura y escritura |
| 5 | Lectura y ejecución |
| 4 | Solo lectura |
| 0 | Sin permisos |

### Cambiar propietario con chown

```bash
sudo chown ana:ana test/
```

Cambia el propietario y el grupo del directorio `test` a `ana`.

Para modificar también el contenido de forma recursiva:

```bash
sudo chown -R ana:ana test/
```

## 4. Consultar archivos y propietarios

### Listar archivos con información detallada

```bash
ls -l
```

Muestra permisos, propietario, grupo, tamaño y fecha de modificación.

### Listado detallado incluyendo archivos ocultos

```bash
ls -la
```

En algunas instalaciones, `ll` es un alias de `ls -l`.

## Objetivo del módulo

Aprender a gestionar cuentas de usuario, asignar privilegios administrativos y controlar el acceso a archivos y directorios mediante permisos de Linux.
