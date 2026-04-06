<html>
<body>
<!--StartFragment--><h1 data-section-id="1ntqgiw" data-start="214" data-end="231"><span role="text"><strong data-start="216" data-end="229">WorkTrack</strong></span></h1>
<p data-start="232" data-end="303"><em data-start="232" data-end="303">Plataforma web para la gestión y seguimiento de proyectos de software</em></p>
<p data-start="305" data-end="336"><strong data-start="305" data-end="316">Equipo:</strong> Pitufos Limited Co.</p>
<hr data-start="338" data-end="341">
<h2 data-section-id="1pxsp83" data-start="343" data-end="373">1. Descripción del Proyecto</h2>
<h3 data-section-id="1bgviyu" data-start="375" data-end="402">Problema que resuelve</h3>
<p data-start="403" data-end="777">En los entornos de desarrollo de software, la información de los proyectos suele encontrarse distribuida en distintas herramientas (tableros, documentos, chats), lo que dificulta la trazabilidad, el seguimiento del progreso y la toma de decisiones. Esta fragmentación genera desorganización, falta de visibilidad sobre el estado real del proyecto y retrasos en la ejecución.</p>
<h3 data-section-id="1uks96o" data-start="779" data-end="793">Objetivo</h3>
<p data-start="794" data-end="1008">Desarrollar una plataforma web que centralice la gestión de proyectos de software, permitiendo planificar, organizar, monitorear y controlar las actividades de un equipo de desarrollo desde un solo entorno digital.</p>
<h3 data-section-id="1aom83l" data-start="1010" data-end="1023">Alcance</h3>
<p data-start="1024" data-end="1076">El sistema contempla las siguientes funcionalidades:</p>
<ul data-start="1078" data-end="1381">
<li data-section-id="1ctcbdj" data-start="1078" data-end="1117">
Autenticación y gestión de usuarios
</li>
<li data-section-id="86xd7x" data-start="1118" data-end="1160">
Creación y administración de proyectos
</li>
<li data-section-id="sb6kkj" data-start="1161" data-end="1191">
Gestión de tareas (issues)
</li>
<li data-section-id="2lmrsi" data-start="1192" data-end="1222">
Asignación de responsables
</li>
<li data-section-id="gnvwzy" data-start="1223" data-end="1245">
Gestión de riesgos
</li>
<li data-section-id="s24okt" data-start="1246" data-end="1288">
Visualización de métricas en dashboard
</li>
<li data-section-id="tclm0x" data-start="1289" data-end="1326">
Filtros y búsqueda de información
</li>
<li data-section-id="115bp4n" data-start="1327" data-end="1353">
Historial de actividad
</li>
<li data-section-id="jdvmo3" data-start="1354" data-end="1381">
Exportación de reportes
</li>
</ul>
<p data-start="1383" data-end="1476">Adicionalmente, se consideran funcionalidades avanzadas en etapas posteriores del desarrollo:</p>
<ul data-start="1478" data-end="1602">
<li data-section-id="1o3pi8z" data-start="1478" data-end="1535">
Sistema de gamificación (puntos, marketplace, ruleta)
</li>
<li data-section-id="214nij" data-start="1536" data-end="1602">
Asistente de inteligencia artificial con contexto del proyecto
</li>
</ul>
<hr data-start="1604" data-end="1607">
<h2 data-section-id="rs1pla" data-start="1609" data-end="1632">2. Equipo de Trabajo</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Nombre | Rol | Responsabilidades
-- | -- | --
Sebastián Rivero | Scrum Master | Planeación del proyecto, coordinación de sprints, autenticación
Homero Garza | QA | Diseño y ejecución de pruebas, validación de calidad
Diego Lumbreras | Developer | Backend, riesgos, reportes
Gabriel Martínez | Product Owner | Definición de requerimientos, priorización del backlog

</div></div>
<hr data-start="7160" data-end="7163">
<h2 data-section-id="127a21f" data-start="7165" data-end="7189">14. Manual de Usuario</h2>
<h3 data-section-id="1p5r0kb" data-start="7191" data-end="7215">Flujo básico de uso:</h3>
<ol data-start="7217" data-end="7401">
<li data-section-id="sxg1c1" data-start="7217" data-end="7246">
El usuario inicia sesión
</li>
<li data-section-id="1pe6unb" data-start="7247" data-end="7281">
Selecciona o crea un proyecto
</li>
<li data-section-id="15h43et" data-start="7282" data-end="7302">
Registra tareas
</li>
<li data-section-id="104nmdv" data-start="7303" data-end="7327">
Asigna responsables
</li>
<li data-section-id="wwbbci" data-start="7328" data-end="7362">
Actualiza el estado de tareas
</li>
<li data-section-id="zoio0s" data-start="7363" data-end="7401">
Consulta métricas en el dashboard
</li>
</ol>
<hr data-start="7403" data-end="7406">
<h2 data-section-id="1p4wr4" data-start="7408" data-end="7448">15. Módulo de Inteligencia Artificial</h2>
<p data-start="7450" data-end="7544">El sistema contempla un asistente basado en arquitectura RAG (Retrieval-Augmented Generation).</p>
<p data-start="7546" data-end="7569">Funcionamiento general:</p>
<ol data-start="7571" data-end="7849">
<li data-section-id="aywogs" data-start="7571" data-end="7626">
Los datos del sistema se transforman en embeddings
</li>
<li data-section-id="10inpss" data-start="7627" data-end="7675">
Se almacenan en una base de datos vectorial
</li>
<li data-section-id="1hdxtil" data-start="7676" data-end="7732">
Se recupera información relevante según la consulta
</li>
<li data-section-id="1gu1oh6" data-start="7733" data-end="7804">
Se envía el contexto junto con la pregunta a un modelo de lenguaje
</li>
<li data-section-id="1o9udju" data-start="7805" data-end="7849">
Se genera una respuesta contextualizada
</li>
</ol>
<p data-start="7851" data-end="7997">El modelo de lenguaje aún no ha sido definido, pero se están evaluando opciones como OpenAI y Gemini en función de costo, desempeño e integración.</p><!--EndFragment-->
</body>
</html>

En este documento se especifican las Historias de Usuario y los Requerimientos
[SRSTemplate_IEEE830 (3).pdf](https://github.com/user-attachments/files/25954731/SRSTemplate_IEEE830.3.pdf)

[Documento de Administración.pdf](https://github.com/user-attachments/files/25564157/Documento.de.Administracion.pdf)

[Plan de Pruebas.pdf](https://github.com/user-attachments/files/25564159/Plan.de.Pruebas.pdf)


<img width="1536" height="1024" alt="MockUp" src="https://github.com/user-attachments/assets/d5d938ed-e4dc-4daf-a2da-75ee29294fcc" />

![ERD](https://github.com/user-attachments/assets/5b0d535b-a8e0-4d26-af48-f8620c176264)
