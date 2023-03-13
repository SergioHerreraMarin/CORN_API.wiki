Bienvenido a la Wiki de la base de datos "Corndb". Esta base de datos ha sido diseñada para ser utilizada en una aplicación de transferencias de moneda, y se compone de dos tablas: "Users" y "Transactions".

La base de datos "Corndb" se compone de dos tablas:

Users
La tabla "Users" se utiliza para almacenar información sobre los usuarios de la aplicación. Contiene las siguientes columnas:

id(clave primaria): el número de teléfono del usuario.
userName: el nombre del usuario.
userLastName: el apellido del usuario.
userEmail: el correo electrónico del usuario.
userPhoneNumber: El número de telefono del usuario
userBalance: el dinero del usuario.
userStatus: el estado del usuario.
userStatusModifyTime: la fecha y hora de la ultima vez que se modifico el estado.
userPassword: la contraseña del usuario.
userSessionToken: el token de session que tiene el usuario al registrarse o iniciar sesion.
userDNIFront: string de la imagen del DNI frontal
userDNIBack: string de la imagen del DNI trasero

Transactions
La tabla "Transactions" se utiliza para almacenar información sobre las transacciones realizadas por los usuarios de la aplicación. Contiene las siguientes columnas:

id (clave primaria): un identificador único para cada transacción, autoincremental.
origin (clave externa): el número de teléfono del usuario que envía el dinero.
destination (clave externa): el número de teléfono del usuario que recibe el dinero.
amount: el monto de la transacción.
token: un código de seguridad generado para cada transacción.
accepted: un indicador booleano que muestra si la transacción ha sido aceptada o no.
timeSetup: la fecha y hora en que se configuró la transacción.
timeStart: la fecha y hora en que se inició la transacción.
timeFinish: la fecha y hora en que se completó la transacción.
timeAccept: la fecha y hora en que se aceptó la transacción.
Las columnas "origin" y "destination" son claves externas que se refieren a la columna "userPhoneNumber" de la tabla "Users".

![image](https://user-images.githubusercontent.com/73801768/224802439-bf03f34a-caf2-40c9-baaf-fe2aa4ed7848.png)

La base de datos "Corndb" proporciona una estructura sólida para una aplicación de transferencias de dinero. Con las dos tablas "Users" y "Transactions", se pueden realizar y almacenar fácilmente transacciones entre los usuarios de la aplicación. Además, la base de datos es escalable y se puede ampliar para incluir más funcionalidades y características, según sea necesario.