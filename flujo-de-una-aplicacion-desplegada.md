# Flujo de una aplicación desplegada

Una aplicación independiente puede involucrar varias capas dentro del servidor:

```
                         GitHub
                            ↓
                    Código del proyecto
                            ↓
              ~/Documentos/projects/<proyecto>
                            ↓
                 Proceso de aplicación
                       ↙        ↘
                     PM2       Podman
                       ↘        ↙
                          Nginx
                            ↓
             engine.clinicamedicos.com
                            ↓
                         Usuario
```

No todos los proyectos utilizan Podman. Su utilización depende de los requerimientos específicos de cada aplicación.

{% hint style="danger" %}
**De igual manera, los nuevos desarrollos deben evaluar su incorporación dentro de ATLAS antes de crear una nueva infraestructura independiente.**
{% endhint %}
