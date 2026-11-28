# Punto 1 — Conclusión

## Diagramas entregados

| Notación | Archivo | Qué muestra |
|----------|---------|-------------|
| BPMN | `entregas/diagramas/bpmn/Equipo_bpmn.png` | El proceso desde que el investigador registra la propuesta hasta que el comité la aprueba o la rechaza, con lanes para Investigador, Director, Comité e InvestigaPB. |
| UML | `entregas/diagramas/uml/Equipo_uml.png` | Diagrama de componentes: Portal Web, API (con sus módulos internos), base de datos relacional y correo institucional. |
| ArchiMate | `entregas/diagramas/archimate/Equipo_archimate.png` | Vista layered con la capa de negocio, la capa de aplicación (portal y API) y la capa de tecnología (servidor, BD y correo). |

## Conclusión

Al hacer los tres diagramas del caso InvestigaPB nos dimos cuenta de que cada notación responde una pregunta distinta sobre el mismo sistema, y que ninguna por si sola alcanza para explicarlo completo.

Con **BPMN** quedó claro el *cómo funciona el trámite*. Al ponerlo en lanes se ve muy fácil quién hace qué y en que momento le toca a cada actor. Lo más importante que salió de este diagrama fueron los dos gateways XOR. El primero es el aval del director y es justamente el que hace cumplir la regla de negocio de que sin aval la propuesta no llega al comité. Si el director no avala, la propuesta vuelve a BORRADOR y el investigador tiene que corregirla y enviarla otra vez, o sea que el proceso tiene un ciclo que en el correo y el Excel de hoy seguramente se pierde o queda sin control. El segundo gateway es la decisión del comité, que lleva a los dos estados finales (APROBADO o RECHAZADO). También pusimos la lane de InvestigaPB para mostrar que cada cambio de estado manda una notificación por correo, porque eso es una regla del caso y si no se dibuja es fácil olvidarla a la hora de construir.

Con **UML** (diagrama de componentes) pasamos del proceso a la parte técnica, es decir *de qué está hecho el sistema*. Aquí se ve que el Portal Web no habla directo con la base de datos sino que todo pasa por la API por medio de REST. Dentro de la API separamos los módulos de propuestas, el flujo de aval y evaluación (que es el que controla los estados), las notificaciones y el acceso a datos. Esta separación nos pareció importante porque el correo institucional es un sistema externo, entonces si algún dia cambia el proveedor o falla, solo se afecta el componente de notificaciones y no el resto.

Con **ArchiMate** logramos ver *la relación entre el negocio y la tecnología* en una sola vista. La vista layered muestra que los actores (investigador, director y comité) participan en el proceso de gestión de propuestas, que ese proceso se apoya en los servicios de aplicación que da el portal y la API, y que estos a su vez corren sobre el servidor de la universidad, la base de datos relacional y el servicio de correo. Este diagrama sirve mas para hablar con personas que no son tan técnicas, por ejemplo directivos de la institución, porque se entiende para qué existe cada pieza de tecnología.

Como conclusión general, los tres diagramas se complementan. BPMN explica el proceso y las reglas, UML explica la estructura del software y ArchiMate conecta las dos cosas con la infraestructura. Haciendo el ejercicio también encontramos detalles que en el enunciado no estaban tan explícitos, como que pasa cuando el director devuelve la propuesta, y eso muestra que modelar antes de programar ayuda a encontrar huecos en los requisitos. Para un sistema como InvestigaPB, que reemplaza un trámite manual, tener estos modelos claros desde el inicio ayuda a que todos (investigadores, directores, comité y el equipo de desarrollo) entiendan lo mismo y se evitan errores mas adelante.
