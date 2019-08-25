**Generar clave**

`ssh-keygen -t ecdsa`

**Ver claves**

`ls -lha /c/Users/Usuario/.ssh/`

**Copiar credenciales**

`ssh-copy-id -i /c/Users/Usuario/.ssh/id_ecdsa root@31.220.62.62`

**Acceder al host remoto**

`ssh root@31.220.62.62`