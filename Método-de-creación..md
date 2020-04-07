El método de creación de cualquier funcionalidad se realizará de la siguiente manera.

## **1. Proceso de obtención del formulario**

### 1. Establecer en una vista/menú el botón/enlace que permite la consulta.

**Ejemplo de botón para el caso de añadir Appointment**

*ownerDetails.jsp*
```
<tr>
    <td>
        <spring:url value="/owners/{ownerId}/pets/{petId}/appointments/new" var="appointmentUrl">
            <spring:param name="ownerId" value="${owner.id}"/>
            <spring:param name="petId" value="${pet.id}"/>
        </spring:url>
        <a href="${fn:escapeXml(appointmentUrl)}" class="btn btn-default">Add Appointment</a>
    </td>
</tr>
```

### 2. Crear o utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá un método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Opciones:

1. Validar el usuario. Tras esto crear el objeto vacío, añadir los atributos que queremos que se muestren en la vista y por último redirigir a la vista.

2. (Menos recomendable) Al realizarse una petición que se ejecute el método de inicialización (loadObject). Tras esto, que el método que recoge la petición valide el usuario y por último redirigir a la vista.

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

**Ejemplo de método que recoge la petición get para el caso de añadir Appointment**

*AppointmentController.java*

```
@GetMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/new")
public String initNewAppointmentForm(@PathVariable("ownerId") final int ownerId,
	@PathVariable("petId") final int petId, ModelMap model) {

	if (this.securityAccessRequestAppointment(ownerId, petId)) {
		Owner owner = this.ownerService.findOwnerById(ownerId);
		Pet pet = this.petService.findPetById(petId);
			
		Appointment appointment = new Appointment();
		appointment.setOwner(owner);
		appointment.setPet(pet);
			
		model.addAttribute("appointment", appointment);
		model.put("appointmentPet", appointment.getPet());
			
		return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
	} else {
		return "redirect:/oups";
	}
}
```

## **2. Proceso de inserción del objeto en el repositorio.**


