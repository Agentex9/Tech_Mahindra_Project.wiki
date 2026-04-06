<h1>WorkTrack</h1>
<p><i>Plataforma web para la gestión y seguimiento de proyectos de software</i></p>

<p><b>Equipo:</b> Pitufos Limited Co.</p>

<hr>

<h2>1. Descripción del Proyecto</h2>

<h3>Problema que resuelve</h3>
<p>
En los entornos de desarrollo de software, la información de los proyectos suele encontrarse distribuida en distintas herramientas, lo que dificulta la trazabilidad, el seguimiento del progreso y la toma de decisiones. Esta fragmentación genera desorganización, falta de visibilidad y retrasos en la ejecución.
</p>

<h3>Objetivo</h3>
<p>
Desarrollar una plataforma web que centralice la gestión de proyectos de software, permitiendo planificar, organizar, monitorear y controlar las actividades de un equipo desde un solo entorno digital.
</p>

<h3>Alcance</h3>
<ul>
<li>Autenticación de usuarios</li>
<li>Creación y administración de proyectos</li>
<li>Gestión de tareas (issues)</li>
<li>Asignación de responsables</li>
<li>Gestión de riesgos</li>
<li>Dashboard con métricas</li>
<li>Filtros y búsqueda</li>
<li>Historial de actividad</li>
<li>Exportación de reportes</li>
</ul>

<p><b>Funcionalidades futuras:</b></p>
<ul>
<li>Sistema de puntos (gamificación)</li>
<li>Marketplace de tareas</li>
<li>Ruleta de puntos</li>
<li>Asistente de inteligencia artificial</li>
</ul>

<hr>

<h2>2. Equipo de Trabajo</h2>

<ul>
<li><b>Sebastián Rivero Masante</b><br>
Rol: Scrum Master<br>
Responsabilidades: Planeación del proyecto, coordinación de sprints, gestión de autenticación</li>

<li><b>Homero Garza Cavazos</b><br>
Rol: QA<br>
Responsabilidades: Diseño y ejecución de pruebas, validación de calidad</li>

<li><b>Diego Armando Lumbreras Uribe</b><br>
Rol: Developer<br>
Responsabilidades: Desarrollo backend, gestión de riesgos y reportes</li>

<li><b>Gabriel Martínez Alcázar</b><br>
Rol: Product Owner<br>
Responsabilidades: Definición de requerimientos, priorización del backlog</li>
</ul>

<hr>

<h2>3. Requerimientos</h2>

<h3>Requerimientos Funcionales</h3>
<ul>
<li>RF-01: Inicio de sesión</li>
<li>RF-02: Cierre de sesión</li>
<li>RF-03: Creación de proyectos</li>
<li>RF-04: Edición de proyectos</li>
<li>RF-05: Selección de proyectos</li>
<li>RF-06: Registro de tareas</li>
<li>RF-07: Cambio de estado de tareas</li>
<li>RF-08: Asignación de responsables</li>
<li>RF-09: Registro de riesgos</li>
<li>RF-10: Visualización de métricas</li>
<li>RF-11: Filtros de tareas</li>
<li>RF-12: Búsqueda</li>
<li>RF-13: Historial de actividad</li>
<li>RF-14: Exportación de reportes</li>
<li>RF-15: Sistema de puntos</li>
<li>RF-16: Marketplace de tareas</li>
<li>RF-17: Ruleta de puntos</li>
<li>RF-18: Asistente de IA</li>
<li>RF-19: Consulta contextual con IA</li>
</ul>

<h3>Requerimientos No Funcionales</h3>
<ul>
<li>Carga del dashboard menor a 3 segundos</li>
<li>Soporte para 50 usuarios concurrentes</li>
<li>Disponibilidad del 99%</li>
<li>Expiración de sesión (30 minutos)</li>
<li>Compatibilidad con navegadores modernos</li>
</ul>

<hr>

<h2>4. Historias de Usuario</h2>

<ul>
<li>Como usuario registrado quiero iniciar sesión para acceder al sistema</li>
<li>Como Project Manager quiero crear proyectos para organizar el trabajo</li>
<li>Como usuario quiero crear tareas para gestionar actividades</li>
<li>Como usuario quiero cambiar el estado de tareas para reflejar el avance</li>
<li>Como usuario quiero consultar métricas del proyecto</li>
<li>Como usuario quiero usar un asistente de IA para resolver dudas</li>
</ul>

<hr>

<h2>5. Backlog del Producto</h2>

<ul>
<li>Autenticación — Prioridad: Alta — Estado: En desarrollo</li>
<li>Gestión de proyectos — Prioridad: Alta — Estado: Pendiente</li>
<li>Gestión de tareas — Prioridad: Alta — Estado: Pendiente</li>
<li>Dashboard — Prioridad: Media — Estado: Pendiente</li>
<li>Riesgos — Prioridad: Media — Estado: Pendiente</li>
<li>IA — Prioridad: Baja — Estado: Pendiente</li>
</ul>

