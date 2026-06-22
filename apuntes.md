SDD = Spec Driven Development
Primero definimos exactamente que debe hacer un sistema / app / funcionalidad y luego el agente escribe el codigo 

Como trabajar  con los modelos de IA, cual usar y  para que usarlos 
- Planes de implementacion: Opus 
- Tareas complejas, largas o muchas seguidas: Opus 
- Pocas tareas muy simples, esteticas o repetitivas simples: Haiku
- Pocas tareas sencillas o de dificultad mediana: Sonnet
- 1 funcionalidad mediana: Sonnet
- Explicaciones: Sonnet o Pro 4



Trucos para ahorrar tokens y creditos  en agentes de ia:
- Git entre specs, features  y entre fases  para no recargar el contexto en caso de caos 
- Usar el mismo chat (siempre que se pueda)
- Compactar el chat
- Crear un fichero map.md (con esto ya sabe donde estan ubicados los ficheros)
      Genera un MAP.md del proyecto

      Reglas:
         - Explora el repositorio  de forma estructurada 
         - No ingreses en la logica de negocio profunda 
         - Solo identifica estructura, modulos y archivos principales 
         - No modifiques el codigo
         - No hagas refactors
     - A partir de ahora usa MAP.md como referencia principal del proyecto , no realices una exploracion completa del repositorio , salvo que sea estrictamente necesario 
- Usar  un fichero de agentes  para definir todas las specs  del proyecto 
- Usar el modelo adecuado para cada tarea 
- No expliques nada, simplemente avisame cuando  hayas terminado (caveman para claude)


Como hacer un fichero de agentes:
# -> nivel de sistema (documento completo)
## -> feature, módulos / bloques grandes de funcionalidaes (Autenticacion, Blog, Pacientes, Reservas ,etc)
### -> tarea específica, funcionalidades dentro d eun modulo
bullets -> especificar requisitos concretos

La estructura de un fichero de agentes (AGENTS.md o CLAUDE.md)
Estructura del fichero 


Como funciona el flujo de trabajo con el SDD  y las fases de desarrollo:


Como hacer cambios y modificaciones en un proyecto:




Prompts para exprimir al agente de IA al maximo:



SDD hibrido vs SDD estricto:

SDD hibrido: Mismas reglas del SDD tradicional, combina ingenieria de prompts y vibe coding descriptivo, igualmente poniendo reglas y limites en los prompts e indicaciones en el fichero de agentes. El resultado es identico si explica todo bien. Mas facil y fluido de hacer

SDD estricto: Es una lista de funcionalidades mas concisas o esquematica pero mas ordenadas, a veces quizas con menos contexto de como debe quedar la app, pero si con mas seguridad al nivel de que si y que no puede hacer el agente con el codigo que genere 


La estructura de una SPEC
estructura de specs estricto
## Funcionalidad: Nombre e la feature

### Objetivo: 
Que problema resuelve la funcionalidad

### Entradas
- Campo 1
- Campo 2
- Campo 3 

### Salidas
Resultado esperado

### Reglas
- Restricciones
- Validaciones

### Comportamiento
- Paso 1
- Paso 2
- Paso 3

### Ejemplo de uso 


Diferentes opciones para hacer SDD