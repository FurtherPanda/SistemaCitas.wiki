El Sistema de Administración de Citas fue diseñado siguiendo los principios de la programación orientada a objetos, dividiendo la aplicación en clases que representan las entidades principales del sistema y clases de servicio que gestionan la lógica de negocio y la persistencia de la información.

La aplicación se ejecuta desde consola y cuenta con un flujo de control que permite al usuario autenticarse y posteriormente acceder a un menú de opciones para la gestión de doctores, pacientes y citas.

Diagrama de flujo

El flujo general del sistema es el siguiente:

Inicio del programa.

Carga y validación de archivos de datos.

Solicitud de credenciales de acceso.

Validación del usuario administrador.

Despliegue del menú principal.

Ejecución de la opción seleccionada:

Alta de doctores.

Alta de pacientes.

Creación de citas.

Listado de información.

Almacenamiento de los datos en archivos CSV.

Finalización del programa cuando el usuario decide salir.

Este flujo garantiza que solo usuarios autorizados puedan acceder al sistema y que la información se conserve entre ejecuciones.