<hr>

<h2>6. Diseño del Sistema</h2>

<p>El sistema incluye las siguientes entidades principales:</p>
<ul>
<li>Usuario</li>
<li>Proyecto</li>
<li>Sprint</li>
<li>Issue</li>
<li>Riesgo</li>
<li>Sistema de puntos</li>
</ul>

<p>Permite gestionar relaciones de asignación, seguimiento y trazabilidad.</p>

<hr>

<h2>7. Arquitectura</h2>

<h3>Tecnologías</h3>
<ul>
<li>Frontend: React + Tailwind</li>
<li>Backend: Django REST</li>
<li>Base de datos: PostgreSQL</li>
<li>Contenedores: Docker</li>
</ul>

<h3>Estructura</h3>
<ul>
<li>Arquitectura cliente-servidor</li>
<li>API REST</li>
<li>Base de datos relacional</li>
<li>Módulo de IA con RAG</li>
</ul>

<hr>

<h2>8. Instalación y Ejecución</h2>

<h3>Requisitos</h3>
<ul>
<li>Node.js</li>
<li>Python 3</li>
<li>Docker</li>
<li>PostgreSQL</li>
</ul>

<h3>Pasos</h3>
<ol>
<li>Clonar repositorio</li>
<li>Configurar variables de entorno</li>
<li>Levantar contenedores</li>
<li>Ejecutar backend</li>
<li>Ejecutar frontend</li>
</ol>

<hr>

<h2>9. Pruebas</h2>

<ul>
<li>Pruebas unitarias</li>
<li>Pruebas funcionales</li>
<li>Pruebas de integración</li>
</ul>

<p>Ejemplo: cálculo de avance basado en tareas completadas.</p>

<hr>

<h2>10. Control de Versiones</h2>

<ul>
<li>Repositorio en GitHub</li>
<li>Ramas: main, develop, feature</li>
<li>Commits: feat, fix, docs</li>
</ul>

<hr>

<h2>11. Matriz de Trazabilidad</h2>

<ul>
<li>RF-06 → Crear tarea → Prueba</li>
<li>RF-10 → Métricas → Prueba</li>
<li>RF-09 → Riesgos → Prueba</li>
</ul>

<hr>

<h2>12. Avances y Sprints</h2>

<h3>Sprint 1 (En curso)</h3>
<ul>
<li>Login</li>
<li>Gestión de sesión</li>
<li>Estructura base del sistema</li>
<li>Conexión frontend-backend</li>
</ul>

<p>Estado: En desarrollo</p>

<h3>Sprint 2 (Planeado)</h3>
<ul>
<li>Gestión de proyectos</li>
</ul>

<h3>Sprint 3 (Planeado)</h3>
<ul>
<li>Gestión de tareas</li>
</ul>

<h3>Sprint 4 (Planeado)</h3>
<ul>
<li>Dashboard y métricas</li>
</ul>

<h3>Sprint 5 (Planeado)</h3>
<ul>
<li>Riesgos y reportes</li>
</ul>

<hr>

<h2>13. Problemas y Soluciones</h2>

<ul>
<li>Complejidad del sistema → Modularización</li>
<li>Errores en métricas → Pruebas unitarias</li>
<li>Integración → API REST</li>
</ul>

<hr>

<h2>14. Manual de Usuario</h2>

<ol>
<li>Iniciar sesión</li>
<li>Crear proyecto</li>
<li>Crear tareas</li>
<li>Asignar responsables</li>
<li>Consultar métricas</li>
</ol>

<hr>

<h2>15. Inteligencia Artificial</h2>

<p>
El sistema utiliza un enfoque RAG (Retrieval-Augmented Generation).
</p>

<ul>
<li>Se generan embeddings</li>
<li>Se almacenan en vector DB</li>
<li>Se recupera contexto</li>
<li>Se consulta un modelo LLM</li>
<li>Se genera respuesta contextual</li>
</ul>

<p>
El modelo aún está en evaluación (OpenAI, Gemini u otros).
</p>
En este documento se especifican las Historias de Usuario y los Requerimientos
[SRSTemplate_IEEE830 (3).pdf](https://github.com/user-attachments/files/25954731/SRSTemplate_IEEE830.3.pdf)

[Documento de Administración.pdf](https://github.com/user-attachments/files/25564157/Documento.de.Administracion.pdf)

[Plan de Pruebas.pdf](https://github.com/user-attachments/files/25564159/Plan.de.Pruebas.pdf)


<img width="1536" height="1024" alt="MockUp" src="https://github.com/user-attachments/assets/d5d938ed-e4dc-4daf-a2da-75ee29294fcc" />

![ERD](https://github.com/user-attachments/assets/5b0d535b-a8e0-4d26-af48-f8620c176264)
