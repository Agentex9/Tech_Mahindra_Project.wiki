**WorkTrack**

Plataforma web para la gestión y seguimiento de proyectos de software

Equipo: _Pitufos Limited Co._

**Descripción del Proyecto**
Problema que resuelve

En los entornos de desarrollo de software, la información de los proyectos suele encontrarse distribuida en distintas herramientas, lo que dificulta la trazabilidad, el seguimiento del progreso y la toma de decisiones. Esta fragmentación genera desorganización, falta de visibilidad y retrasos en la ejecución.

**Objetivo**

Desarrollar una plataforma web que centralice la gestión de proyectos de software, permitiendo planificar, organizar, monitorear y controlar las actividades de un equipo desde un solo entorno digital.

**Alcance**

WorkTrack incluye:

Autenticación de usuarios
Creación y administración de proyectos
Gestión de tareas (issues)
Asignación de responsables
Gestión de riesgos
Dashboard con métricas
Filtros y búsqueda
Historial de actividad
Exportación de reportes

Funcionalidades consideradas para etapas posteriores:

Sistema de puntos (gamificación)
Marketplace de tareas
Ruleta de puntos
Asistente de inteligencia artificial
2. Equipo de Trabajo
Sebastián Rivero Masante
Rol: Scrum Master
Responsabilidades: Planeación del proyecto, coordinación de sprints, gestión de autenticación
Homero Garza Cavazos
Rol: QA
Responsabilidades: Diseño y ejecución de pruebas, validación de calidad
Diego Armando Lumbreras Uribe
Rol: Developer
Responsabilidades: Desarrollo backend, gestión de riesgos y generación de reportes
Gabriel Martínez Alcázar
Rol: Product Owner
Responsabilidades: Definición de requerimientos, priorización del backlog
3. Requerimientos
Requerimientos Funcionales
RF-01: Inicio de sesión
RF-02: Cierre de sesión
RF-03: Creación de proyectos
RF-04: Edición de proyectos
RF-05: Selección de proyectos
RF-06: Registro de tareas
RF-07: Cambio de estado de tareas
RF-08: Asignación de responsables
RF-09: Registro de riesgos
RF-10: Visualización de métricas
RF-11: Filtros de tareas
RF-12: Búsqueda
RF-13: Historial de actividad
RF-14: Exportación de reportes

Funcionalidades extendidas:

RF-15: Sistema de puntos
RF-16: Marketplace de tareas
RF-17: Ruleta de puntos
RF-18: Asistente de IA
RF-19: Consulta contextual con IA
Requerimientos No Funcionales
Tiempo de carga del dashboard menor a 3 segundos
Soporte para al menos 50 usuarios concurrentes
Disponibilidad del sistema del 99%
Expiración de sesión tras 30 minutos
Compatibilidad con navegadores modernos
4. Historias de Usuario
Como usuario registrado quiero iniciar sesión para acceder al sistema
Como Project Manager quiero crear proyectos para organizar el trabajo
Como usuario quiero crear tareas para gestionar actividades
Como usuario quiero cambiar el estado de tareas para reflejar el avance
Como usuario quiero consultar métricas del proyecto
Como usuario quiero utilizar un asistente de IA para resolver dudas
5. Backlog del Producto
Autenticación
Prioridad: Alta
Estado: En desarrollo
Gestión de proyectos
Prioridad: Alta
Estado: Pendiente
Gestión de tareas
Prioridad: Alta
Estado: Pendiente
Dashboard y métricas
Prioridad: Media
Estado: Pendiente
Gestión de riesgos
Prioridad: Media
Estado: Pendiente
Asistente de IA
Prioridad: Baja
Estado: Pendiente
6. Diseño del Sistema

El sistema está basado en un modelo relacional que incluye:

Usuario
Proyecto
Sprint
Issue (tarea)
Riesgo
Sistema de puntos

Las relaciones permiten representar:

