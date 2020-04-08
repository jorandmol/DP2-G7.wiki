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

Esta clase contendrá el método que realizará el listado de objetos.

