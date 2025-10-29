## Requerimientos Funcionales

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


## Requerimientos No Funcionales

| **Código** | **Requisito No Funcional** | **Descripción** |
|:--:|:--|:--|
| **RNF01** | Disponibilidad | El sistema debe estar disponible 24/7, excepto durante mantenimientos programados. |
| **RNF02** | Seguridad | Las transacciones y autenticaciones deben realizarse bajo protocolos HTTPS y tokenización de credenciales. |
| **RNF03** | Rendimiento | La consulta de disponibilidad y confirmación de reservas debe ejecutarse en menos de 2 segundos. |
| **RNF04** | Usabilidad | La interfaz debe ser intuitiva y adaptable a dispositivos móviles (responsive design). |
| **RNF05** | Escalabilidad | El sistema debe permitir la integración de múltiples parqueaderos y usuarios concurrentes sin pérdida de rendimiento. |
| **RNF06** | Confiabilidad | Los datos de reservas y pagos deben guardarse de forma segura y recuperable ante fallos del sistema. |
| **RNF07** | Notificaciones | Los correos, SMS o alertas deben enviarse automáticamente después de cada evento importante (reserva, pago, cancelación, recordatorio). |
| **RNF08** | Trazabilidad | Todas las acciones deben quedar registradas (logs de operaciones y accesos). |
| **RNF09** | Mantenibilidad | El código debe seguir principios de modularidad y buenas prácticas para facilitar futuras actualizaciones. |
| **RNF10** | Compatibilidad | El sistema debe poder integrarse con pasarelas de pago externas y sistemas de lectura QR estándar. |
