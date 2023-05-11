### Diagrama de flujo:
![Diagrama sin título (1)](https://github.com/MelanieGaladriel/Evidencia/assets/125153167/967163d0-6b29-407d-9bf3-8d9f95ea0430)

## Clases: 
Doctor: En la clase de doctor se encuentran las variables para poder dar de alta un nuevo doctor en el sistema (id, nombre y especialidad).
Paciente: En la clase de doctor se encuentran las variables para poder dar de alta un nuevo paciente en el sistema (id, nombre).
Cita: En la clase de doctor se encuentran las variables para poder agendar una cita en el sistema (id, fecha, hora, idpaciente, iddoctor y motivo).
Administración: Esta es la clase principal, en esta se llaman los archivos .csv para poder guardar la información que registramos en su archivo .csv correspondiente, después se encuentran los BufferedWriter que conectan nuestros métodos con los archivos .csv, tras eso están las variables necesarias para el cómo las del usuario y contraseña, después esta un if else para iniciar sección si el usuario y la contraseña son correctos este dará acceso al programa, si esta mal pedirá al usuario que intente de nuevo, tras acceder al programa se presenta el menú con sus opciones a elegir, Dar de alta un doctor, paciente, agendar una cita o salir del programa, los metodos que se encuentran abajo  son para la alta de nuevo paciente, doctor o cita, estos estan conectados con nuestros BufferedWriter , estos iden la información para nuestros objetos (doctor, paciente cita), crea el objeto doctor con los datos ingresados por usuario y escribe los datos en el archivo .csv y la opción de salida da fin al programa.

# Guias: 
El archivo .JAR no es para poder derscargarse el archivo y que este pude ser editado y  usado en otros escritorios, no es necesario una configuración para el uso de este, sin embargo si se puede cambiar el usuario y la contraseña si se desea.


### Diagrama de clases:
![Diagrama sin título (2)](https://github.com/MelanieGaladriel/Evidencia/assets/125153167/823f1794-f0b9-4ae5-b2ab-f05ad4f74809)

### Enlace para descargar archivo .JAR:

https://utmedu-my.sharepoint.com/:u:/g/personal/al02963722_tecmilenio_mx/Efg6IYfzM_ZMshsL1wx-sQ0BaFQ1FQnj2xdukpIYmokpBQ?e=efjz5u
