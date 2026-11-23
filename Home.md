# TallerExpress - Sistema de Gestión de Órdenes de Reparación para un Taller Mecánico

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

El presente repositorio contiene el backend de **TallerExpress**, un sistema para gestionar las órdenes de reparación de
un taller mecánico. Cubre todo el recorrido del vehículo: recepción, diagnóstico técnico, cotización con aprobación del
cliente, asignación de mecánicos por especialidad, reparación, entrega con comprobante y trazabilidad de cada cambio de
estado.

Es un proyecto académico individual de la materia **Diseño de Software** (Universidad Cooperativa de Colombia). Los
requisitos del curso son cinco vistas arquitectónicas en Visual Paradigm, una presentación de diseño y un software
mínimo funcional: una API REST hecha con Java y Spring Boot, con persistencia en MongoDB y sin interfaz gráfica. Se
prioriza que los componentes del diseño queden conectados en el código.

| | |
|---|---|
| **API desplegada** | https://tallerexpress-api.onrender.com |
| **Swagger UI** | https://tallerexpress-api.onrender.com/swagger-ui.html |
| **Código fuente** | [arleyriascos/tallerexpressBackend-api](https://github.com/arleyriascos/tallerexpressBackend-api) |
| **Autor** | Arley David Riascos Sayalpud |

> La API corre en el plan gratuito de Render: si lleva un rato sin uso, la primera petición puede tardar hasta un
> minuto en responder mientras el servicio despierta.

## Índice de la wiki

| Página | Contenido |
|---|---|
| [00. Introducción](00.-Introducción) | Propósito, contexto del problema, actores, convenciones, alcance y referencias |
| [01. Descripción general](01.-Descripción-General) | Vistas arquitectónicas (contexto, funcional, lógica, desarrollo y despliegue) |
| [02. Características del sistema](02.-Características-del-Sistema) | Módulos, requisitos funcionales, historias de usuario, reglas de negocio y matriz de trazabilidad |
| [03. Requisitos no funcionales](03.-Requisitos-no-Funcionales) | Objetivos, restricciones, RNF, cálculo de la cotización, estados de la orden, datos en MongoDB y pruebas |

## Módulos

- **Clientes y vehículos:** registro de clientes y de los vehículos asociados, con el historial de reparaciones.
- **Órdenes:** recepción del vehículo, urgencia, estados y trazabilidad de cada cambio.
- **Diagnósticos y cotizaciones:** diagnóstico técnico con repuestos, cálculo de la cotización y aprobación del cliente.
- **Asignaciones y mecánicos:** especialidades, asignación por especialidad y traspaso de casos complejos.
- **Entregas:** registro de la entrega y comprobante.
- **Catálogo de servicios:** servicios del taller con su tarifa de mano de obra.
- **Control de acceso:** inicio de sesión y permisos por rol (transversal a todos los módulos).

## Stack tecnológico

- **Lenguaje:** Java 21 (LTS)
- **Framework:** Spring Boot 3.5.7 (Spring Web MVC, Spring Data MongoDB, Validation)
- **Seguridad:** BCrypt (`spring-security-crypto`) y un filtro de acceso propio con tokens
- **Base de datos:** MongoDB (local) y MongoDB Atlas (producción)
- **Documentación de la API:** Swagger UI (springdoc-openapi)
- **Pruebas:** JUnit 5 y una colección de Postman
- **Despliegue:** Docker en Render
- **Diagramas:** Visual Paradigm 17.3

## Problema que resuelve

En un taller mecánico pequeño, las órdenes suelen llevarse en papel o de memoria: no queda claro en qué estado está cada
vehículo, quién es el responsable, qué se le cotizó al cliente ni si este lo aprobó. Eso genera reparaciones sin
autorización, cotizaciones inconsistentes y clientes sin información. TallerExpress centraliza la orden de trabajo,
calcula la cotización con una fórmula fija, impide saltarse estados y deja un historial inmutable de cada cambio.

