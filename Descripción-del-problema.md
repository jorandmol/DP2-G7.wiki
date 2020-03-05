## Descripción de la aplicación

El sistema de información web consiste en una aplicación para gestionar una clínica veterinaria. Entre sus principales funcionalidades destacan la gestión de citas para consulta, los historiales de tratamientos para las mascotas, el control de estancias en el servicio de guardería y la facturación de los servicios prestados.

Por lo general, el sistema cuenta con diferentes tipos de usuarios, como veterinarios, auxiliares de clínica (administradores del sistema) y clientes.

## Entidades

- **Cita:** Reserva online realizada por el cliente para su mascota en el periodo de disponibilidad del veterinario para acordar una visita a la clínica en una fecha determinada.
- **Tratamiento:** Medio que se emplea para curar a una mascota, el cual comprende un grupo de medicamentos y una descripción de su modo de aplicación.
- **Medicamento:** Sustancia que sirve para curar o prevenir una enfermedad, para reducir sus efectos o para aliviar un dolor físico.
- **Estancia:** Periodo de tiempo que la mascota de un cliente permanece en el hotel de PetClinic.
- **Factura:** Informe en la que se detallan los servicios recibidos y su importe, y que se entrega al cliente para que la pague.
- **Banner:** Espacio publicitario, situado en la página principal de la web en la que se presentarán anuncios en línea. 
- **Prueba:** Procedimiento llevado a cabo a una mascota por parte del veterinario en una visita para realizar un diagnóstico. 
- **Auxiliar:** Se encarga de la gestión y administración de la clínica. Cumple el rol de administrador dentro de la aplicación.

## Historias de usuario

**1. Concertar una cita**
|Como cliente quiero solicitar citas para mi mascota en un determinado día y hora para acudir a una consulta veterinaria.|
|-|
|+ El cliente selecciona una fecha disponible y dentro del horario de la clínica y él/ella acude a la clínica con su mascota para ser atendido dicho día, a la hora determinada.|
|- El cliente selecciona un día y una hora fuera del horario de visitas, por lo que no puede ser recibido por un veterinario en esa fecha.|
|- El cliente selecciona un día y una hora en la que todos los veterinarios están ocupados, por lo que no podrá realizar la visita en la fecha introducida.|

**2. Cancelar una cita**
|Como cliente quiero poder cancelar citas, hasta dos días antes de la fecha de la visita, que se hayan concertado para mi mascota en un determinado día y hora para no asistir a ellas porque haya surgido un impedimento o ya no sea necesaria.|
|-|
|+ El cliente, antes de los dos días anteriores a la fecha, cancela la cita, por lo que hace saber a la clínica que no va a acudir a la clínica y libera la consulta para otro usuario.|
|- El cliente cancela la cita un día antes de que tenga lugar la visita, por lo que debe pagar la factura correspondiente al precio base de la visita al veterinario.|

**3. Cambiar la fecha de una cita**
|Como cliente quiero poder cambiar las fechas de mis citas concertadas, hasta dos días antes de la fecha de la visita, para reaccionar a cualquier imprevisto.|
|-|
|+ El cliente, antes de los dos días anteriores a la fecha, cambia el día y la hora de la cita (siempre y cuando esté disponible), por lo que hace saber a la clínica que va a acudir a la clínica en otra fecha.|
|- El cliente trata de adelantar o atrasar la fecha de la cita a un momento no disponible, por lo que no puede cambiar la fecha y debe acudir el día que determino anteriormente.|
|- El cliente trata de atrasar la fecha de la cita cuando quedan menos de dos días para la visita, por lo que no puede modificar la fecha y debe de asistir el día y hora anteriormente determinados.|

**4. Listar los tratamientos de mi mascota**
|Como cliente quiero poder visualizar una lista ordenada por fecha de prescripción de los tratamientos médicos de mi mascota y sus respectivos medicamentos en un periodo de un año para llevar un control sobre estos y tener conocimiento del historial clínico de mi mascota.|
|-|
|+ El cliente visita la información relativa a su mascota y obtiene un listado ordenado por fechas (de la más reciente a la más antigua) de los tratamientos prescritos a su mascota, incluyendo el listado de los medicamentos.|
|- El cliente visita la información relativa a su mascota y busca los tratamientos prescritos en un año en el que la mascota no estaba registrada, por lo que no visualiza el listado.|

