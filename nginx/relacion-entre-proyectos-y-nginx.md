# Relación entre proyectos y Nginx

Existe una separación entre el código de las aplicaciones y la configuración utilizada para exponerlas externamente.

Código de los proyectos

```
/home/rpatic/Documentos/projects/<proyecto>
```

Configuración de Nginx

```
/etc/nginx/conf.d/apps/<proyecto>.conf
```

La relación general es:

```
Código del proyecto
        ↓
~/Documentos/projects/<proyecto>
        ↓
Proceso de aplicación
        ↓
PM2 / Podman
        ↓
Nginx
        ↓
HTTPS
        ↓
engine.clinicamedicos.com
```

Esta separación permite administrar la configuración de acceso externo sin modificar directamente el código de la aplicación.

{% hint style="info" %}
Cabe resaltar que esta estructura se explica, porque así se hacía anteriormente para cada proyecto nuevo, pero con <mark style="color:violet;">**ATLAS**</mark> ya todo eso cambió, cada proyecto nuevo simplemente es un nuevo modulo de <mark style="color:violet;">**ATLAS**</mark>, por lo tanto ya no es necesario creaer nuevos <mark style="color:$info;">**.conf**</mark> (por el momento)
{% endhint %}



***
