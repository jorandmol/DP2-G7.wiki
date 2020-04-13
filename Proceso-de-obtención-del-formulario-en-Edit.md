### 1. Establecer en una vista/menú el botón/enlace que permite la consulta.

**Ejemplo de botón para el caso de editar Appointment**

*ownerDetails.jsp*

```
<td>
    <spring:url value="/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/edit" var="editAppointmentUrl">
        <spring:param name="ownerId" value="${owner.id}"/>
        <spring:param name="petId" value="${pet.id}"/>
        <spring:param name="appointmentId" value="${appointment.id}"/>
    </spring:url>
    <a href="${fn:escapeXml(editAppointmentUrl)}">Edit</a>
</td>
```
### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Pasos:

1. Validar el usuario. Para ello:

    1. Se hace uso del método externo que evalúa si es un owner, si el owner que edita la cita es el logueado y si el 
       animal para el que se edita la cita es propiedad del owner.

    2. Se comprueba si el appointment que se quiere editar es del owner que intenta editarla. 

2. Se añaden los atributos que queremos que se muestren en la vista y por último se redirige a la vista.

**Ejemplo de método externo para restringir el acceso a usuarios para el caso de añadir Appointment**

Se puede observar que se comprueba que: únicamente puede ser creada por un owner, el owner para el que se está creando la cita es el logueado y el animal que necesita la cita es propiedad del owner que la crea.

*AppointmentController.java*

```
private Boolean securityAccessRequestAppointment(Integer ownerId, Integer petId) {

	Boolean res = false;
	String authority = SecurityContextHolder.getContext().getAuthentication().getAuthorities().stream()
			.collect(Collectors.toList()).get(0).toString();
	String username = SecurityContextHolder.getContext().getAuthentication().getName();

	Owner owner = this.ownerService.findOwnerById(ownerId);
	Pet pet = this.petService.findPetById(petId);
	Boolean isHisPet = owner.getPets().contains(pet);

	if (authority.equals("owner") && username.equals(owner.getUser().getUsername()) && isHisPet) {
		res = true;
	}
	return res;
}
```

**Ejemplo de método que recoge la petición get para el caso de editar Appointment**

*AppointmentController.java*

```
@GetMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/edit")
public String initAppointmentEditForm(@PathVariable("appointmentId") final int appointmentId,
	@PathVariable("petId") final int petId, @PathVariable("ownerId") final int ownerId, final ModelMap model) {

	Appointment appointment = this.appointmentService.getAppointmentById(appointmentId);
	Boolean isYourAppointment = appointment.getOwner().getId().equals(ownerId);

	if (this.securityAccessRequestAppointment(ownerId, petId) && isYourAppointment) {
		model.put("appointmentPet", appointment.getPet());
		model.addAttribute("appointment", appointment);
		model.put("edit", true);
		return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
	} else {
		return "redirect:/oups";
	}
}
```
