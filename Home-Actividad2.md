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
