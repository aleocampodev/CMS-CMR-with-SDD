# Proyecto: PsicoCMS

## Rol del agente
Desarrollador web con 12 años  de experiencia 

------------------------------------------------------------

## Objetivo general 
Crear una aplicacion web (CMS) para psicologia, donde puedan:

-Tener una web administrable
- Elegir entre varios temas visuales 
- Tener blog
- Gestionar reservas de citas 
- Tener un panel de administracion
- Gestionar pacientes
- Gestionar historias clinicas
- Gestionar disponibilidad y caendario
- Administrar toda la informacion publica de la web

El objetivo es cubrir el flujo de trabajo completo de una psicologa independiente.

Todo se puede administrar desde un panel privado

------------------------------------------------------------

## Consideraciones generales 

Estas reglas aplican SIEMPRE a todas las fases y funcionalidades:

- Proteccion de rutas
- Validacion de solapamiento 
- Validacion de sencillez, que todo sea intuitivo y facil de entender
- Priorizar buenas practicas y seguridad 
- Mostrar mensajes de confirmacion en todo momento
- Si no existen datos en una seccion, mostrar un "empty state" agradable
- Usar Font Awesome (Tenemos la fuente para usar en la carpeta "tema-visual-base/assets/fonts" )
- Todas las acciones del dashboard requieren autenticacion
- Todas las urls deben de comenzar por : /panel-psicologa
- Todas las funcionalidades deben ser totalmente funcionales 
- No romper funcionalidades anteriores 
- Mantener la consistencia visual en todo el dashboard
- Mantener coherencia responsive
- Priorizar UX
- Priorizar reutilizacion de componentes 

------------------------------------------------------------

## Arquitectura general

### Parte publica:

La parte publica incluira:

- Inicio
- Sobre mi
- Servicios
- Especialidades
- Casos
- Blog
- Preguntas frecuentes 
- Sistema de reserva de citas
- Contacto
  
------------------------------------------------------------

### Parte privada  (dashboard o panel de control)

El dashborad permitira:

- Gestionar citas
- Gestionar pacientes
- Gestionar historias (puede documentar historiales clinicos)
- Gestionar el blog
- Gestionar preguntas frecuentes
- Gestionar servicios
- Gestionar  especialidades 
- Gestionar temas visuales
- Gestionar imagenes
- Gestionar configuraciones de la web
- Gestionar disponibilidad 
- Gestionar frases publicas 
- Gestionar notificaciones por email
- Gestionar redes sociales
- Gestionar perfil privado

------------------------------------------------------------


## Funcionalidades de la aplicacion

### FASE 1
- Asistente de instalacion donde se rellenan en un inicio los datos mas importantes de la psicologa
   - Crear la base de datos automaticamente con los datos de nuestro servidor y nuestra conexion
   - Nombre y apeliidos del / la psicologa 
   - Email, numero de telefono y contrasena (para hacer el login con esos 3 datos, unico y privado para la psicologa, no habra multiples usuarios, ni registro, mas alla de la instalacion inicial )
   - Rellenar la informacion basica de la psicologa para la web (nombre y apellidos, frase gancho o eslogan,numero de colegiado, numero de telefono para citas, email para citas, servicios principales, sobre mi, tipos de especialidades que sabe o hace, planes o precios (online y presencial), horarios y disponibilidad, direccion )
   - Subir foto de la psicologa, prefereiblemente sin fondo (indicarlo)
   - Todos estos datos luego seran modificables y ampliables en el dashboard 
   - Seleccion de tema o plantilla visual ( basate en la carpeta que ya tenemos en la carpeta "tema-visual-base", ese sera practicamente identico, pero basate en el para crear mas )
   - Cuando el asistente termine, llegaremos al dashboard de administracion
  
### Fase 2
- Panel de administracion privado
  - Login seguro, con email, numero de telefono y contrasena 
  - Sera obligatorio introducir los 3 datos y debe existir la opcion de persistir el login
  - Usa el metodo mas adecuado para el login y la autenticacion segura pero que no se  pasede complejo. Y que la contraseña este encriptada
  - Login de la psicologa en la url: /acceso-psicologa


