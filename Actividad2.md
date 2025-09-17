## AgendaMedica
| Nombre     | RF-001: Registro y Autenticación |
|------------|----------------------------------|
| Resumen    | El sistema permitirá registrar y autenticar a pacientes, médicos y administradores. |
| Entradas   | Nombre completo, correo, contraseña, rol (Paciente/Médico/Administrador). |
| Resultados | El sistema guarda el usuario en la base de datos y permite acceso según su rol. |

| Nombre     | RF-002: Reserva de Consultas |
|------------|------------------------------|
| Resumen    | Los pacientes podrán reservar citas médicas seleccionando médico, especialidad, fecha y hora disponibles. |
| Entradas   | ID de paciente, especialidad, médico, fecha, hora. |
| Resultados | La cita queda registrada en el sistema con estado "reservada". |

| Nombre     | RF-003: Gestión de Agenda Médica |
|------------|-----------------------------------|
| Resumen    | Los médicos podrán administrar su agenda: definir horarios disponibles, confirmar o cancelar citas. |
| Entradas   | ID de médico, horarios disponibles, estado de las citas. |
| Resultados | La agenda se actualiza y se notifica a los pacientes sobre cambios en sus citas. |

| Nombre     | RF-004: Control Administrativo |
|------------|--------------------------------|
| Resumen    | Los administradores podrán gestionar usuarios, especialidades y reportes de uso del sistema. |
| Entradas   | Datos de usuarios, especialidades médicas, parámetros de reporte. |
| Resultados | Se actualiza la información del sistema y se generan reportes administrativos. |

| Nombre     | RF-005: Notificaciones |
|------------|------------------------|
| Resumen    | El sistema enviará notificaciones a pacientes y médicos sobre reservas, confirmaciones, cancelaciones o recordatorios de citas. |
| Entradas   | Evento de cita (reservada, confirmada, cancelada, recordatorio). |
| Resultados | Se envía notificación al actor correspondiente vía correo o sistema web. |


## Rappidos

| Nombre     | RF-001: Registro y Autenticación |
|------------|----------------------------------|
| Resumen    | La aplicación permitirá a usuarios, restaurantes y repartidores registrarse e iniciar sesión de manera segura. |
| Entradas   | Nombre, correo, teléfono, contraseña, rol (Usuario/Restaurante/Repartidor). |
| Resultados | El sistema guarda el usuario en la base de datos y asigna su rol correspondiente. |

| Nombre     | RF-002: Hacer Pedido |
|------------|----------------------|
| Resumen    | Los usuarios podrán navegar por los menús, seleccionar productos y generar un pedido. |
| Entradas   | Productos seleccionados, cantidades, dirección de entrega, método de pago. |
| Resultados | El pedido se registra en el sistema y queda en estado "pendiente". |

| Nombre     | RF-003: Gestión de Menú |
|------------|--------------------------|
| Resumen    | Los restaurantes podrán administrar su menú: agregar, modificar o eliminar productos disponibles. |
| Entradas   | Nombre de producto, descripción, precio, disponibilidad. |
| Resultados | El menú actualizado queda visible para los usuarios en la aplicación. |

| Nombre     | RF-004: Gestión de Pedidos |
|------------|----------------------------|
| Resumen    | Los restaurantes podrán aceptar o rechazar pedidos, así como actualizar su estado (preparando, listo, cancelado). |
| Entradas   | ID del pedido, estado del pedido. |
| Resultados | El usuario recibe notificaciones del estado de su pedido en tiempo real. |

| Nombre     | RF-005: Asignación y Entrega de Pedidos |
|------------|------------------------------------------|
| Resumen    | El sistema asignará pedidos a repartidores disponibles, quienes podrán aceptar/rechazar y registrar la entrega. |
| Entradas   | ID del pedido, ubicación del repartidor, confirmación de entrega. |
| Resultados | El pedido cambia de estado a "en camino" y luego a "entregado". |

| Nombre     | RF-006: Pagos en Línea |
|------------|------------------------|
| Resumen    | Los usuarios podrán pagar pedidos mediante tarjeta, billeteras digitales u otros métodos electrónicos. |
| Entradas   | Método de pago, datos de tarjeta o billetera, monto del pedido. |
| Resultados | El pago se procesa, se actualiza el estado del pedido y se registra en el sistema. |

| Nombre     | RF-007: Notificaciones |
|------------|------------------------|
| Resumen    | La aplicación enviará notificaciones a usuarios, restaurantes y repartidores sobre el estado de los pedidos. |
| Entradas   | Evento del pedido (aceptado, rechazado, en preparación, en camino, entregado). |
| Resultados | El sistema envía la notificación push en tiempo real al actor correspondiente. |

## Libros

| Nombre     | RF-001: Gestión de Usuarios |
|------------|-----------------------------|
| Resumen    | El sistema permitirá registrar alumnos, profesores y administradores, así como administrar sus roles dentro de la biblioteca. |
| Entradas   | Nombre completo, correo institucional, contraseña, rol (Alumno/Profesor/Admin), datos personales. |
| Resultados | El sistema guarda el nuevo usuario en la base de datos y asigna su rol correspondiente. |

| Nombre     | RF-002: Gestión de Catálogo |
|------------|-----------------------------|
| Resumen    | El sistema permitirá a los administradores de la biblioteca gestionar el catálogo de libros: altas, bajas, modificaciones y búsqueda. |
| Entradas   | ISBN, título, autor, año, editorial, disponibilidad. |
| Resultados | El catálogo se actualiza en la base de datos y está disponible para consultas de los usuarios. |

| Nombre     | RF-003: Gestión de Préstamos y Devoluciones |
|------------|---------------------------------------------|
| Resumen    | El sistema permitirá registrar préstamos y devoluciones de libros, controlar fechas de entrega y aplicar sanciones por retraso. |
| Entradas   | ID de usuario, ID de libro, fecha de préstamo, fecha de devolución. |
| Resultados | El préstamo queda registrado, el estado del libro se actualiza, y se generan sanciones en caso de retrasos. |

| Nombre     | RF-004: Generación de Reportes |
|------------|--------------------------------|
| Resumen    | El sistema permitirá generar reportes de préstamos activos, historial de usuarios y estadísticas de uso de la biblioteca. |
| Entradas   | Parámetros de consulta (rango de fechas, usuario, estado de préstamo). |
| Resultados | Se generan reportes en formato visual o descargable (PDF/Excel). |

| Nombre     | RF-005: Autenticación y Control de Acceso |
|------------|--------------------------------------------|
| Resumen    | El sistema permitirá el login seguro de usuarios, bibliotecarios y administradores. |
| Entradas   | Usuario (correo), contraseña. |
| Resultados | El sistema valida credenciales y permite el acceso según el rol del usuario. |