**5. Añadir facturas de estancias y visitas**
|Como auxiliar de clínica quiero añadir una factura al registrar una visita o una estancia, en la que el importe dependa de un precio base por tipo de mascota, de las pruebas realizadas (en el caso de las visitas) y del número de días que permanece en la clínica (para las estancias) para que los clientes puedan conocer el precio de la visita.|
|-|
|+ El veterinario registra una visita sin pruebas realizadas y el auxiliar crea una factura de la misma con importe igual al precio base por tipo de mascota.|
|+ El veterinario registra una visita con pruebas realizadas y el auxiliar crea una factura de la misma con importe igual al precio base por tipo de mascota más las pruebas realizadas.|
|+ El auxiliar registra una estancia de 5 días y crea una factura de la misma con importe igual al precio base por tipo de mascota más el coste de esos 5 días.|
|- El auxiliar no registra el tipo de mascota de la visita o de la estancia por lo que no se genera ninguna factura de esta.|

**6. Añadir pruebas médicas al sistema**
|Como auxiliar de clínica quiero registrar pruebas médicas para que puedan ser asignadas a la visita de una mascota.|
|-|
|+ El auxiliar de clínica intenta registrar una prueba con todos los campos rellenos y el sistema permite el registro.|
|- El auxiliar de clínica intenta registrar una prueba médica sin especificar el coste y el sistema no permite el registro.|

**7. Añadir tratamientos médicos a una mascota**
|Como veterinario quiero añadir tratamientos médicos a una mascota para curar sus dolencias o problemas de salud.|
|-|
|+ El veterinario intenta añadir un tratamiento médico con todos los campos rellenos y el sistema permite el registro.|
|- El veterinario intenta añadir un tratamiento médico sin asignar ningún medicamento y el sistema no permite el registro.|

**8. Añadir medicamentos al sistema**
|Como auxiliar de clínica quiero registrar medicamentos en el sistema para que puedan asignarse a los distintos tratamientos que se apliquen.|
|-|
|+ El auxiliar de clínica intenta registrar un medicamento con todos los campos rellenos y el sistema permite el registro.|
|- El auxiliar de clínica intenta registrar un medicamento sin especificar el coste y el sistema no permite el registro.|
|- El auxiliar de clínica intenta registrar un medicamento asignando cantidad igual a cero y el sistema no permite el registro.|

**9. Historial de visitas de mascota**
|Como veterinario quiero obtener el historial de visitas, pruebas realizadas, tratamientos y medicinas que se han aplicado a una mascota durante el último año y poder filtrar por periodo de tiempo.|
|-|
|+ El veterinario accede al historial de una mascota sin filtrar y obtiene la información relacionada con las visitas del último año.|
|+ El veterinario accede al historial de una mascota y filtra por un periodo de fechas pasado y obtiene la información relacionada con las visitas realizadas dentro de ese periodo.|
|- El veterinario accede al historial de una mascota y filtra por un periodo de fechas futura y no obtiene información alguna.|

**10. Solicitud de estancias de guardería**
|Como cliente quiero solicitar estancias de guardería para mi mascota durante un periodo de tiempo para que sea atendida.|
|-|
|+ El cliente solicita un periodo de tiempo futuro y disponible y es aceptada la petición de guardería.|
|- El cliente solicita un periodo de tiempo futuro, pero no disponible, y el sistema rechaza la petición de guardería.|
|- El cliente solicita un periodo de tiempo pasado y el sistema rechaza la petición de guardería.|

**11. Edición de solicitud de estancias de guardería**
|Como cliente quiero poder modificar las estancias de guardería de mi mascota para que pueda darlas por finalizadas antes de lo previsto o ampliarlas.|
|-|
|+ El cliente edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro y disponible y aceptan los cambios.|
|- El cliente edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro, pero no disponible, y el sistema rechaza los cambios.|
|- El cliente edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo pasado y el sistema rechaza los cambios.|

**12. Cancelación de solicitud de estancias de guardería**
|Como cliente quiero poder cancelar las estancias de guardería de mi mascota hasta un máximo de dos días antes para notificar que no quiero realizar las reservas.|
|-|
|+ El cliente cancela una solicitud antes de los dos días y el sistema lo permite y elimina la reserva.|
|- El cliente rechaza una solicitud justo dos días antes y el sistema rechaza la cancelación.|
|- El cliente rechaza una solicitud un día antes y el sistema rechaza la cancelación.|

**13. Datos estadísticos de estancias**
|Como auxiliar de clínica quiero obtener datos estadísticos de ocupación de la guardería de mascotas por mes para poder gestionar la disponibilidad de plazas de asistencia.|
|-|
|+ El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas y el sistema muestra los datos para el mes actual.|
|+ El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas para un mes anterior y el sistema muestra los datos del mes solicitado.|
|- El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas para un mes futuro y no obtiene dato alguno.|

