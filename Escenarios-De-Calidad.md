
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

