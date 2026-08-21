# 2. Configurar ssh publica

{% hint style="info" %}
**Importante:** durante todo el proceso se debe compartir únicamente la clave pública (`.pub`). **Nunca se debe compartir la clave privada**, por ejemplo `id_ed25519`.
{% endhint %}

1. Una vez generada la clave SSH, ubica el archivo `.pub`. Normalmente se encuentra en:

```
C:\Users\tu_usuario\.ssh\
```

o en la ruta donde ejecutaste `ssh-keygen`.

Para visualizar el contenido de la clave pública desde PowerShell:

```powershell
Get-Content .\id_ed25519.pub
```

Copia **todo el contenido de la línea**, que normalmente comienza con `ssh-ed25519`.

2. Entrega esta clave pública a un compañero del área de Big Data que ya tenga acceso al servidor. Si nadie del equipo tiene acceso, se debe solicitar al encargado de Infraestructura y Seguridad.
3. La persona que tenga acceso al servidor debe ingresar a la carpeta `.ssh` del usuario correspondiente:

```bash
cd ~/.ssh
```

4. Abrir o editar el archivo `authorized_keys`:

```bash
nano authorized_keys
```

5. Agregar al final del archivo el contenido completo de la clave pública que fue entregada.

**Importante:** cada clave pública debe quedar en una línea independiente.

6. Guardar los cambios en `nano`:

* `Ctrl + X`
* Confirmar con `Y`
* Presionar `Enter`

7. Una vez agregada la clave pública en el servidor, podemos pasar a configurar el SSH en el PC de desarrollo. Para esto, se debe configurar el archivo `config` dentro de:

```
C:\Users\tu_usuario\.ssh\
```

El siguiente paso es cómo crear y configurar ese `config` para conectarse al servidor de forma sencilla, por ejemplo usando `ssh nombre-servidor`.
