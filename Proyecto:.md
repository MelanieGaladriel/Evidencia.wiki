### Diagrama de flujo:
![Diagrama sin título (1)](https://github.com/MelanieGaladriel/Evidencia/assets/125153167/967163d0-6b29-407d-9bf3-8d9f95ea0430)

## Clases: 
Doctor: En la clase de doctor se encuentran las variables para poder dar de alta un nuevo doctor en el sistema (id, nombre y especialidad), debajo de los gets y sets se encuentra el método, este se encuentra conectado con su respectivo BufferedWriter, este método pide la información al usuario para y tras ser ingresados por usuario y escribe los datos en el archivo .csv.
Paciente: En la clase de doctor se encuentran las variables para poder dar de alta un nuevo paciente en el sistema (id, nombre), debajo de los gets y sets se encuentra el método, este se encuentra conectado con su respectivo BufferedWriter, este método pide la información al usuario para y tras ser ingresados por usuario y escribe los datos en el archivo .csv.
Cita: En la clase de doctor se encuentran las variables para poder agendar una cita en el sistema (id, fecha, hora, idpaciente, iddoctor y motivo), debajo de los gets y sets se encuentra el método, este se encuentra conectado con su respectivo BufferedWriter, este método pide la información al usuario para y tras ser ingresados por usuario y escribe los datos en el archivo .csv.
Administración: Esta es la clase principal, en esta se llaman los archivos .csv para poder guardar la información que registramos en su archivo .csv correspondiente, después se encuentran los BufferedWriter que conectan nuestros métodos con los archivos .csv, tras eso están las variables necesarias para el cómo las del usuario y contraseña, después esta un if else para iniciar sección si el usuario y la contraseña son correctos este dará acceso al programa, si esta mal pedirá al usuario que intente de nuevo, tras acceder al programa se presenta el menú con sus opciones a elegir, Dar de alta un doctor, paciente, agendar una cita o salir del programa, una ves seleccionada, se llamara el método de la opción seleccionada, los cuales como se menciono están en sus respectivas clases, para pedir los datos necesarios y guardarlos.

### Diagrama de clases:
![Diagrama sin título drawio (1)](https://github.com/MelanieGaladriel/Evidencia/assets/125153167/a4bd92ca-8e1e-45a0-9b25-670a3ade8774)

### Pseudocódigo
![Evidencia Avance 1 (1)](https://github.com/MelanieGaladriel/Evidencia/assets/125153167/1d499dee-b994-4ab0-a4d1-067af7c5cdd1)

