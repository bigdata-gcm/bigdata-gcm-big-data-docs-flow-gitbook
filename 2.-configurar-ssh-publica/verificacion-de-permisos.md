---
description: >-
  En caso de presentar problemas de autenticación relacionados con los archivos
  SSH, verificar que los permisos de la configuración y las claves sean
  adecuados.
---

# Verificación de permisos

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Los permisos del archivo authorized\_keys en el servidor también deben ser adecuados y pertenecer al usuario correspondiente.
