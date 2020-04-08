### 1. Establecer en una vista el botón/enlace que permite ir al listado.

**Ejemplo de botón para el caso de listar stays**

*ownerDetails.jsp*

```
<dt>
    <spring:url value="/owners/{ownerId}/pets/{petId}/stays" var="stayUrl">
        <spring:param name="ownerId" value="${owner.id}"/>
        <spring:param name="petId" value="${pet.id}"/>
    </spring:url>
    <a href="${fn:escapeXml(stayUrl)}">Stays</a>
</dt>
```

### 2. utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que realizará el listado de objetos. En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar. Los objetos se almacenarán en atributos que permitirán obtener los datos en la vista. Por último, se redirige a la vista del listado.

**Ejemplo del método para el caso de listar stays**

En este método podemos observar que se solicitan dos objetos de la BD, esto es debido a que se realizan "dos" listados. 
En primer lugar, se detallan las propiedades de la mascota. 
En segundo lugar, se enumeran las estancias de dicha mascota ordenadas por fecha de entrada (normalmente ).

*StayController.java*

```
@GetMapping(value = "/owners/*/pets/{petId}/stays")
public String initStayList(@PathVariable("petId") int petId, Map<String, Object> model) {
	Pet pet = this.petService.findPetById(petId);
	List<Stay> stays= pet.getStays().stream().sorted((a,b)-> a.getRegisterDate().compareTo(b.getRegisterDate())).collect(Collectors.toList());
	model.put("stays", stays);
	model.put("pet", pet);
	return "pets/staysList";
}
```

### 3. utilizar el servicio adecuado NombreEntidadService.java.

Esta clase contendrá el método que realizará el listado de objetos. En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar, y ordenar o restringir los datos que no queremos que se impriman.


**Ejemplo del método para el caso de listar stays**

*StayService.java*

```

```