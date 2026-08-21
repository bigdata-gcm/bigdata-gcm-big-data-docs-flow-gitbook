---
description: >-
  Recuerda que lo ideal es que sea un nuevo modulo de atlas, pero si se requiere
  que sea un proyecto individual este es el paso a seguir en base a organización
---

# Organización de un nuevo proyecto

Al incorporar un nuevo proyecto al servidor se debe mantener una separación clara entre los diferentes componentes.

Código

```
~/Documentos/projects/<proyecto>
```

Configuración Nginx

```
/etc/nginx/conf.d/apps/<proyecto>.conf
```

Certificados

```
/home/rpatic/ssl
```

Procesos

* PM2, cuando corresponda.

Contenedores

* Podman, cuando corresponda.

Monitorización

* PM2 View y Containers View, según corresponda.

