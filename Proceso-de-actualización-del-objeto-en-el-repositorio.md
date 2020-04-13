### 1. Establecer en una vista del formulario el botón que permite la actualización.

**Ejemplo de botón para el caso de actualizar Appointment**

*createOrUpdateAppointmentForm.jsp*

```
<div class="form-group">
    <div class="col-sm-offset-2 col-sm-10">
        <button class="btn btn-default" type="submit">
            <c:choose>
            <c:when test="${!edit}">New</c:when>
            <c:otherwise>Update</c:otherwise>
            </c:choose>Appointment</button>
    </div>
</div>
```