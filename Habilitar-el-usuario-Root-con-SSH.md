### Asignar una contraseña al usuario Root
Inicie con mayores privilegios con el usuario por omisión.

`sudo passwd root`

Se le pedirá que agregue y repita la nueva contraseña.

### Modificar el fichero de configuración para SSH
La ruta absoluta del fichero: /etc/ssh/sshd_config

`nano /etc/ssh/sshd_config`
> Cambiar la directiva: #PermitRootLogin prohibit-password

> Por la siguiente: PermitRootLogin yes

Luego guarde y reinicie el servicio SSH.

`/etc/init.d/ssh restart`

Listo para trabajar las conexiones SSH, intente loguearse.

`ssh root@[ip_address]`