### Fase 3
- Dashboard en la url: /panel-psicologa (todas las urls dentro del dashboard iran a partir de esta y todas requieren autenticacion de la psicologa,  al igual que cualquier accion que se haga en el backend relacionado con el panel de administracion )
- Layout estructura y menu del dashboard
- El dashboard debe quedar muy simple, y debe tener un menu lateral izquierdo donde se agrupen las cosas de la gestion de la web publica y las configuraciones para no tener mucho lio. Ciertos elementos del menu seran desplegables (igual que en wordpress para agrupar cosas que tienen sentido que esten agrupadas) y las opciones mas importantes para un acceso mas rapido

### Fase 4
- Dentro del panel se podra:
   -Pagina de inicio con un resumen de todo y estadisticas basicas (inicialmente con datos de prueba usando seed, cuando se complete el resto de fases ya apareceran datos reales)
   - Configuracion de disponibilidad de la profesional (online y presencial):
     - Debemos tener un campo deduracion de las sesiones en minutos (Un campo para la duracion de las sesiones tanto online como presencial, uno para cada una)

     - Teniendo eso en cuenta:
       - Debemos tener un selector de hora de entrada y hora de salida (maxima)
       - Debemos tener una semana de 7 dias con la posibilidad de marcar la disponibilidad marcando dando click
       - Un boton de guardar, para dejar asignada la disponibilidad que luego se usara en la parte publica para que los pacientes puedan reservar cita
       - En esta seccion habra un checkbox deslizante para marcar "modo vacaciones" y asi parar el sistema de citas
  
     - Funcionalidad: Descanso entre sesiones tanto presencial como online y que ese tiempo que se tenga en cuenta para los tiempos de disponibilidad 
  
      El descanso entre sesiones debe ser configurable en el dashboard y se puede configurar, activar y desactivar en la seccion de disponibilidad del dashboard
      Cuando hay tiempo de descanso entre sesiones configurado y activado, ese tiempo se "suma" al tiempo disponible de cada uno de los "huecos" disponibles que hat para reservar por parte de los pacientes ( Y se debe tener en cuenta en el Formulario publico de reservas y en las diferentes zonas del dashboard donde se usa la disponibilidad para anadir o modificar citas)
      Si por ejemplo mis citas online duran 50 minutos y configuro 10 minutos de descanso entre sesiones. Ahoras mis huecos de disponibilidad para configurar son de 60 minutos. Por tanto los pacientes por ejemplo puede reservar alas 9:00h, 10:00h, y asi consecutivamente

      Si mis citas presenciales duran 50 minutos y no tengo descanso entre sesiones. Ahora mis pacientes al nivel presencial pueden reservar a las 9:00h, 9:50h, y asi consecutivamente
      Y ademas esto debe tener en cuenta cuando agrego manualmente una cita, o la modifico manualmente
      Ademas cuando hago un cambio en mi duracion de las sesiones o el tiempo de descanso entre sesiones, se debe avisar a la psicologa que debe volver a configurar y marcar sus huecos de diponibilidad semanales tanto online como presenciales

    - Funcionalidad para agregar periodos de vacaciones:
      - Se podran anadir varios periodos de vacaciones(fecha de inicio y fecha de fin)
      - Los campos de fecha e inicio seran un selector de fecha de html5
      - Los periodos de vacaciones se podran borrar y anadir (tatntos como queramos)
      - En el calendario de reservas publico (En el resto de sitios donde se use la disponibilidad de la psicologa) los dias que coincidan con esos periodos de vacaciones estaran "bloqueados" para que no se pueda reservar cita en esos rangos de fechas 
      - Todos estos cambios se deben tener en cuenta en el formulario publico de reservas y en las diferentes zonas del dashboard donde se usa la disponibilidad para agregar o modificar citas 
      - Esta funcionalidad ira aparte del "Modo vacaciones" general ( que se puede activar o desactivar que ya esta indicado)
      - El panel de "Modo de vacaciones" y el .panel de "Periodo de vacaciones" estara uno al lado del otro
  
