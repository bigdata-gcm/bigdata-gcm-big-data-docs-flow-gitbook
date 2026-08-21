# 1. Generar una clave SSH

Para acceder al servidor mediante SSH, cada usuario debe contar con su propio par de claves SSH.

Desde el equipo local, ejecutar:

```
ssh-keygen -t ed25519 -C "tu_correo@example.com"
```

Durante el proceso se solicitará la ubicación donde se almacenará la clave y, opcionalmente, una contraseña (passphrase) para protegerla.

Por defecto, se generarán los siguientes archivos:

```
id_ed25519: clave privada.
id_ed25519.pub: clave pública.
```

Importante: la clave privada nunca debe compartirse. La clave que se debe colocar en el servidor es únicamente la clave pública (.pub).
