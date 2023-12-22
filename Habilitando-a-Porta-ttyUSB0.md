# No caso de usuarios de distribuições DEBIAN, pode acontecer de apresentar o seguinte erro:

fatal esptool.py error occurred: [Errno 13] could not open port /dev/ttyUSB0: [Errno 13] Permission denied: '/dev/ttyUSB0'esptool.py v3.0
Serial port /dev/ttyUSB0

### Isso acontece porque a IDE não permissão para acessar a porta especificada, para resolver isso precisamos definir a permissão para que a porta possa ser acessada.

### Abra o terminal e digite: 
- sudo su
- cd /
- cd dev
- chown seu_nome_de_usuario ttyUSB0

Após isso reinicie sua IDE, o problema deve ter sido resolvido.


 
