## Gestión de Usuarios

1. El sistema debe permitir el registro de pacientes con datos como nombre, correo, teléfono, fecha de nacimiento y contraseña.

2. El sistema debe permitir el inicio de sesión de los pacientes y doctores mediante autenticación con usuario y contraseña.

3. El sistema debe permitir que los administradores gestionen la creación y eliminación de cuentas de médicos.

4. El sistema debe permitir que los pacientes actualicen su información personal (correo, teléfono, dirección).

5. El sistema debe detectar cuentas duplicadas (por correo o teléfono) y evitar registros repetidos.

---

## Gestión de Citas Médicas

6. Los pacientes deben poder agendar una cita con un médico según su disponibilidad.

7. El sistema debe permitir a los médicos ver la lista de citas programadas en su agenda.

8. El sistema debe permitir a los administradores modificar la disponibilidad de los médicos, lo que puede afectar citas agendadas.

9. El sistema debe registrar el historial de citas de cada paciente.

10. Si un paciente cancela repetidamente sus citas, el sistema debe alertar a los administradores.

---

## Administración y Seguridad

11. La API debe implementar autenticación y autorización para restringir accesos según roles (paciente, médico, administrador).

12. Los datos sensibles deben manejarse con encriptación (como contraseñas y datos personales).

13. La API debe registrar logs de actividad para auditar cambios en citas y perfiles.

14. Los administradores pueden generar reportes de citas programadas, canceladas y atendidas.

