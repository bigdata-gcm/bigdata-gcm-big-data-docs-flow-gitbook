# Configuración individual de aplicaciones

Las configuraciones específicas de las aplicaciones se encuentran en:

```
/etc/nginx/conf.d/apps
```

La estructura actual es:

```
apps/
├── agendamiento.conf
├── api-export-excel-reportes.conf
├── api-giro-cama.conf
├── api-patologia.conf
├── api-ruta-oncologica.conf
├── atlas.conf
├── cartera-dashboard-assigna.conf
├── container-view.conf
├── control-venopunciones.conf
├── cumplimiento.conf
├── estudios-errados.conf
├── facturacion-por-servicio.conf
├── facturar-sin-egreso.conf
├── getion-autorizaciones.conf
├── junta-medica.conf
├── paciente-trazador.conf
├── pm2-view.conf
├── reportes-estudios.conf
├── reportes.conf
├── ruta-oncologica.conf
├── seguridad-paciente.conf
└── smart-lab.conf
```

Cada archivo contiene normalmente la configuración de reverse proxy correspondiente a una aplicación o servicio.

Por ejemplo:

```
/etc/nginx/conf.d/apps/pm2-view.conf
```

contiene la configuración necesaria para publicar PM2 View mediante Nginx.

{% hint style="info" %}
Todos los archivos de conf.d/apps están alojados en repositorio institucional de Github, puedes verlos dando click en: [nginx .conf github](https://github.com/bigdata-gcm/archivos-.conf-nginx)
{% endhint %}