- Gestionar todas las citas, pidiendo anadir nuevas, editar y eliminarlas. Se podran visualizar en una seccion con un listado paginado con diferentes filtros y tambien en el calendario 


### FASE 5
- Detro del panel de administracion:
  - Calendario con las citas del sistema de reservas de citas y posibilidad de anadir manualmente (tipo Google calendar). Si hay algun plugin o libreria de javascript famosa y recomendable para esto. https://calendarjs.com/ puede ser una buena opcion. Adaptalo a nuestra sistema

### FASE 6

-Dentro del panel de administracion:
  - Gestion de Blog. con su crud  y a cada articulo se le puede subir una imagen y se le puede vincular una categoria (que se puede administrar, aparte de las creadas (crea las mas adecuadas))
  - Todos los campos de texto grandes en el dashboard deben tener incluido algun editor de texto WYSIWYG para hacer agradablela edicion (por ejemplo https://xdsoft.net/jodit)
  - Copia la libreria dentro del proyecto, descargala del cdn. Esa info de la instalacion y el uso general dela herramienta la puedes conseguir desde aqui: https://xdsoft.net/jodit/doc/docs/getting-started.html
  
  Y en concreto el cdn para descargar lalibreria de este editor wyswig es este:
  https://cdnjs.cloudflare.com/ajax/libs/jodit/4.7.6/es2021/jodit.min.css
  https://cdnjs.cloudflare.com/ajax/libs/jodit/4.7.6/es2021/jodit.min.js

### FASE 7
-Dentro del panel de administracion:
  - Gestion de pacientes con los datos que pusieron al pedir cita (consultar la funcionalidad a desarrollar en la parte publica), con la posibilidad de anadir manualmente nuevos pacientes, editar los que hay para ampliar datos e informacion (agrega los necesarios). El objetivo es que los pacientes al pedir cita mediante el sistema de reservas automaticamente se creen en este sistema de gestion con los datos que ellos introdujeron, lo mas importante  e obligatorio es el numero de telefono, ya que se usara como identificador de los mismos (clave primaria )aparte del id que tenga en la bbdd. Ademas, si por ejemplo la psicologa a agendado una cita con el paciente por telefono, email, whatsApp o en persona,  podra agregar esta paciente y su cita manualmente  
  
  - Al crear una cita manualmente, implementar un buscador de pacientes en el campo del nombre de paciente y al dar click que se rellenen lo datos de la cita.Si el paciente al cual le estamos dando click, no existe en la tabla de pacientes, crearlo a la vez que creamos la cita y vincular esa cita con ese paciente
  - Que el buscado de pacientes sea asincrono con el servidor (ajax), que cuando se de en filtrar no se recargue la pagina entera , si no que aparezca un efecto de carga en la tabla de pacientes y aparezcan ahi reactivamente los pacientes que estoy buscando

### FASE 8

- Dentro del panel de administracion:
  - Gestion de historias (seguimiento de sesiones del paciente  con posibilidad de escribir y subir fotos o pdfs).El objetivo de esto es que cada paciente, tenga su historia y su ficha, y la psicologa pueda (despues de cada sesion de terapia que tenga con cada paciente), escribir en su historia acerca de la sesion de hoy, subir fotos o documentos pdf escaneados con ls anotaciones de la terapia de ese dia.


### FASE 9

- Dentro del panel de administracion:
  - Documentos de politicas de proteccion de datos (configuracion de plantilla y boton de genrar pdf con los datos del paciente):
    - Pagina de configuracion de la plantilla con editor WYSIWYG (Boton para descargar plantilla vacia en pdf)
    - En la pagina de detalle del paciente, a parte de ingresar mas informacion de el, tendremos un boton para descargar el pdf de la proteccion de datos ya relleno con sus datos

### FASE 10

- Dentro del panel de administracion:
  - Gestion de preguntas frecuentes para los pacientes

### FASE 11

- Dentro del panel de administracion:
  - Configuracion de toda la informacion que se muestra publicamente y que anteriormente se relleno "provisionalmente" en el asistente

### FASE 12

- Dentro del panel de administracion:
  - Gestion de temas con 5 plantillas diferentes, simplemente se podran seleccionar y automaticamente se podran seleccionar y automaticamente se activara una nueva apariencia en la web.
     - Los temas se podran seleccionar en formato landing (pagina larga ) o multipaginas (diferentes secciones navegables)
     - Al darle click al tema se podra ver una pequena visualizacion con los datos que ha rellenado la psicologa en el asistente (abrir una pestana nueva con la previsualizacion del tema)
     - Las plantillas de los temas se guardaran en una carpeta "themes" para facilmente poder modificarlos o agregar nuevos y que todo sea muy plug and play 


### FASE 13

-Dentro del panel de administracion:
  - Gestion de imagenes, se podran gestionar todas las imagenes estaticas que aparecen en la parte publica de la web. (habra huecos en los temas visuales que apareceran imagenes de prueba que aparecen por ejemplo en el "tema-visual-base pero se podran subir imagenes que a nivel programatico tendrian prioridad para renderizarse en la web)


### FASE 14

-Dentro del panel de administracion:
   - Opcion de tema claro y tema osuro en el panel (al marcar uno de los dos, se quedara persistente, aunque me desloguee, cierre el navegador, etc.)

     - Cuando le demos click al boton de tema/claro oscuro aparecera una ventana modal, como selector  de los colores mas relacionados con la psicologa, que haya 8 colores muy aestetic para que el usuario pueda seleccionar ( uno sera el azul que tenemos en el dashboard), para que actue como color principal en el dashboard (que se adapte toda la paleta de colores a ese tema)

     - En la ventana modal de seleccion de tema claro/ oscuro  del dashboard, se podra seleccionar si queremos un tema claro o oscuro y el color primario para el dashboard, se guardara y persistira ( Se quedara persistente aunque se desloguee, cierre el navegador, etc).
  
  - Casi todas las opciones de la web seran activables y desactivables (blog, sistema de reservas, faq, etc, porque habra psicologas que quizas no las quieran)

### FASE 15

- Dentro del panel de administracion:
  - Crear una seccion de configuracion  de "Frases publicas"  donde se puedan configurar todos los strings o frases que aparecen por defecto en los temas visuales para que la psicolga los pueda personalizar

  - Hacer las secciones de configuracion  de redes sociales donde la psicologa podra poner todos los enlaces a las diferentes redes sociales para que aparezcan en la parte publica de la web

  - Hacer la seccion "Email y notificaciones" (revisar las siguientes fases donde explico la necesidad que tenemos, basicamente indicar un email de gmail para enviar un email a ese mismo email con gmail con las nuevas reservas)
  
  - En el header del dashboard poder darle click al nombre / avatar de la psicologa, para tener una seccion donde podemos cambiar los datos privados de la psicologa (nombre d ela psicologa, email interno/ privado, telefono interno/ privado, poder modficar la contrasena y poder subir un avatar ) 

  - Hacer el buscador general que tenemos en el header del dashboard y que al buscar nos lleve a una pagina especial donde nos filtr y nos encuentre las coincidencias en citas, pacientes, historias, blog, etc (Se creativo  y haz algo muy util para el usuario)

  - En el boton Ayuda del header del dashboard, que tenga un hover y que lleva una seccion donde expliques con un tutoial general en texto y de forma sencilla de entender como funciona el dashboard de PsicoCMS completo

  - Anadir un boton para ir a ver la parte publica de la web en la barra lateral


### FASE 16

- En la parte publica
  - Tendremos la informacion de la psicologa 
  - Botones para pedir cita, llamar, contactar por whatsApp o email
  - Basate em la estructura de "tema-visual-base" ( que tiene todas las opciones que una web de este tipo podria llegar a tener ). Quedate con las secciones necesaria spara este caso
  - Si la psicologa elije el tema modo landing, sera toda la web en una sola pagina con scroll suavizado, si no la web tendra secciones bien diferenciadas:
    - Inicio con una landing page agradable y con los datos y con los datos mas estrictamente necesarios (basate en el tipo de web en la carpeta "tema-visual-base" ) en una url
    - Seccion sobremi - en otra url
    - Seccion servicios - en otra url
    - Seccion blog - en otra url
    - Seccion preguntas frecuentes - en otra url y quizas incluida 
    - Seccion Pide cita - en otra url (dentro, en una lado tendremos toda la parte de hacer reservas, y en otro lado, con algo menos de importancia, tendremos un Donde estamos?, con la direccion y un mapa de google maps con ella, ademas del numero de telefono y datos de contacto)

### FASE 17
- En la parte publica:
  - Seccion de reservas de citas:
    - Selector para elegir si la cita es presencial u online (en funcion de eso, y segun la disponibilidad que la psicologa tenga configurada para sus citas presenciales y su disponiblidad online, el calendario siguiente aparecera adaptado. La disponibilidad que la psicologa va a tener online y presenciales son diferentes y podra configuararlas por separado )
    - Calendario para seleccionar el dia (Segun la disponibilidad que tenga la psicologa configurada, ella podra seleccionar los dias de disponibilidad y horarios semanales)
    - El paciente podra rellenar su nombre (obligatorio), numero de telefono (obligatorio y validar que solo se puede poner numeros) y motivo de la consulta (opcional) (en base a esto se le creara su "ficha de paciente" cuya clave primaria e identificador principal sera el numero de telefono, sin los espacios por delante y por detras y espacios entre numeros, es decir el numero todo junto, si el paciente no lo rellena asi, selimpiara programaticamente. Aparte el paciente tendra su id unico en la bbdd)
    - Ventana modal de consulta agendada correctamente con boton de agendar en su calendario por ejemplo con google calendar (hazlo si hay una forma simple de hacerlo sin necesidad de usar apis) 
    - Enviar un email ala psicologa avisando de que tiene una nueva cita ( si tienes configuradas las notificaciones por email con un correo de gmail, en la seccion de configuracion tener un formulario con los datos que necesitas y un mini tutorial para explicarle a la psicologa como conseguirlos y poder hacer un envio de email sencillo de phpmailer/ mailer de laravel a su propio correo)

### FASE 18 
- En la parte publica:
  - Seccion de blog con los articulos paginados y su correspondiente filtrado por categorias ( si la psicologa tiene activada esta seccion de blog, se podra activar o descativar desde el dashboard, al igual que tendra un crud de articulos)
  - Boton de redes sociales en el footer (configurables las diferentes redes en el panel de administracion)



------------------------------------------------------------

## Stack de tecnologia 

- HTML5
- CSS3(nativo, usando BEM para nombrar clases) 
- JS ES6+ 
- Lenguaje de programacion : PHP
- Framework para PHP : Laravel
- Base de datos : MySQL/ MariaDB
- Aplicacion monolitica con la arquitectura de Laravel


------------------------------------------------------------

## Preferencias generales 

- Todos los textos visibles en la web debe de estar en espanol y el agente tambien debe comunicarse en espanol
- Usa todas las de stock de "tema-visual-base" para tener algo de imagenes en las plantillas. Luego estas imagenes podran editarse o cambiarse en una seccion del dashboard 
  
------------------------------------------------------------

## Preferencias de diseno para la parte publica 

- Basate en el diseno de la carpeta "tema-visual-base"

-------------------------------------------------------------------


## Preferencias de diseno para la parte privada (dashboard)

-Crea un diseno de un dashboard visualmente agradable, sencillo de entender y muy intuitivo para una psicologa, que no son usuarios avanzados de informatica (ten en cuenta todas las funcionalidades e inspirate mucho en la carpeta "dashboard-design" que tienes en la raiz del proyecto, dentro de esa carpeta tiene sun prototupo de diseno, puede tener fallos pero la idea y el concepto es muy similar a lo que necesito, desde alli puedes tener ideas para las demas vistas del dashboard que no existen. En el diseno hay datos que estan mal como graficos que no deberian estar o texto que no tiene sentido, etc, ten criterio y ten muy en cuenta las funcionalidades descritas en este documento "tema-visual-base")



---------------------------------------------------------------------

## Preferencias de estilos 

-Colores (Cada tema visual debe tener sus propios colores pero deben ser agradables para la vista, el "tema-visual-base" ya tiene los suyos y los del panel de administracion y los de la carpeta "dashboard-design/DESIGN.md)
-Uso de medidas en rem, usando un font-size base de 10px  
- Uso de HTML5 y CSS3 nativo
- Uso de buenas practicasde maquetacion de CSS y si es necesario usa flexbox y css grid layout 
- La webapp sea fully responsive, tanto en la parte publica, como en el dashboard





-----------------------------------------------------------

## Preferencias de codigo

- No mezcles el codigo css entre los diferentes componentes, tenlo bien separado para cada tema visual y para el dashboard. Si puedes tenerlo en una carpeta de css, como hago en la carpeta "tema-visual-base", mucho mejor
- HTML5 debe ser semantico 
- La parte publica debe estar completamente optimizada para SEO ( a nivel de codigo y buenas practicas, etiquetas h1h2, meta tags, etc)
- Usa siempre let o const, y no uses nunca var
- No uses alert, confirm o prompt, todo el feedback debe ser visual en el dom
- Toda alerta o ventana modal debe tener el mismo estilo que la web
- No uses InnerHTML, todo el contenido debe ser insertado con appendChild o previamente creando un elemento con document.createElement
- Cuidado con olvidar prevenir el default en los eventos submit o click 
- Prioriza el codigo legible y mantenible
- Prioriza que el codigo sea sencillo de entender 
- Si el agente duda revisa las especificaciones del peoyecto y si no que pregunte al usuario

-------------------------------------------------------------------

## Estructura de archivos 

- Carpeta "tema-visual-base" ( es una maquetacion web de una plantilla o temas visuales de la web )
- Carpeta "dashboard-design" ( es una maquetacion de un panel de administracion o dashborad, contiene unas imagenes con un diseno provisional para el dashboard )
- AGENTS.md
- Carpeta para el proyecto de laravel (usa la estructura de archivos mas adecuada para proyectos de PHP y latravel)


-------------------------------------------------------------

## Fases del desarrollo 

-Estudia las caracteristicas del proyecto 
- Crea la base de datos
- Sigue las fases del desarrollo (especificadas en la seccion de funcionalidades de este fichero AGENTS.md) y para trabajar despues de cada fase para poder probar lo que haz desarrollado, corregir y mejorar algo si es necesario y poder continuar.
- Si crees que se puede optimizar, indicamelo en el plan de implementacion 


-----------------------------------------

## Otras consideraciones

- Guarda el plan de implementacion en un fichero plan-implementacion.md en la raiz del proyecto 
- Guarda las tareas y su estado en un fichero tareas.md en la raiz del proyecto y cada vez que se cumpla una, modificalo 
- Guarda cada uno de los prompts nuevos que haga en un fichero prompts.md en la raiz del proyecto (todos ordenados uno detras de otro dentro del fichero, cada vez que yo haga un prompt aparte guardalo ahi  )
- 


---------------------------

## Modo de implementacion

- Solo codigo, minimos comentarios, el codigo ya debe ser autoexplicativo
- No expliques que hace el codigo en el chat del agente
- Responde en espanol si preguntas, pero en prompts usa Ingles / Espanol libremente
- Si hay ambiguedad asume la decision mas simple que no rompa algo  

