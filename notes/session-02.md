systemctl start vs enable:
systemctl start: Inicia el servicio en este preciso momento pero no es persistente, no iniciará automáticamente si el sistema es reiniciado.
systemctl enable: Hace que el comportamiento determinado del servicio sea iniciar cuando inicia el sistema.
systemctl enable --now: Hace que el servicio inicie con el sistema y además lo activa en este instante.

ss -tulpn sudo vs no sudo:
Ambas muestran una tabla del mismo tamaño con NetId, State, Recv-Q, Send-Q, Local Adress:Port, Peer Adress:Port, Process. Las únicas diferencias son:
ss -tulpn: La columna Process solo muestra entradas sobre las cuales el usuario tiene control / permisos.
sudo ss -tulpn: La columna Process muestra todas las entradas de todos los procesos.
