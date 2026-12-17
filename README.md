# Tarea 15 · Mi primer módulo

**Alumno:** Franco Naraza Flores  
**Módulo:** Sistemas de Gestión Empresarial  
**Curso:** 2026-2027  
**Centro:** Daniel Castelao

## Hito 1 · Entorno y esqueleto

### 1. Configuración de Docker Compose

Configuré los volúmenes del contenedor de Odoo para que pudiera acceder a las carpetas locales `config` y `extra-addons`. De esta manera puedo modificar los archivos del módulo desde mi equipo.

![Configuración Docker Compose](capturas/1.png)

### 2. Configuración de Odoo

Comprobé desde el contenedor el contenido del archivo `odoo.conf`. Configuré la ruta de los módulos personalizados mediante `addons_path` y el directorio de almacenamiento mediante `data_dir`.

![Configuración de Odoo](capturas/2.png)

### 3. Generación del módulo y permisos

Generé el módulo `parguela_reparaciones` utilizando el comando `odoo scaffold`. Después ajusté los permisos dentro del contenedor y comprobé que los archivos pertenecían a mi usuario de Windows.

![Permisos del módulo](capturas/3.png)

### 4. Instalación del módulo

Modifiqué el manifiesto con los datos del módulo y lo instalé en la base de datos `taller_dev` de Odoo 19. Comprobé que aparecían correctamente mi nombre, la versión y el estado de instalación.

![Módulo instalado](capturas/4.png)