Memoria final de prácticas



PID (16-54): ESTRATEGIAS DE APRENDIZAJE INTERACTIVO MEDIANTE M-LEARNING PARA LA MEJORA DE COMPETENCIAS PROFESIONALES EN CIENCIAS DE LA SALUD






Ignacio Noguerol Sicilia
Grado en Ingeniería Informática
Escuela Técnica Superior de Ingeniería Informática y Telecomunicaciones




Tabla de contenidos

Introducción	2
Descripción de la empresa	2
Trabajo realizado	5
Problema planteado.	5
Solución.	5
Especificación de requisitos:	5
Desarrollo del Modelo de Datos.	6
Desarrollo de la aplicación.	6
Depuración y pruebas.	8
Herramientas utilizadas.	9
Asignaturas útiles para el desempeño de las actividades propuestas.	10
Sistemas de información basados en web:	10
Diseño y desarrollo de sistemas de información:	10
Otras:	11
Bibliografía.	12
Valoración personal del trabajo realizado	13
Conclusiones	13



Introducción
Un grupo de profesores y alumnos de la Facultad de Fisioterapia se propusieron, a final de 2016, hacer un estudio sobre el impacto del llamado “Mobile Learning” en la actitud y desempeño de los alumnos de dicha facultad. Para ello, plantearon la posibilidad de desarrollar una aplicación multiplataforma que permitiera a los alumnos trabajar sobre los contenidos estudiados en el aula de una forma más amena.  

Al ser un proyecto de innovación docente financiado por la Universidad de Granada, y vista la necesidad de contratar a un desarrollador que se hiciera cargo de la app, se dispusieron a contratar a un alumno de la ETSIIT a través del programa de prácticas Ícaro. En el mes de marzo me encomendaron tal tarea y nos pusimos manos a la obra.
 Descripción de la empresa

La Universidad de Granada ha puesto en marcha el plan FIDO 2016-2018 donde se enmarca la convocatoria de Proyectos de Innovación Docente Avanzados con la Dirección de Evaluación y Acreditación de la Agencia Andaluza del Conocimiento como responsable de la evaluación de los mismos. 
En el marco de estos proyectos, el Centro de Promoción de Empleo y Prácticas supone un punto de encuentro entre la Universidad y la sociedad en materia de empleo, facilitando el primer contacto del alumnado con el mundo laboral.
 
PID (16-54): ESTRATEGIAS DE APRENDIZAJE INTERACTIVO MEDIANTE M-LEARNING PARA LA MEJORA DE COMPETENCIAS PROFESIONALES EN CIENCIAS DE LA SALUD

En el entorno del aprendizaje de la Educación Superior y del denominado “trabajo autónomo del alumnado”, la tecnología móvil está cada vez más presente debido a la masificación de los dispositivos móviles y al desarrollo de las altas velocidades de transmisión de datos, lo que proporciona en la actualidad la posibilidad de poder acceder en tiempo real a una gran cantidad de información.

El m-learning se define como la habilidad de acceder a los recursos educativos, las herramientas y materias utilizando un dispositivo móvil en cualquier momento y en cualquier lugar. Considerando las ventajas que aporta esta tecnología, el m-learning puede ser una opción real al método tradicional de enseñanza-aprendizaje fomentando la participación activa del alumnado en su propio proceso formativo. 
Por ello, este proyecto de innovación docente persigue evaluar la eficacia y el uso de una aplicación móvil como estrategia de aprendizaje complementaria en formato interactivo para la adquisición de competencias profesionales en Ciencias de la Salud.

Desde hace bastantes años, se está hablando de la necesidad de una participación activa del alumnado en su propio aprendizaje, sin embargo, la realidad hoy en día es que el método tradicional unidireccional de enseñanza-aprendizaje es el que rige el modelo educativo en las aulas. Las cifras muestran que la motivación del alumnado es baja y que la adquisición de aprendizajes duraderos sigue siendo una debilidad del sistema, lo que nos sitúa a la cola de la Comunidad Europea. 
En este contexto, es necesario un análisis propio de un método interactivo de aprendizaje a través del m-learning, sustentado en la experiencia previa del grupo en este tipo de tecnologías docentes. Importante también es hacer frente a la “resistencia tecnológica” tan presente en la enseñanza universitaria, principalmente por parte de los docentes. Al mismo tiempo, la incorporación del bilingüismo a la aplicación móvil es una estrategia que está en consonancia con la apuesta bilingüe del Departamento de Fisioterapia de la Universidad de Granada en el que se desarrolla el proyecto.

