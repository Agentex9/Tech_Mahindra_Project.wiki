**WorkTrack**

_Plataforma web para la gestión y seguimiento de proyectos de software._

Nombre del Equipo: **Pitufos Limited Co.**

El objetivo de WorkTrack es desarrollar una aplicación web que permita gestionar proyectos de software de manera estructurada, facilitando la planificación, organización, monitoreo y control de actividades dentro de un equipo de desarrollo.

La plataforma centraliza la información del proyecto, permitiendo administrar tareas, responsables, estados de avance, riesgos e indicadores clave. Con ello se busca mejorar la trazabilidad, optimizar la distribución del trabajo y apoyar la toma de decisiones basada en métricas claras y actualizadas.

WorkTrack está orientado a entornos de desarrollo de software donde es necesario coordinar equipos, dar seguimiento al progreso de actividades y mantener visibilidad constante sobre el estado del proyecto. El sistema proporciona un entorno digital que consolida la información operativa en una sola plataforma, permitiendo supervisión tanto a nivel técnico como administrativo.

_Alcance del Sistema_

WorkTrack incluye autenticación
 de usuarios, creación y edición de proyectos, gestión de tareas con asignación de responsables, actualización de estados de trabajo, registro de riesgos e incidencias, visualización de métricas en un panel principal, funcionalidades de búsqueda y filtrado, historial de actividad y exportación de reportes.

La solución será desarrollada como una aplicación web con arquitectura modular, asegurando mantenibilidad, escalabilidad y disponibilidad adecuada para su uso en entornos organizacionales.

_Problemáticas Identificadas_

En entornos de desarrollo de software es común que la información del proyecto se encuentre dispersa en diferentes herramientas, lo que dificulta la trazabilidad y el seguimiento del avance. Asimismo, la falta de visibilidad centralizada puede generar desorganización en la asignación de tareas, retrasos en entregables y dificultad para identificar riesgos de manera oportuna. La ausencia de métricas consolidadas también limita la capacidad de los líderes de proyecto para tomar decisiones informadas.

_Soluciones Propuestas_

WorkTrack propone una plataforma unificada que centraliza la gestión de proyectos y tareas en un solo sistema. La solución permite estructurar la información, asignar responsabilidades claras, actualizar estados en tiempo casi real y visualizar métricas clave desde un panel principal. Además, incorpora registro de riesgos, trazabilidad de cambios y generación de reportes, facilitando el control y la supervisión continua del proyecto.

_Implementación de IA_
La implementación del módulo de inteligencia artificial en WorkTrack se plantea mediante una arquitectura RAG (Retrieval-Augmented Generation), tal como se muestra en la arquitectura del sistema. Este enfoque permitirá que el asistente no responda únicamente con conocimiento general del modelo, sino también con información relevante y contextual obtenida desde los datos del propio sistema.

De manera general, el funcionamiento será el siguiente: cuando el usuario realice una consulta dentro del asistente, el sistema enviará esa pregunta al backend, donde primero se realizará un proceso de recuperación de información. Para esto, los datos relevantes del sistema, como tareas, riesgos, métricas, descripciones de proyectos o documentación asociada, podrán transformarse en embeddings y almacenarse en una base de datos vectorial o vector store. A partir de ahí, cuando el usuario haga una pregunta, el sistema buscará los fragmentos de información más relacionados semánticamente con la consulta y los utilizará como contexto para generar una respuesta más precisa.

Posteriormente, ese contexto recuperado se enviará junto con la consulta del usuario a un LLM (Large Language Model), que será el encargado de construir la respuesta final en lenguaje natural. De esta forma, el asistente podrá ofrecer respuestas más útiles, aterrizadas al proyecto activo y alineadas con la información real almacenada en la plataforma, en lugar de responder de forma completamente genérica.

Actualmente, el equipo contempla distintas alternativas para el modelo de lenguaje que se utilizará en esta capa. Entre las opciones consideradas se encuentran servicios como OpenAI, Gemini y otros proveedores similares. Sin embargo, esta decisión todavía no ha sido cerrada, ya que primero se evaluarán aspectos como costo, facilidad de integración, calidad de respuesta, tiempo de respuesta, compatibilidad con la arquitectura backend y capacidad para trabajar de manera efectiva con el esquema RAG propuesto.

_Integrantes del Equipo_

Homero Garza Cavazos – A01178550

Sebastian Rivero Masante – A01178552

Diego Armando Lumbreras – A00836134

Gabriel Martinez Alcazar – A01571698

**Plan de Proyecto y Documento de Requerimientos**

En este documento se especifican las Historias de Usuario y los Requerimientos
[SRSTemplate_IEEE830 (3).pdf](https://github.com/user-attachments/files/25954731/SRSTemplate_IEEE830.3.pdf)

[Documento de Administración.pdf](https://github.com/user-attachments/files/25564157/Documento.de.Administracion.pdf)

[Plan de Pruebas.pdf](https://github.com/user-attachments/files/25564159/Plan.de.Pruebas.pdf)


<img width="1536" height="1024" alt="MockUp" src="https://github.com/user-attachments/assets/d5d938ed-e4dc-4daf-a2da-75ee29294fcc" />

![ERD](https://github.com/user-attachments/assets/5b0d535b-a8e0-4d26-af48-f8620c176264)
