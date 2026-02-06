Esta sección describe los pasos necesarios para configurar, compilar, ejecutar y generar el archivo ejecutable de la aplicación Sistema de Administración de Citas.

---

### Requisitos del sistema

* Java Development Kit (JDK) versión 11 o superior
* Sistema operativo compatible con Java (Windows, macOS o Linux)
* Acceso a la terminal o consola de comandos

---

### Compilación del proyecto

Desde la carpeta raíz del proyecto, ejecutar el siguiente comando:

```bash
javac -d out src/Main.java src/model/*.java src/service/*.java
```

Este comando compila todas las clases del proyecto y genera los archivos `.class` dentro de la carpeta `out`.

---

### Ejecución de la aplicación

Una vez compilado el proyecto, ejecutar:

```bash
java -cp out Main
```

Al ejecutarse, el sistema solicitará las credenciales de acceso y posteriormente mostrará el menú principal con las opciones disponibles.

---

### Generación del archivo JAR ejecutable

Para generar un archivo JAR ejecutable, se deben seguir los siguientes pasos:

1. Compilar el proyecto asegurándose de que todos los archivos `.class` se encuentren en la carpeta `out`.

2. Crear el archivo JAR con el siguiente comando:

```bash
jar cfe SistemaCitas.jar Main -C out .
```

3. Ejecutar el archivo JAR generado:

```bash
java -jar SistemaCitas.jar
```

Este archivo JAR es portable y puede ejecutarse en cualquier sistema que cuente con Java instalado.

---

### Manejo de archivos de datos

La aplicación utiliza una carpeta llamada `db` para almacenar los archivos CSV que contienen la información de doctores, pacientes y citas.
En caso de que estos archivos no existan, el sistema los crea automáticamente durante la ejecución.

Los archivos de datos no se incluyen en el repositorio, ya que son generados dinámicamente por la aplicación.


