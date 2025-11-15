# PakiYa: Sistema de Gestión de Reservas de Parqueaderos

## Visión General del Proyecto

PakiYa es una solución integral diseñada para modernizar y optimizar la gestión de estacionamientos (parqueaderos) mediante la digitalización del proceso de reserva, pago y control de acceso.

El sistema se enfoca en ofrecer una experiencia fluida al usuario final (Cliente) a través de canales digitales, mientras provee herramientas robustas de administración y monitoreo para los operadores del parqueadero.

## Objetivos Principales

### Digitalizar la Reserva: Permitir a los clientes consultar la disponibilidad de espacio y realizar reservas de manera anticipada a través de una aplicación móvil o web.

###Agilizar el Acceso: Implementar un sistema de control de acceso rápido y seguro basado en Códigos QR.

###Integración de Pagos: Facilitar el pago en línea de las reservas, integrándose con pasarelas de pago externas.

###Control y Reporte: Ofrecer a los administradores y supervisores herramientas para configurar tarifas, gestionar usuarios y generar reportes detallados de ocupación y facturación.

## Características y Funcionalidades Clave

##Para Clientes
###Consulta de Disponibilidad y Reserva: Búsqueda en tiempo real de cupos.

###Generación de QR: Obtención de un Código QR único como pase de acceso al confirmar la reserva.

###Pagos Seguros: Opción de pagar en línea a través de la pasarela de pagos.

###Recordatorios: Recepción de notificaciones (correo/SMS) sobre su reserva.

##Para Operadores y Personal de Parqueadero
###Validación de Acceso: Escaneo y validación del Código QR en el punto de entrada/salida.

###Registro de Transacciones: Envío de datos de transacción al sistema.

##Para Administradores y Supervisores
###Configuración Maestra: Gestión de tarifas, horarios y perfiles de usuario.

###Gestión de Reservas: Capacidad para anular o reprogramar reservas.

###Reportes de Negocio: Consulta de reportes de ocupación, facturación y desempeño.

##Arquitectura del Sistema
El proyecto PakiYa sigue un modelo de arquitectura por capas (Controladores, Servicios, Repositorios) y se basa en una arquitectura de componentes modulares, facilitando el desarrollo y el mantenimiento.
Capa | Componente Clave | Tecnologías Relacionadas
-- | -- | --
Presentación | Aplicación Móvil, Navegador Web | UserController, ReservaController
Servicios/Lógica | Gestión de Reservas, Pagos y Facturación | Java, Spring Boot
Datos | Domain Layer (Entities), Persistence Layer (Repositories) | MongoDB (Base de Datos NoSQL)
Infraestructura | Servidor de Aplicaciones, Lector QR | Linux Ubuntu, HTTPS, TCP/IP

