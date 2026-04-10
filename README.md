# MallSystem V2

## Descripcion del proyecto

MallSystem V2 es una aplicacion web desarrollada con ASP.NET Core MVC que permite gestionar locales comerciales dentro de un centro comercial.

El sistema incluye autenticacion de usuarios y operaciones CRUD (crear, leer, actualizar y eliminar), asegurando que solo usuarios autenticados puedan acceder a la gestion de los locales.


## Funcionalidades

* Inicio de sesion mediante usuario y contraseña
* Proteccion de rutas mediante autorizacion
* Registro de nuevos locales
* Visualizacion de la lista de locales
* Edicion de informacion de locales
* Eliminacion de locales
* Cierre de sesion


## Como usar la aplicacion

1. Ejecutar el proyecto desde Visual Studio o mediante el comando:

   dotnet run

2. Abrir el navegador y acceder a:

   [http://localhost:5152/)
   O escribe en la terminal dotnet run

3. Iniciar sesion con las credenciales:

   usuario: admin
   clave: 1234

4. Una vez dentro del sistema, el usuario puede crear, editar y eliminar locales.

5. Para salir del sistema, usar la opcion de cerrar sesion.



## Soporte

En caso de errores o problemas, se recomienda:

* Verificar que .NET SDK este instalado correctamente
* Revisar la estructura de carpetas del proyecto
* Ejecutar la aplicacion en modo desarrollo para ver los errores

## Autores

Roberto
Estudiante de Ingenieria de Software

## Notas

Este proyecto utiliza almacenamiento en memoria, por lo que los datos se pierden al reiniciar la aplicacion.

Las credenciales estan definidas directamente en el codigo y su uso es unicamente con fines academicos.
