# Certificados SSL

Los certificados utilizados por Nginx se encuentran en:

```
/home/rpatic/ssl
```

Actualmente, la configuración principal de Nginx utiliza:

```
/home/rpatic/ssl/fullchain.crt
/home/rpatic/ssl/tls.key
```

Estos archivos permiten establecer conexiones HTTPS para:

```
https://engine.clinicamedicos.com
```

La clave privada tls.key debe tratarse como información sensible.

No debe:

* Compartirse con otros usuarios.
* Subirse a repositorios.
* Incluirse en proyectos.
* Publicarse.
* Enviarse mediante canales no autorizados.

{% hint style="info" %}
Todos estos archivos están alojados en el repositorio institucional, para que no tengas problemas en caso que se reinicie el servidor y tengas que configurar todo de 0. Puedes visitar el siguiente enlace: [ssl github](https://github.com/bigdata-gcm/ssl)
{% endhint %}

