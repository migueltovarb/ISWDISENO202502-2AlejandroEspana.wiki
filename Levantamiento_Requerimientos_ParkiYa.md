| **Código** | **Requisito Funcional** | **Descripción** |
|:--:|:--|:--|
| **RF01** | Autenticación y roles | El sistema debe permitir el inicio de sesión de usuarios mediante correo o teléfono, y autenticación con contraseña. Los administradores y operadores tendrán credenciales asignadas. |
| **RF02** | Gestión de roles de usuario | Debe existir una jerarquía de roles: Cliente, Operador, Administrador y Supervisor (solo lectura). |
| **RF03** | Consulta de disponibilidad | El usuario podrá consultar en tiempo real la disponibilidad de cupos de estacionamiento. |
| **RF04** | Reserva de cupos | El usuario podrá reservar un cupo de parqueadero seleccionando fecha, hora y duración. |
| **RF05** | Pago de reserva | El usuario podrá realizar el pago en línea (tarjeta o billetera digital) o en sitio. |
| **RF06** | Generación de código QR | Una vez confirmado el pago, el sistema generará un QR único por reserva, válido solo para un ingreso y una salida durante el periodo de la reserva. |
| **RF07** | Validación de QR en acceso | El operador o sistema de lector validará el QR para permitir ingreso/salida del vehículo. |
| **RF08** | Gestión de reservas | El usuario podrá consultar, modificar o cancelar su reserva, de acuerdo con las políticas establecidas. |
| **RF09** | Notificaciones automáticas | El sistema enviará confirmaciones, recordatorios (al menos 12 horas antes) y avisos de cancelación o cambio al usuario por correo, SMS o app. |
| **RF10** | Gestión administrativa | El administrador podrá configurar tarifas, horarios, usuarios y roles. |
| **RF11** | Reportes de facturación y ocupación | El sistema generará reportes detallados sobre ocupación (porcentaje, horarios pico, duración promedio) y facturación (fecha, número de reservas, monto cobrado, métodos de pago, impuestos). |
| **RF12** | Control de acceso tardío | El sistema permitirá ingreso hasta 15 min antes o 30 min después de la hora reservada; luego marcará la reserva como *No Show* sin reembolso salvo condiciones especiales. |
| **RF13** | Reprogramación o anulación por administrador | El administrador podrá reprogramar o anular reservas en casos excepcionales. |
