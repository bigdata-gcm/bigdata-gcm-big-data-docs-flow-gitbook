---
description: Esto aplica para proyectos que tienen pm2 o son estáticos.
---

# 11. Procedimiento de actualización

Cuando se realiza un cambio en un proyecto independiente, debe seguirse un procedimiento controlado para garantizar que la nueva versión quede correctamente desplegada y validada.

Flujo general de actualización

\*\*1. Developer\
\*\*El desarrollador realiza los cambios correspondientes en el proyecto.

**↓**

\*\*2. GitHub --- Big Data\
\*\*Los cambios son enviados al repositorio correspondiente en GitHub.

**↓**

**3. Actualizar el proyecto en el servidor**\
Se identifica el proyecto que debe actualizarse y se procede según su tipo de despliegue.

**¿El proyecto es estático?**

**Sí → Proyecto estático**

1. **Git pull**

Traer el nuevo código al servidor.

2. **Instalar dependencias**

> Si el proyecto requiere nuevas dependencias, estas deben instalarse antes de generar la versión final.

3. **Build**

Ejecutar el proceso de compilación correspondiente al proyecto.

Por ejemplo:

> pnpm build

El comando exacto dependerá de la tecnología y configuración de cada proyecto.

**No → Proyecto administrado mediante PM2**

* Ingresar a PM2 View.
* Buscar el proyecto correspondiente.
* Seleccionar el proyecto.
* Hacer clic en el botón Deploy.
* PM2 View ejecutará el proceso de actualización definido para el proyecto.

**↓**

**4. Validar la aplicación**

Finalmente, comprobar que la aplicación funciona correctamente.

La validación debe incluir, cuando corresponda:

* Acceso mediante la URL correspondiente.
* Funcionalidades principales.
* Logs de la aplicación.
* Estado del proceso PM2.
* Estado de los contenedores Podman, si el proyecto los utiliza.
* Respuesta de las APIs.
* Ausencia de errores críticos.

Flujo resumido

Developer\
↓\
GitHub --- Big Data\
↓\
Actualizar proyecto\
↓\
¿Proyecto estático?

**Sí** → Actualizar código → Instalar dependencias\
→ Build → Validar aplicación

**No** → PM2 View → Seleccionar proyecto → Deploy → Validar aplicación

Después de una actualización es importante verificar tanto:

1. El estado del proceso PM2.
2. El estado de los contenedores Podman, si existen.

Una aplicación puede aparecer como online en PM2 y aun así estar funcionalmente degradada debido a una dependencia externa caída.
