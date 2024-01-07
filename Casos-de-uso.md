## Nombre del Caso de Uso: Registro de Usuario en el Sistema
### Actores:
1. Usuario 
### Objetivo:
Permitir que un usuario nuevo se registre en el sistema proporcionando la información requerida.
### Precondiciones:
1. El usuario accede a la página principal del sistema.
### Flujo Principal:
1. El usuario hace clic en el enlace "Registrarse".
2. El sistema presenta un formulario de registro con los siguientes campos:
* Nombre de usuario
* Dirección de correo electrónico
* Contraseña
* Repetir Contraseña
3. El usuario completa todos los campos del formulario.
4. El usuario hace clic en el botón "Registrarse".
5. El sistema verifica que todos los campos estén completos y que las contraseñas coincidan.
6. Si la verificación es exitosa, el sistema crea una cuenta para el usuario y muestra un mensaje de confirmación de registro.
### Flujos Alternativos:
* Campos Incompletos: Si el usuario intenta registrarse con campos incompletos, el sistema muestra un mensaje de error indicando qué campos deben completarse.
* Contraseñas No Coinciden: Si las contraseñas ingresadas por el usuario no coinciden, el sistema muestra un mensaje de error y solicita al usuario que vuelva a ingresar las contraseñas.
### Postcondiciones:
1. Se crea una nueva cuenta de usuario en el sistema.
2. El usuario recibe un mensaje de confirmación de registro.
 
## Nombre del Caso de Uso: Registro de Usuario Administrador
### Actores:
1. Administrador del Sistema
### Objetivo:
Permitir que un administrador registrado agregue un nuevo usuario al sis-tema proporcionando la información requerida.
###  Precondiciones:
1. El usuario que ha iniciado sesión tiene permisos de administrador.
### Flujo Principal:
1. El administrador hace clic en la opción "Registro de Usuarios".
2. El sistema presenta un formulario de registro con los siguientes campos:
* Nombre de usuario
* Dirección de correo electrónico
* Rol del usuario
* Contraseña
* Repetir Contraseña
3. El administrador completa los campos del formulario con la información del nuevo usuario, incluyendo el rol, que puede ser Cliente, Empleado Financiero, Empleado Comercial,  Empleado Atención Cliente o Administrador.
4. El administrador hace clic en el botón "Registrarse" para agregar al nuevo usuario al sistema.
5. El sistema verifica que todos los campos estén completos y que las contraseñas coincidan.
6. Si la verificación es exitosa, el sistema crea una cuenta para el nuevo usuario con el rol especificado.
7. El sistema muestra un mensaje de confirmación de que el usuario ha sido regis-trado exitosamente.
### Flujos Alternativos:
* Contraseñas No Coinciden: Si las contraseñas ingresadas por el administrador no coinciden, el sistema muestra un mensaje de error y pide que los campos se rellenen correctamente.
* Campos Incompletos: Si el administrador intenta registrar un usuario con un campo incompleto, el sistema muestra un mensaje de error indicando que hay campos sin completar
### Postcondiciones:
1. Se crea una nueva cuenta de usuario en el sistema con el rol especificado.
2. El sistema muestra el mensaje de confirmación.

## Nombre del Caso de Uso: Crear Servicio
### Actores:
1. Empleado de Ventas
### Objetivo:
Permitir que un empleado de ventas cree un nuevo servicio en el sistema proporcionando la información requerida.
### Precondiciones:
1. El usuario que ha iniciado sesión es un Empleado Financiero.
### Flujo Principal:
1. El empleado de ventas hace clic en la opción "Crear Servicio".
2. El sistema presenta un formulario de creación de servicio con los siguientes campos:
* Nombre del Servicio
* Precio del Servicio
* Tipo de Servicio (Fibra, Fijo o Móvil)
3. El empleado de ventas completa los campos del formulario con la información del nuevo servicio.
4. Dependiendo del Tipo de Servicio seleccionado:
* Si el Tipo de Servicio es Fibra: Aparece el campo "Velocidad Contratada (mb)", el empleado de ventas escribe un valor numérico.
* Si el Tipo de Servicio es Fijo: Aparecen los campos "Minutos Máximos Permitidos" y "Llamadas Máximas Permitidas", el empleado de ventas los completa con valores numéricos.
* Si el Tipo de Servicio es Móvil: Aparecen los campos "Minutos Máximos Permitidos", "Llama-das Máximas Permitidas", "Datos Máximos Permitidos" y "Roaming" el empleado de ventas los completa con valores nu-méricos y marca “Roaming” si se permite esa opción en el ser-vicio.
5. El empleado de ventas hace clic en el botón "Guardar" para agregar el nuevo servicio al sistema.
6. El sistema valida la información ingresada y registra el nuevo servicio en la base de datos.
7. El sistema muestra un mensaje de confirmación.
### Flujos Alternativos:
* Campos Incompletos: Si el empleado de ventas intenta crear un servicio con campos incompletos, el sistema muestra un mensaje de error indicando qué hay campos que  deben completarse.
### Postcondiciones:
1. Se crea un nuevo servicio en el sistema con la información proporcionada.
2. El sistema muestra un mensaje de confirmación al empleado de ventas.