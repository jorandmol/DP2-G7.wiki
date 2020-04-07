El método de creación de cualquier funcionalidad se realizará de la siguiente manera.

## **1. Proceso de obtención del formulario**

![obtencion](https://user-images.githubusercontent.com/44238816/78689539-bc9e4b80-78f6-11ea-9103-3c267a770164.jpeg)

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

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Opciones:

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

### 3. Crear la vista del formulario createOrUpdateObjetoForm.jsp.

**Ejemplo de vista para el caso de añadir Appointment**

*createOrUpdateAppointmentForm.jsp*

```
<petclinic:layout pageName="owners">
    <jsp:attribute name="customScript">
        <script>
            $(function () {
                $("#appointmentDate").datepicker({dateFormat: 'yy/mm/dd'});
            });
        </script>
    </jsp:attribute>
    <jsp:body>
        <h2><c:if test="${!edit}">New </c:if>Appointment</h2>
                       
	<b>Pet</b>
        <table class="table table-striped">
            <thead>
            <tr>
                <th>Name</th>
                <th>Birth Date</th>
                <th>Type</th>
                <th>Owner</th>
            </tr>
            </thead>
            <tr>
                <td><c:out value="${appointmentPet.name}"/></td>
                <td><petclinic:localDate date="${appointmentPet.birthDate}" pattern="yyyy/MM/dd"/></td>
                <td><c:out value="${appointmentPet.type.name}"/></td>
                <td><c:out value="${appointmentPet.owner.firstName} ${appointmentPet.owner.lastName}"/></td>
            </tr>
        </table>

        <form:form modelAttribute="appointment" class="form-horizontal">
            <input type="hidden" id="petIdOld" name="petIdOld" value="${appointmentPet.id}">
            <input type="hidden" id="ownerIdOld" name="ownerIdOld" value="${appointmentPet.owner.id}">
            <div class="form-group has-feedback">
                <c:choose>
                    <c:when test="${!edit}">
                        <petclinic:inputField label="Date" name="appointmentDate"/>
                        <petclinic:inputField label="Description" name="description"/>
                        <div class="form-group">
                            <label class="col-sm-2 control-label">Vet</label>
                            <div class="col-sm-10">
                                <select name="vet" class="form-control">
                                    <c:forEach items="${vets}" var="vet">
                                        <option value="${vet.id}">${vet.firstName}&nbsp;${vet.lastName}</option>
                                    </c:forEach>
                                </select>
                                <c:out value="${vetError}" />
                            </div>
                        </div>
                    </c:when>
                    <c:otherwise>
                        
                    <!--FORMULARIO EDICIÓN SI EXISTE DICHA FUNCIONALIDAD-->

                    </c:otherwise>
                </c:choose>
            </div>

          <!--BOTÓN PARA AÑADIR APPOINTMENT -->

        </form:form>
    </jsp:body>

</petclinic:layout>

```

## **2. Proceso de inserción del objeto en el repositorio.**

![inserccion](https://user-images.githubusercontent.com/44238816/78708986-3e9c6d80-7913-11ea-8923-ad9a935cd667.jpeg)

### 1. Establecer en una vista del formulario el botón que permite la inserción.

**Ejemplo de botón para el caso de añadir Appointment**

*createOrUpdateAppointmentForm.jsp*

```
<div class="form-group">
   <div class="col-sm-offset-2 col-sm-10">
         <button class="btn btn-default" type="submit">
         <c:choose>
         <c:when test="${!edit}">New</c:when>
         <c:otherwise><!--BOTÓN PARA EDITAR--></c:otherwise>
         </c:choose> Appointment</button>
    </div>
</div>
```

### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Pasos:

1. Construir el validador de la entidad si fuera necesario. 

En el validador se comprobarán las restricciones que contengan los atributos de la entidad. Por ejemplo que x atributo no sea vacío. 

**Ejemplo de validador para el caso de añadir Appointment**

*AppointmentContoller.java*

```
@InitBinder("appointment")
public void initPetBinder(WebDataBinder dataBinder) {
	dataBinder.setValidator(new AppointmentValidator());
}
```

*AppointmentValidator.java*

```
public class AppointmentValidator implements Validator {

	public void validate(Object obj, Errors errors) {
		Appointment appointment = (Appointment) obj;
		
		if (appointment.getAppointmentDate() == null) {
			errors.rejectValue("appointmentDate", "required", "required");
		}
		
		if(appointment.getAppointmentDate()!= null && appointment.getAppointmentDate().isBefore(LocalDate.now())) {
			errors.rejectValue("appointmentDate", "Register date must be equal of after now", "Register date must be equal of after now");
		}
		
		if (appointment.getDescription().isEmpty() || appointment.getDescription() == null) {
			errors.rejectValue("description", "empty", "cannot be empty");
		}
			
	}

	public boolean supports(Class<?> clazz) {
		return Appointment.class.isAssignableFrom(clazz);
	}
}
```
2. Construir el método de creación de appointment.

En primer lugar, se comprobará que el usuario tiene permisos para solicitar una nueva cita. En el caso en el que el usuario tenga acceso:

 1. Se comprobará si los atributos de la entidad tienen errores (pudiera ser por los '@' o por el 'validator'), y si los tiene, implicaría el retorno a la vista del formulario con los errores.

 2. Se intentará guardar el objeto en la BD. Si hubiera una restricción orientada a datos (cualquiera que implique llamar al servicio) el servicio se encargaría de lanzar la excepción, la cual, se recogería en el controlador e implicaría el retorno a la vista del formulario con los errores.

**Ejemplo de método que recoge la petición post para el caso de añadir Appointment**

En este método se hace uso de un try/catch, esto es debido a que existe una restricción a nivel de datos (siguiente método).

*AppointmentController.java*

```
@PostMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/new")
public String processNewAppointmentForm(@Valid Appointment appointment, final BindingResult result,
		@PathVariable("ownerId") int ownerId, @PathVariable("petId") int petId,
		@RequestParam("ownerIdOld") Integer ownerIdOld, @RequestParam("petIdOld") Integer petIdOld,
		@ModelAttribute("vet") final Integer vetId, final ModelMap model) {

	if (this.securityAccessRequestAppointment(ownerIdOld, petIdOld) && petIdOld.equals(petId) && ownerIdOld.equals(ownerId)) {
		model.put("appointmentPet", appointment.getPet());
			
		Owner owner = this.ownerService.findOwnerById(ownerIdOld);
		Pet pet = this.petService.findPetById(petIdOld);
		appointment.setPet(pet);
		appointment.setOwner(owner);

                //1-
		if (result.hasErrors()) {
			model.addAttribute("appointment", appointment);
			return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;

		} else {

                        //2-
			try {
				this.appointmentService.saveAppointment(appointment, vetId);
			} catch (VeterinarianNotAvailableException e) {
				model.put("vetError", "Este veterinario ya tiene el máximo de citas para ese día");
				return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
			}
			return "redirect:/owners/{ownerId}";
		}

	} else {
		return "redirect:/oups";
	}
}
```

**Ejemplo del servicio para el caso de añadir Appointment**

En este método se puede observar una validación a nivel de datos. Restricción: "Un veterinario no puede tener más de 4 citas asignadas en un día". Como podemos visualizar, es necesario una consulta a la BD (llamada al servicio).

*AppointmentService.java*

```
@Transactional
public void saveAppointment(final Appointment appointment, Integer vetId) throws VeterinarianNotAvailableException {
	if (countAppointmentsByVetAndDay(vetId, appointment.getAppointmentDate()) > 3) {
	    throw new VeterinarianNotAvailableException();
        } else {
            Vet vet = this.vetRepository.findById(vetId).get();
            LocalDate requestDate = LocalDate.now();
            appointment.setVet(vet);
            appointment.setAppointmentRequestDate(requestDate);
            this.appointmentRepository.save(appointment);
        }
}
```

*AppointmentService.java*

```
@Transactional
public int countAppointmentsByVetAndDay(int vetId, LocalDate date) {
    return this.appointmentRepository.countAppointmentsByVetAndDay(vetId, date);
}
```

