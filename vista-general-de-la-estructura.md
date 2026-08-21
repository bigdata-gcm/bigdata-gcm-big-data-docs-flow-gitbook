# Vista general de la estructura

La estructura principal del servidor puede resumirse de la siguiente manera:

```
/home/rpatic
│
├── ssl
│   ├── fullchain.crt
│   └── tls.key
│
└── Documentos
    │
    └── projects
        │
        ├── ATLAS
        ├── pm2-view
        ├── containers-view
        ├── Api-Report-Giro-Cama
        ├── Api-Ruta-Oncologica
        ├── gestion-autorizaciones
        ├── paciente-trazador
        ├── smart-lab
        └── ...


/etc/nginx
│
└── conf.d
    │
    ├── rpatic.conf
    │
    └── apps
        ├── atlas.conf
        ├── pm2-view.conf
        ├── container-view.conf
        ├── api-giro-cama.conf
        ├── reportes.conf
        └── ...


```