**14. Confirmar o cancelar una estancia**
|Como auxiliar de clínica quiero poder confirmar o cancelar una solicitud de estancia de mascota realizada por el cliente para mantener un control de las mascotas que permanecen en las instalaciones.|
|-|
|+ El cliente registra una petición de estancia en la clínica para su mascota y el auxiliar confirma la estancia.|
|+ El cliente registra una petición de estancia en la clínica para su mascota y el auxiliar rechaza la estancia.|
|- El auxiliar de clínica no cambia el estado de la estancia por lo que se mantiene pendiente.|

**15. Registro nuevo tipo mascota**
|Como auxiliar de clínica quiero registrar nuevos tipos de mascotas en el sistema para que el sistema pueda almacenar un mayor número de especies animales.|
|-|
|+ El auxiliar de clínica registra un nuevo tipo de mascota no repetido ni en blanco y el sistema lo añade al listado de tipos de mascotas disponibles.|
|- El auxiliar de clínica registra un nuevo tipo de mascota en blanco y el sistema rechaza la petición.|
|- El auxiliar de clínica registra un nuevo tipo de mascota duplicado y el sistema rechaza la petición.|

**16. Editar estado factura**
|Como auxiliar de clínica quiero cambiar el estado de una factura para gestionar la contabilidad de los pagos.|
|-|
|+ El auxiliar de clínica edita el estado de una factura no pagada y el sistema registra el cambio.|
|- El auxiliar de clínica edita el estado de una factura pagada y el sistema rechaza el cambio.|

 
**17. Añadir banners publicitarios**
|Como auxiliar de clínica quiero poder añadir banners publicitarios en la página principal del sistema para obtener mayores beneficios.|
|-|
|+ El auxiliar de clínica intenta añadir un banner publicitario insertando todos los campos necesarios y el banner se añade correctamente.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la imagen y el sistema no se lo permite.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la empresa con la que se colabora y el sistema no se lo permite.|

**18. Eliminar banners publicitarios**
|Como auxiliar de clínica quiero poder eliminar banners publicitarios del sistema para finalizar la colaboración con una empresa.|
|-|
|+ El auxiliar de clínica solicita eliminar un banner publicitario y el banner se elimina correctamente.|
|- El auxiliar de clínica trata de eliminar un banner que no ha expirado (la fecha de fin de colaboración es posterior a la actual), por lo que no puede borrarlo.|

**19. Historial de facturación de mascotas**
|Como cliente quiero poder ver el historial de facturación de cada una de mis mascotas y tener la opción de filtrarlo por año para poder llevar un control exhaustivo de los pagos realizados.|
|-|
|+ El cliente solicita visualizar el historial de facturación de una de sus mascotas sin filtrado y obtiene todas las facturas asociadas a esa mascota.|
|+ El cliente solicita visualizar el historial de facturación de una de sus mascotas filtrando por un año concreto y obtiene todas las facturas asociadas a esa mascota durante ese año.|
|- El cliente solicita visualizar el historial de facturación de una de sus mascotas filtrando por un año en el que la mascota no estaba registrada y obtiene un historial vacío.|

**20. Historial de facturación de clientes**
|Como auxiliar de clínica quiero poder ver un historial de las facturas de los clientes y tener la opción de filtrarlo por año y/o cliente para conocer los datos económicos de la clínica.|
|-|
|+ El auxiliar de clínica solicita visualizar el historial de facturas de un cliente concreto y obtiene un historial con todas las facturas asociadas a dicho cliente hasta la fecha actual.|
|+ El auxiliar de clínica solicita visualizar el historial de facturas durante un año concreto y obtiene un historial con todas las facturas registradas durante ese año.|
|+ El auxiliar de clínica solicita visualizar el historial de facturas de un cliente determinado durante un año concreto y obtiene un historial con todas las facturas asociadas a dicho cliente registradas durante ese año.|
|- El auxiliar de clínica solicita visualizar el historial de facturas de un cliente determinado filtrando por un año en el que el cliente no estaba registrado y obtiene un historial vacío.|

**21. Añadir nuevo veterinario**
|Como auxiliar de clínica quiero poder añadir un nuevo veterinario en el sistema para poder ampliar la plantilla de trabajadores en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta añadir un nuevo veterinario insertando todos los campos necesarios y el veterinario se añade correctamente.|
|+ El auxiliar de clínica intenta añadir un nuevo veterinario insertando todos los campos necesarios menos la especialización y el veterinario se añade correctamente.|
|- El auxiliar de clínica intenta añadir un nuevo veterinario dejando algún campo vacío sin contar la especialización y el sistema rechaza la creación.|

**22. Editar veterinario**
|Como auxiliar de clínica quiero poder editar un veterinario en el sistema para poder cambiar su especialización en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta cambiar la especialización de un veterinario y el sistema cambia la especialización.|
|- El auxiliar de clínica intenta cambiar la especialización de un veterinario que ya posea una por otra vacía y el sistema rechaza el cambio.|

