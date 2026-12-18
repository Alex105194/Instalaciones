# 1. Creación de máquina virtual

1. Clicamos en la opción nueva:
![](UT2/imagenes/T1/Imagen1.png)
2. Introducimos el nombre, y seleccionamos la ISO del sistema operativo que queremos instalar, en este caso no hace falta modificar nada mas.
GNU/Linux: no tiene en cuenta la instalación desatendida; aunque no se marque, pedirá datos durante el proceso.
![](UT2/imagenes/T1/Imagen2.png)
3. En el apartado de instalacion desatendida no podemos tocar nada y tampoco hace falta ya que linux no tiene en cuenta la instalación desatendida.
![](UT2/imagenes/T1/Imagen3.png)
4. Especificamos cuanta memoria RAM y cuantos nucleos del procesador queremos usar queremos. En nuestro caso 2500 MB de memoria RAM y 1 nucleo del procesador
![](UT2/imagenes/T1/Imagen4.png)
5. Por último de la creación de la máquina virtual antes de proceder con la instalación, elegimos la cantidad de almacenamiento que queremos y que tipo de disco vamos a utilizar, en nuestro caso dinamico por lo que no hace falta modificar nada, solo la cantidad ya que viene puesto por defecto.
![](UT2/imagenes/T1/Imagen5.png)
6. Una vez creada también podemos modificarle la memoria de video, en nuestro caso vamos a poner 128, y ya estaría la maquina para utilizar.
![](UT2/imagenes/T1/Imagen6.png)

# 1.1 Instalación del sistema operativo Lubuntu

1. Para instalar el sistema operativo clicamos en la primera opción.
![](UT2/imagenes/T1/Imagen1.1.png)
2. En esta ventana podemos seleccionar el lenguaje y la conexión de internet, luego aparecen dos opciones, la de try Lubuntu es para usar el sistema sin instalación, mientras que install Lubuntu si instalamos el sistema operativo. En nuestro caso como queremos remos instalar el sistema operativo le damos a Install Lubuntu
![](UT2/imagenes/T1/Imagen1.2.png)
3. La primea opción "Primeros pasos" te muestra si no cumples con algún requisito para la instalación
![](UT2/imagenes/T1/Imagen1.3.png)
4. Elegimos la región y la zona horaria
![](UT2/imagenes/T1/Imagen1.4.png)
5. Elegimos el idioma del teclado
![](UT2/imagenes/T1/Imagen1.5.png)
6. Elegimos si queremos una instalación normal/ completa o una mínima del sistema operativo.
![](UT2/imagenes/T1/Imagen1.6.png)
7. Elegimos si queremos borrar el disco e instalar el sistema o si queremos realizar un particionado manual. Tambien tenemos la opción de cifrar el sistema y cambiar la ubicación del arranque.
![](UT2/imagenes/T1/Imagen1.7.png)
8. Creamos el usuario con su contraseña.
![](UT2/imagenes/T1/Imagen1.8.png)
9. Nos muestra un resumen de las opciones seleccionadas y creadas.
![](UT2/imagenes/T1/Imagen1.9.png)
10. Al darle a instalar nos salta este aviso el cual aceptamos.
![](UT2/imagenes/T1/Imagen1.10.png)
11. Y ya se nos estaría instalando el sistema operativo Lubuntu
![](UT2/imagenes/T1/Imagen1.11.png)
12. Un vez terminado ya podríamos usar el sistema operativo.
![](UT2/imagenes/T1/Imagen1.12.1.png)
![](UT2/imagenes/T1/Imagen1.12.2.png)
![](UT2/imagenes/T1/Imagen1.12.3.png)

# 1.2 Actualización de las aplicaciones y el sistema operativo

Con tres comandos vamos a realizar estas instalaciones:
1. sudo apt update: con este comando actualizamos los paquetes.
![](UT2/imagenes/T1/Imagen2.1.png)
2. sudo apt upgrade -y: actualizamos las aplicaciones instaladas.
![](UT2/imagenes/T1/Imagen2.2.png)
3. sudo apt full-upgrade -y: actualiza los paquetes del sistema y sus dependencias
![](UT2/imagenes/T1/Imagen2.3.png)
4. Reinicia el ordenador para que los cambios se apliquen.

# 1.3 EndeavourOS

1. Abriría el terminal.
2. Ejecutaría el siguiente comando para buscar e instalar todas las actualizaciones disponibles: sudo pacman -Syu
  1. sudo: ejecuta el comando con permisos de administrador.
  2. pacman: es el gestor de paquetes de EndeavourOS.
  3. -S: sincroniza e instala paquetes.
  4. -y: actualiza las bases de datos de los repositorios.
  5. -u: actualiza todos los paquetes instalados.
3. Introduciría la contraseña de administrador cuando me la solicitase y confirmaría la instalación de las actualizaciones escribiendo Y si fuese necesario.
4. Esperaría a que terminase el proceso de actualización.
5. Finalmente, reiniciaría el ordenador para aplicar los cambios si fuese necesario, utilizando el comando: sudo reboot