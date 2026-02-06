El Sistema de Administración de Citas fue diseñado siguiendo los principios de la programación orientada a objetos, dividiendo la aplicación en clases que representan las entidades principales del sistema y clases de servicio que gestionan la lógica de negocio y la persistencia de la información.

La aplicación se ejecuta desde consola y cuenta con un flujo de control que permite al usuario autenticarse y posteriormente acceder a un menú de opciones para la gestión de doctores, pacientes y citas.

Diagrama de flujo
<img width="201" height="347" alt="Captura de pantalla 2026-02-05 a la(s) 10 07 35 p m" src="https://github.com/user-attachments/assets/b89e9960-20d4-48f5-85d4-d7718adb7886" />
<img width="360" height="273" alt="Captura de pantalla 2026-02-05 a la(s) 10 07 30 p m" src="https://github.com/user-attachments/assets/d3b8a663-7c14-42fc-a81c-ca5a60225de2" />


Descripción de clases
Clase Main

Es la clase principal de la aplicación. Contiene el método main y se encarga de:

Inicializar el sistema.

Solicitar las credenciales del administrador.

Mostrar el menú principal.

Redirigir las acciones del usuario a las clases de servicio correspondientes.

Clase Doctor

Representa a un doctor del consultorio.

Atributos principales:

id

nombre

especialidad

Esta clase se utiliza como modelo de datos para registrar y consultar doctores.

Clase Paciente

Representa a un paciente del consultorio.

Atributos principales:

id

nombre

edad

Permite almacenar la información básica de los pacientes registrados.

Clase Cita

Representa una cita médica.

Atributos principales:

id

fecha

hora

motivo

idDoctor

idPaciente

Cada cita se encuentra asociada a un doctor y a un paciente previamente registrados.

Clase DoctorService

Clase de servicio encargada de la gestión de doctores.

Responsabilidades:

Registrar doctores.

Listar doctores.

Guardar y leer la información desde archivos CSV.

Clase PacienteService

Clase de servicio encargada de la gestión de pacientes.

Responsabilidades:

Registrar pacientes.

Listar pacientes.

Persistir la información en archivos CSV.

Clase CitaService

Clase de servicio encargada de la gestión de citas.

Responsabilidades:

Crear citas médicas.

Validar la existencia de doctores y pacientes.

Almacenar las citas en archivos CSV.

Manejo de archivos y excepciones

La aplicación utiliza archivos CSV para almacenar la información de doctores, pacientes y citas.
En caso de que los archivos no existan, el sistema los genera automáticamente.

El programa cuenta con manejo de excepciones para evitar cierres inesperados y mostrar mensajes de error claros al usuario.