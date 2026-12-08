REDIRECCIONES:
La diferencia entre "> archivo 2>&1" y "2>&1 > archivo" es que en el primer caso stdout se redirección a archivo y stderr se redirección a donde está stdout en ese momento, en este caso a archivo; en el segundo caso primero se redirecciona stderr a donde está stdout en ese momento, el cual en este caso es la pantalla, después stdout se redirecciona a archivo pero stderr sigue estando redireccionado a la pantalla.

PERMISOS:
La 'x' en un directorio permite entrar al directorio y acceder a los contenidos de este.
