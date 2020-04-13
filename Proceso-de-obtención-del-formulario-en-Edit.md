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