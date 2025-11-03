
ID: EC01 | Calidad: Disponibilidad | Versión: 1.0
-- | -- | --
Fuente | Usuario o sistema externo |  
Estímulo | Intento de acceso en horario no laboral o durante mantenimiento |  
Artefacto | Servidor de aplicación |  
Ambiente | Operación normal o mantenimiento programado |  
Respuesta | Mostrar mensaje de mantenimiento y restaurar servicio automáticamente |  
Medida de Respuesta | 99.5% de disponibilidad mensual medida por monitoreo del sistema |  

ID: EC02 | Calidad: Seguridad | Versión: 1.0
-- | -- | --
Fuente | Usuario o atacante |  
Estímulo | Solicitud de autenticación o transacción |  
Artefacto | Módulo de autenticación / pasarela de pago |  
Ambiente | Operación normal |  
Respuesta | Encriptar credenciales y validar token antes de procesar solicitud |  
Medida de Respuesta | 100% de autenticaciones y transacciones deben realizarse bajo HTTPS y token válido |  

ID: EC03 | Calidad: Rendimiento | Versión: 1.0
-- | -- | --
Fuente | Usuario final |  
Estímulo | Consulta de disponibilidad o reserva |  
Artefacto | API de reservas |  
Ambiente | Operación normal con carga promedio |  
Respuesta | Procesar respuesta rápidamente y mostrar resultados |  
Medida de Respuesta | Tiempo de respuesta menor a 2 segundos en el 95% de las peticiones |  

ID: EC04 | Calidad: Usabilidad | Versión: 1.0
-- | -- | --
Fuente | Usuario final |  
Estímulo | Uso del sistema desde distintos dispositivos |  
Artefacto | Interfaz gráfica (UI) |  
Ambiente | Operación normal |  
Respuesta | Adaptar diseño y disposición de elementos a pantallas móviles y escritorio |  
Medida de Respuesta | Cumplir con diseño responsive y puntuación ≥ 80 en test de usabilidad |  

ID: EC05 | Calidad: Escalabilidad | Versión: 1.0
-- | -- | --
Fuente | Administrador / aumento de tráfico |  
Estímulo | Incremento de usuarios y parqueaderos activos |  
Artefacto | Servidor y base de datos |  
Ambiente | Alta concurrencia |  
Respuesta | Mantener rendimiento estable sin errores ni caídas |  
Medida de Respuesta | Soportar al menos 10x usuarios base sin degradar tiempo de respuesta más de 10% |  

ID: EC06 | Calidad: Confiabilidad | Versión: 1.0
-- | -- | --
Fuente | Fallo del sistema o interrupción eléctrica |  
Estímulo | Pérdida de conexión o reinicio inesperado |  
Artefacto | Módulo de base de datos / almacenamiento |  
Ambiente | Falla o reinicio |  
Respuesta | Recuperar información y reanudar operaciones sin pérdida de datos |  
Medida de Respuesta | Recuperación exitosa del 100% de las reservas registradas |  

ID: EC07 | Calidad: Notificaciones | Versión: 1.0
-- | -- | --
Fuente | Sistema |  
Estímulo | Evento de reserva, pago o cancelación |  
Artefacto | Módulo de notificaciones |  
Ambiente | Operación normal |  
Respuesta | Enviar mensaje automático por correo, SMS o app |  
Medida de Respuesta | 100% de eventos deben generar notificación enviada en menos de 1 minuto |  

ID: EC08 | Calidad: Trazabilidad | Versión: 1.0
-- | -- | --
Fuente | Usuario o sistema |  
Estímulo | Ejecución de operación o acceso |  
Artefacto | Módulo de logs |  
Ambiente | Operación normal |  
Respuesta | Registrar acción con timestamp, usuario y tipo de evento |  
Medida de Respuesta | 100% de las acciones críticas registradas y auditables |  

ID: EC09 | Calidad: Mantenibilidad | Versión: 1.0
-- | -- | --
Fuente | Desarrollador o equipo técnico |  
Estímulo | Solicitud de actualización o corrección |  
Artefacto | Código fuente y módulos |  
Ambiente | Mantenimiento o desarrollo |  
Respuesta | Aplicar cambios sin afectar módulos independientes |  
Medida de Respuesta | Cumplir con arquitectura modular y documentación actualizada por versión |  

ID: EC10 | Calidad: Compatibilidad | Versión: 1.0
-- | -- | --
Fuente | Sistema externo |  
Estímulo | Integración con pasarela de pago o lector QR |  
Artefacto | API de integración |  
Ambiente | Operación normal |  
Respuesta | Permitir comunicación y validación de datos entre sistemas |  
Medida de Respuesta | Pruebas de integración superadas en 100% de los casos planificados |  

