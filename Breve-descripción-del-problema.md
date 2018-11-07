Se requiere disminuir la cantidad de vehículos en el campus universitario como solución para la cantidad de espacios en el parqueo. Para esto ha iniciado un proyecto que consiste en una aplicación mobile para poner práctica el Carpooling. 
Esta aplicación debe permitir que los estudiantes que cuentan con vehículo para llegar a la universidad indiquen con cuantos espacios disponibles cuentan y que los alumnos que requieren transporte registren su requerimiento.

Primero se debe elaborar un prototipo compuesto por los siguientes elementos y sus respectivas características:

###  ➔ StudentApp: Aplicación mobile para uso de los estudiantes sin vehículo.
* Registrarse en el sistema
* Habilitar opción de carpooling
* Mostrar el desplazamiento del conductor asignado
* Calificar a los choferes
* Visualizar calificación promedio
* Visualizar relaciones de amistad con choferes


###  ➔ DriverApp: Aplicación mobile que usan los estudiantes que tienen vehículos.
* Registrarse en el sistema
* Agregar amigos
* Mostrar la ruta del viaje para el conductor
* Viaje sin desvíos (El sistema busca en la ruta de viaje los estudiantes que pueda pasar recogiendo sin alterar la ruta previamente establecida)
* Viaje de amigos (El estudiante debe seleccionar los amigos que desea pasar recogiendo)
* Calcular tiempo estimado de llegada (ETA)
* Calificar a los estudiantes
* Visualizar calificación promedio que ha recibido de otros estudiantes
* Visualizar relaciones de amistad con estudiantes


###  ➔ CarpoolingServer (REST API): Encargado de gestionar toda la lógica del sistema.
* Gestionar el mapa del prototipo
* Gestionar los usuarios
* Gestionar rutas
* Top 5 (Debe mostrar los 5 estudiantes con vehículos con más viajes realizados)

Toda la lógica del sistema debe ser realizada por CarpoolingServer, mientras que StudentApp y DriverApp
solamente se usan como interfaz de despliegue de información y ejecución de acciones.