El método de creación de cualquier funcionalidad se realizará de la siguiente manera.

1. Establecer en una vista/menú el botón/enlace que permite la consulta.

**Ejemplo para el caso de añadir Appointment**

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