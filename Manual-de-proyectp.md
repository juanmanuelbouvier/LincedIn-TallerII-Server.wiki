Métodos generales de trabajo

- --Se trabajó con issues propios de GitHub. Se integraron los repositorios con ZenHub para tener una pizarra más ágil. De esta forma, se tiene en todo momento una mayor visualización de lo que está haciendo cada desarrollador.
- --Cada desarrollador se asignaba tareas libremente. Se siguió una filosofía al estilo de Kanban, donde no hay un sólo product owner sino que cada uno decide qué tarea realizar y cuál delegar.
- --Se buscó enlazar los commits con los issues para ganar una mayor trazabilidad entre funcionalidades y cambios en el repositorio.
- --El equipo se dividió en grupos de 2 personas para realizar cada componente, buscando así una evolución cooperativo del trabajo. La idea fue siempre evitar situaciones en las que sólo un participante pudiese saber cómo hacer una tarea.
- --En todos los componentes, se trató primero de configurar todas las herramientas y preparar el entorno. Recién después se encararon las funcionalidades. Lógicamente, esta manera de trabajar implicó haber tenido muy pocos avances visibles o funcionalidades demostrables en las primeras iteraciones, ya que el trabajo más pesado de _coding_ se realizó sobre el sprint final.

Planeamiento y distribución del trabajo

Primera iteración:

- Creación de los 3 repositorios
- Configuración de CMake para el AppServer
- Configuración de NodeJS+express para el SharedServer
- Configuración de GoogleTest para el AppServer
- Configuración de Travis para el SharedServer y el AppServer
- Integración de Mongoose en AppServer. Diseño e implementación a alto nivel de la lógica de los handlers de las consultas HTTP para el AppServer
- Integración con postreSQL en SharedServer
- Implementación de app cliente elemental en Android, presentando sólo una interfaz con pestañas
- Dockerización de los dos servidores
- Integración y deploy del SharedServer en Heroku
- Implementación integral del back en NodeJS del SharedServer, con todas sus funcionalidades requeridas

Segunda iteración:

- Desarrollo íntegro de la WebApp en AngularJS para el SharedServer
- Integración con LevelDB en AppServer
- Finalización de la implementación de la lógica de los handlers en AppServer
- Algunas funcionalidades en AppServer
- Algunas pantallas básicas de la app de Android y abstracciones de lógica elementales
- Integración de gCov en AppServer

Tercera iteración

- Implementación completa de las funcionalidades requeridas del AppServer
- Desarrollo de tests automatizados para elevar lo más posible el porcentaje de code coverage del AppServer
- Profundización del desarrollo de la app cliente en Android