Asignación de tareas
Organización por equipos
Seguimiento del progreso
Historial de cambios
7. Arquitectura
Tecnologías utilizadas
Frontend: React Router 7 + Tailwind CSS
Backend: Django REST Framework
Base de datos: PostgreSQL
Contenedores: Docker
Estructura del sistema
Arquitectura cliente-servidor
API REST para comunicación
Base de datos relacional
Módulo de IA basado en RAG con embeddings y vector store
8. Instalación y Ejecución
Requisitos
Node.js
Python 3.x
Docker
PostgreSQL
Pasos
Clonar el repositorio
Configurar variables de entorno
Levantar servicios con Docker
Ejecutar backend
Ejecutar frontend
9. Pruebas

El sistema incluye:

Pruebas unitarias
Pruebas funcionales
Pruebas de integración

Ejemplo:

Validación del cálculo de avance del proyecto basado en tareas completadas respecto al total
10. Control de Versiones
Repositorio en GitHub

Estrategia de ramas:

main: versión estable
develop: integración
feature: desarrollo

Convención de commits:

feat: nueva funcionalidad
fix: corrección de errores
docs: documentación
11. Matriz de Trazabilidad
RF-06 → Crear tarea → Prueba de registro
RF-10 → Métricas → Prueba de cálculo
RF-09 → Riesgos → Prueba de clasificación
12. Avances y Planeación por Sprints
Sprint 1 (En curso)

Objetivo:
Establecer la base del sistema y la autenticación de usuarios.

Alcance planeado:

Implementación de login
Gestión de sesión
Estructura base del backend
Configuración inicial del frontend
Conexión frontend-backend

Estado actual:
El sprint ha sido iniciado. Actualmente el equipo se encuentra trabajando en la autenticación y en la estructura base del sistema.

Sprint 2 (Planeado)

Objetivo:
Gestión de proyectos

Alcance:

Crear proyectos
Editar proyectos
Listar proyectos
Seleccionar proyectos
Sprint 3 (Planeado)

Objetivo:
Gestión de tareas

Alcance:

Crear tareas
Asignar responsables
Cambiar estados
Filtros de tareas
Sprint 4 (Planeado)

Objetivo:
Monitoreo del proyecto

Alcance:

Dashboard
Métricas
Historial de actividad
Sprint 5 (Planeado)

Objetivo:
Control y cierre

Alcance:

Gestión de riesgos
Exportación de reportes
Estabilización del sistema
13. Problemas y Soluciones
Complejidad del sistema
Solución: División en módulos
Riesgo de errores en métricas
Solución: Pruebas unitarias
Integración de componentes
Solución: Uso de API REST
14. Manual de Usuario

Flujo básico:

Iniciar sesión
Crear o seleccionar proyecto
Crear tareas
Asignar responsables
Actualizar estado de tareas
Consultar métricas
15. Módulo de Inteligencia Artificial

El sistema contempla un asistente basado en arquitectura RAG.

Funcionamiento:

Se generan embeddings de los datos del sistema
Se almacenan en una base de datos vectorial
Se recupera información relevante
Se envía el contexto a un modelo de lenguaje
Se genera una respuesta contextualizada

El modelo aún no ha sido definido; se evaluarán opciones considerando costo, desempeño e integración.

En este documento se especifican las Historias de Usuario y los Requerimientos
[SRSTemplate_IEEE830 (3).pdf](https://github.com/user-attachments/files/25954731/SRSTemplate_IEEE830.3.pdf)

[Documento de Administración.pdf](https://github.com/user-attachments/files/25564157/Documento.de.Administracion.pdf)

[Plan de Pruebas.pdf](https://github.com/user-attachments/files/25564159/Plan.de.Pruebas.pdf)


<img width="1536" height="1024" alt="MockUp" src="https://github.com/user-attachments/assets/d5d938ed-e4dc-4daf-a2da-75ee29294fcc" />

![ERD](https://github.com/user-attachments/assets/5b0d535b-a8e0-4d26-af48-f8620c176264)
