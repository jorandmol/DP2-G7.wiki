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

### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que realizará el listado de objetos. En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar. Los objetos se almacenarán en atributos que permitirán obtener los datos en la vista. Por último, se redirige a la vista del listado.

**Ejemplo del método para el caso de listar stays**

En este método podemos observar que se solicitan dos objetos de la BD, esto es debido a que se realizan "dos" listados. 
En primer lugar, se detallan las propiedades de la mascota. 
En segundo lugar, se enumeran las estancias de dicha mascota ordenadas por fecha de entrada (se podría realizar en el servicio si queremos hacer la validación a los datos que solicitamos), en este caso se realiza en el controlador pues pedimos pet y reutilizamos un método ya creado para conseguir las estancias.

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

### 3. Utilizar el servicio adecuado NombreEntidadService.java.

Esta clase contendrá el método que realizará el listado de objetos. En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar, y ordenar o restringir los datos que no queremos que se impriman.


**Ejemplo del método para el caso de listar stays**

En este caso, como se está solicitando una pet por id, se llama al PetService.java.

*PetService.java*

```
@Transactional(readOnly = true)
public Pet findPetById(int id) throws DataAccessException {
	return petRepository.findById(id);
}
```

### 3. Utilizar el repositorio adecuado NombreEntidadRepository.java.

Esta clase contendrá el método que realizará el listado de objetos. Para consultar como crearlo correctamente accede a [Creación de repositorio](https://github.com/jorandmol/DP2-G7/wiki/Creaci%C3%B3n-de-repositorios).