La Universidad de Granada, a través de la creación de la Unidad de Calidad, Innovación y Prospectiva (ACG98/2 – BOUGR nº 98), “promueve la innovación y apoya el avance hacia la virtualización e internacionalización de la docencia universitaria como estrategias de mejora”. En este sentido, el presente proyecto de innovación docente pretende abarcar estos tres pilares de excelencia universitaria: innovación, a través del desarrollo de una nueva experiencia de enseñanza-aprendizaje basada en la trayectoria docente y las deficiencias detectadas por el equipo de trabajo; virtualización, a través del desarrollo de una aplicación móvil que permita un aprendizaje ubicuo; e internacionalización, a través de la adaptación del material docente generado por el proyecto en un idioma extendido a nivel mundial.

Por otro lado, la Universidad de Granada, tal y como indica en documentos normativos internos como el NRE70/12b, apuesta por el desarrollo de software móvil libre, aspecto indudablemente transferible no solo al campo de la difusión de información, sino también al de la docencia. Por este motivo, el equipo de trabajo está comprometido con la aplicabilidad de las nuevas tecnologías en este ámbito, así como en el asegurar la transferencia y difusión libre y abierta de los productos generados en dicho proyecto.

Por último, el proyecto puede enmarcarse dentro de los objetivos principales de innovación en docencia del Marco Europeo de Investigación e Innovación de la Unión Europea (Horizonte 2020) y de la European Research Council (ERC), apoyando y asegurando las “e-infraestructuras” necesarias para innovar en docencia, accesibles a toda Europa.
 
MIEMBROS

El  amplio currículum docente como equipo de trabajo liderando otros proyectos de innovación docente en convocatorias anteriores (PID 08-187,  09-177, 09-157, 10-201, 10-03, 11-311, 11-160, 12-158, 13-169, 13-86, 14-56) y numerosas publicaciones en revistas indexadas en JCR (Fernández-Lao C, Cantarero-Villanueva I, Galiano-Castillo N, Caro-Morán E, Díaz-Rodríguez L, Arroyo-Morales M. The effectiveness of a mobile application for the development of palpation and ultrasound imaging skills to supplement the traditional learning of physiotherapy students. BMC Med Educ. 2016 Oct 19;16(1):274; Cantarero-Villanueva I, Fernández-Lao C, Galiano-Castillo N, Castro-Martín E, Díaz-Rodríguez L, Arroyo-Morales M. Evaluation of e-learning as an adjunctive method for the acquisition of skills in bony landmark palpation and muscular
ultrasound examination in the lumbopelvic region: a controlled study. J Manipulative Physiol Ther. 2012 Nov-Dec;35(9):727-34; Arroyo-Morales M, Cantarero-Villanueva I, Fernández-Lao C, Guirao-Piñeyro M, Castro-Martín E, Díaz-Rodríguez L. A blended learning approach to palpation and ultrasound imaging skills through supplementation of traditional classroom teaching with an e-learning package. Man Ther. 2012 Oct;17(5):474-8) avalan el potencial de este equipo humano.

 Trabajo realizado
 Problema planteado.

Se plantea el diseño y desarrollo de un sistema que permita el aprendizaje interactivo a los alumnos de Fisioterapia y Terapia Ocupacional de la Universidad de Granada. 

Se lleva a cabo una primera reunión en la que los miembros del proyecto describen algunas ideas y se discuten con el fin de elegir el tipo de sistema a desarrollar. Algunas de estas ideas son:

Página web orientada a móviles
Aplicación Android.

Se elige el desarrollo de una aplicación android pero, debido a que hay alumnos con terminales iOS, comento la opción de  desarrollar una aplicación híbrida capaz de ejecutarse tanto en Android como en iOS. 
Solución.
Una vez se ha elegido el tipo de solución que se debe desarrollar, dividimos el desarrollo de la misma en 4 etapas:
Especificación de requisitos: 

Durante las 3 primeras semanas se llevan a cabo una serie de reuniones en las que se establecen los requisitos funciones y no funcionales, y se discute el diseño de la app a partir de unos mock ups como los siguientes: 














