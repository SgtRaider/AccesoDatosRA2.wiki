### Hacer Login

Al iniciar la aplicación en caso de que no haya ningun problema con la base de datos u la conexión, el programa nos pedira que escribamos un usuario y contraseña en la aplicación, el cual nos dará acceso a la aplicación. Este usuario y contraseña deberá estar registrado en nuestra base de datos antes de hacer este primer login. Por defecto las bases de datos vienen con tres usuarios uno por cada uno de los roles del programa. Los usuarios son:

   * -Usuario = Raider -Contraseña = 1234 -Rol = administrador

   * -Usuario = Guillermo -Contraseña = 1234 -Rol = usuario

   * -Usuario = Dani -Contraseña = 1234 -Rol = tecnico

Los tres distintos roles permiten a los usuarios de la aplicación acceder a determinado apartados de esta, menos al administrador el cual tiene un acceso total. Restricciones de cada rol:

   * Administrador = Acceso total.

   * Tecnico = Únicas restricciones modificar preferencias e importar base de datos.

   * Usuario = Solo tiene como permiso, el poder consutar las bases de datos.

***
### Acciones de la aplicación

![](https://github.com/SgtRaider/AccesoDatosRA2/blob/master/Screenshot_1.png)

Esta es la imagen que nos encontraremos tras hacer login en la aplicación. En la interfaz de cuarteles podremos guardar, modificar y eliminar los distintos cuarteles, así como verlos listados en la tabla situada en la parte inferior. Para poder ver los datos de un cuartel/unidad/soldado mejor, deberemos hacer click en una de las filas que aparecerán en la tabla, cuando tengamos datos, lo que hará que el dato sea listado en las cajas de texto.

En el caso de que queramos modificar o eliminar un dato, en el caso de modificar primero tendremos que hacer click sobre la fila a modificar, en el momento que los datos hayan sido cargados en las cajas de texto, procederemos a hacer las modificaciones deseadas sobre los campos, tras esto haremos click sobre el botón modificar, el cual en caso de que aceptemos el dialogo que emite, ejecutará la modificación.

En el caso del elminar solo deberemos hacer click en la fila y darle al botón eliminar.
!!! Atención ¡¡¡ En el caso de eliminar un cuartel, todas las unidades y soldados pertenecientes serán eliminados al igual que si eliminamos un cuartel, todos sus soldados seran eliminados.

***

### Preferencias

![](https://github.com/SgtRaider/AccesoDatosRA2/blob/master/Screenshot_2.png)

En las preferencias el administrador podrá elegir los datos de conexión con la base de datos, por defecto en caso de que el usuario se conecte por primera vez se generará un documento de preferencias automático, el cual conectara con un servidor remoto el cual tiene la base de datos integrada. En el caso de querer cambiar los datos solo hay que ir opciones>preferencias en la parte superior de la aplicación y cambiar los datos requeridos.

En caso de problema al conectar, debido a que en el ordenador no exista la base de datos o nos hayamos confundido al introducir los datos de conexión, la aplicación restringirá todas las acciones, menos el login.
Si queremos acceder a los datos de preferencias deberemos introducir el código de seguridad.

Codigo de seguridad = 20111956

Este codigo nos permitirá corregir los datos de conexión en caso de ser erroneos.