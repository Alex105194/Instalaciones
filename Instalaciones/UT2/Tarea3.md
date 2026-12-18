# 3. Controladores

## Identificación de hardware

1. Tecla Windows + r
2. Escribimos msinfo32
3. Buscamos la opción de fabricante de la placa base y el producto de la placa base.

## Desinstalación previa

1. Hacemos click derecho en el icono de windows y seleccionamos administrador de dispositivos.
2. Buscamos el apartado Adaptadores de red y lo desplegamos.
3. Hacemos click derecho en nuestro adaptador de red en este caso Intel Ethernet Connection y seleccionamos "Desinstalar el dispositivo".

## Actualización de la tarjeta de red

1. Entramos en la página oficial de nuestra placa base y seleccionamos "Soporte".
2. Una vez en soporte seleccionamos "Drivers & Downloads", en la segunda opción en "Drivers", en la tercera nuestro sistema operativo y en la cuarta "LAN Drivers".
3. Bajamos hasta encontrar Realtek PCI-E Ethernet Drivers, hay más opciones, como para wifi, bluetooth, etc, pero en nuestro caso solo necesitamos el de Ethernet.
4. Una vez descargado, descomprimimos el zip. Entramos en administrador de dispositivos buscamos la opción Adaptadores de red, Intel Ethernet Connection. Hacemos click derecho y seleccionamos actualizar Controlador. Nos va a salir de buscar automáticamente o examinar en mi pc, seleccionamos el archivo descargado y descomprimido, le damos a siguiente y ya se actualizaría el driver.

Hay otra manera, a veces en la carpeta comprimida viene un .exe, en este caso lo único sería ejecutarlo y automáticamente se actualizaría el driver.
````[cite: 32, 33, 34, 35, 36]