Antes de pasar a la siguiente etapa se validan los diseños presentados y el listado de requisitos obtenido. 
Desarrollo del Modelo de Datos. 

Una vez establecidos los requisitos del sistema, durante 2 semanas, se estudia y desarrolla el modelo de datos.  Para ellos, nos decantamos por una base de datos no relacional y elegimos la Realtime Database de Firebase.  Los diferentes objetos que forman el modelo de datos son: 

Usuarios:
Email.
Grado (Fisioterapia o Terapia Ocupacional).
Nombre.
Nick.
Puntos.
Jugadas.
Fecha.
Modalidad.
Número de pregunta.
Número de tema.
Resultado.
Usuario
Modalidad 1.
Modalidad 2.
Modalidad 3.
Modalidad 4.
Modalidad 5.
Modalidad 6. 

Las jugadas representan cada vez que un usuario completa una jugada de alguna de las 6 modalidades. La información guardada en cada una servirá para realizar un estudio de la efectividad de la aplicación. Los nombres de las modalidades se deciden al final del desarrollo y no son importantes para el modelo de datos. 
Desarrollo de la aplicación. 

Durante 8 semanas se lleva a cabo el desarrollo tanto de la aplicación utilizando el framework elegido como de la base de datos en tiempo real de Firebase. 
En primer lugar, se diseñan las diferentes vistas que formarán la aplicación. En total se diseñan 11 vistas diferentes: la pantalla de inicio, el menú, la pantalla principal, el ranking, la pantalla de ayuda y una por cada modalidad. A continuación se muestran dos de las vistas diseñadas. 


Una vez desarrolladas las vistas, se diseña el controlador de cada una de ellas. Para ello, se desarrolla la lógica del juego de cada una de las modalidades tomando datos de prueba, ya que en ese punto no había conexión con la base de datos. 

Algunas modalidades son fáciles de implementar y se desarrollan y prueban en una jornada, pero para otras habrá que realizar varios planteamientos hasta conseguir implementar la solución correcta. 
También se implementa el sistema de inicio de sesión de usuarios basado en la plataforma de autenticación Firebase Authenticator. 

Por último, una vez implementadas las vistas y los controladores, se implementa el modelo de datos desarrollado previamente y se modifican los diferentes controladores para que sean capaz tanto de leer la información de cada prueba de la base de datos  como de actualizar la información después de cada jugada. 
Esto plantea algunas dificultades debido al desconocimiento de la plataforma, pero se solventa después de unos días de estudio de otras soluciones obtenidas a través de internet. 

Durante todo el desarrollo algunos miembros del equipo tiene acceso a la app para evaluar el progreso y proponer algunas mejoras/cambios, así como validar cada elemento implementado. 
Depuración y pruebas.

Durante las últimas semanas  se realizan las primeras compilaciones para ambas plataformas y se distribuyen en fase beta para que todo los miembros del equipo las prueben y se descubran errores y mejoras de última hora. 
Se distribuyen un total de 13 versiones beta en las que se corrigen múltiples errores no descubiertos hasta el momento. 

Durante esta fase se realiza también un rediseño estético de la aplicación, así como del icono, para darle un estilo más sobrio y profesional. A continuación se muestran algunas capturas de interfaz final. 

 Herramientas utilizadas.
Ionic e Ionic Creator

Después de hacer un estudio detallado de los diferentes frameworks disponibles, se elige Ionic y la herramienta Ionic Creator por sus características y facilidades a la hora de desarrollar la app, lo que permitirá desarrollar la app en menos tiempo y ajustarse al calendario del proyecto. 

La herramiento Ionic Creator consta de un sistema de edición de interfaces de usuario basado en “drag and drop” de elementos de una biblioteca (permite editarlos con código HTML y CSS en caso de querer ajustarlos a las necesidades del desarrollador. 
Además, hace uso del patrón Modelo-Vista-Controlador, el lenguaje JavaScript y Angular JS para la comunicación entre el Controlador y la Vista. 




Firebase Authentication

Firebase authenticator ha sido el servidor utilizado como proveedor de backend de autenticación. Su precio, integración con Ionic a partir de una API en JavaScript y facilidad de uso han sido los motivos que nos han llevado a elegirlo, descartando Ionic Auth y otros servicios similares. 

Durante la fase de implantación se crea un usuario por alumno con una contraseña por defecto. Por tanto, una vez que el alumno ha accedido a la aplicación se le aconseja cambiar la contraseña utilizando el botón diseño a tal efecto en la pestaña de ayuda. 

Firebase Realtime Database

La base de datos en tiempo real de Firebase tiene una serie de características por las que ha sido elegida frente a otras soluciones:

Tiempo Real: en lugar de solicitudes típicas de HTTP, Firebase Realtime Database usa la sincronización de datos (cada vez que los datos cambian, los dispositivos conectados reciben esa actualización en milisegundos). Proporciona experiencias colaborativas y envolventes sin pensar en el código de red.

Sin conexión: las apps que lo utilizan continúan respondiendo, incluso sin conexión, dado que el SDK de Firebase Realtime Database hace que los datos persistan en el disco. Cuando se restablece la conexión, el dispositivo cliente recibe los cambios que faltaban y los sincroniza con el estado actual del servidor.

 Asignaturas útiles para el desempeño de las actividades propuestas.

Los conocimiento desarrollados en algunas asignaturas a lo largo de mis estudios de grado han sido de gran ayuda para el desarrollo de estas prácticas. Describo las más relevantes:
Sistemas de información basados en web:

En esta asignaturas aprendimos los fundamentos de los sistemas basados en web. Trabajamos con HTML, CSS y Javascript, así como con el patrón de diseño Modelo-Vista-Controlador. Todos estos elementos han sido los más utilizados a lo largo del desarrollo de la aplicación, por lo que me habría resultado muy difícil llevar a cabo el proyecto sin haberla cursado. 
Diseño y desarrollo de sistemas de información: 

Uno de los elementos más importantes de la solución desarrollada es el modelo de datos, ya que sobre él se realizarán los estudios pertinentes a la hora de publicar los resultados obtenidos.  Por tanto, DDSI me dió los conocimientos necesarios para estudiar y estructuras los datos acorde con las necesidades del cliente. 
Otras:

Otras asignaturas útiles han sido:

Desarrollo de software.
Diseño de interfaces de usuario. 
Fundamentos de bases de datos.
Fundamentos de ingeniería del software.
Programación y diseño orientado a objetos.




 
 Bibliografía.

“AngularJS - Superheroic JavaScript MVW Framework,” AngularJS - Superheroic JavaScript MVW Framework. [Online]. Available: https://angularjs.org/.
“Build amazing mobile apps, faster.,” Ionic Creator - Rapid Mobile App Builder. [Online]. Available: http://ionicframework.com/products/creator.
“Firebase Authentication  |  Firebase,” Google. [Online]. Available: https://firebase.google.com/docs/auth/?hl=es-419.
“Firebase Realtime Database  |  Firebase,” Google. [Online]. Available: https://firebase.google.com/docs/database/?hl=es-419.
Ionicframework, “Build Amazing Native Apps and Progressive Web Apps with Ionic Framework and Angular,” Ionic Framework. [Online]. Available: https://ionicframework.com/.

 Valoración personal del trabajo realizado

Durante estas prácticas he realizado múltiples tareas por primera vez. 

He lidiado con un cliente que no tiene claro qué quiere obtener.
He generado y validado el análisis realizado a partir de las primeras reuniones.
He realizado el diseño validado a partir de lo que exigía el cliente.
He desarrollado una aplicación móvil multiplataforma. 
He diseñado y gestionado una base de datos con usuarios reales.
He liberado la aplicación tanto en la tienda de aplicaciones de iOS como en la de Android. 

Por todo esto, puedo afirmar que la experiencia obtenido es, seguramente, muy valiosa y me permite enfrentarme a futuros proyectos con mayor confianza. 
 Conclusiones

Cuando acabó la primera entrevista antes de ser elegido para el proyecto, tenía muchas dudas sobre mis capacidades para llevarlo a cabo, ya que no tenía experiencia alguna en muchos de los aspectos que solicitaban. Después de estos meses de intenso trabajo, no sin dificultades, he podido demostrarme, a mí mismo, todas esas capacidades que se atribuyen a un Graduado en Ingeniería Informática y de las que no tenía prueba alguna antes de realizar estas prácticas. 

Creo que la experiencia es un buen final para los años de universidad y que deberían ser obligatorios para todos.  En estos momentos desarrollo mis segundas prácticas de empresa y sigo aprendiendo y acumulando experiencia para el futuro. 
