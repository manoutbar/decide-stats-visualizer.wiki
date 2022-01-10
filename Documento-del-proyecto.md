# Documento del proyecto.
## Indicadores del proyecto
<table>
  <thead>
    <tr>
      <th>Miembro del equipo</th>
      <th>Horas</th>
      <th>Commits</th>
      <th>LoC</th>
      <th>Test</th>
      <th>Issues</th>
      <th>Incremento</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
      <a href="https://github.com/manoutbar">Outeiriño Barneto, Manuel</a>
      </td>
      <td>76</td>
      <td>42</td>
      <td>13.633</td>
      <td>12</td>
      <td>13</td>
      <td>Despliegue, Entorno y REACT</td>
    </tr>
    <tr>
      <td>
      <a href="https://github.com/carcardia">Carrasco Díaz, Carolina</a>
      </td>
      <td>36</td>
      <td>8</td>
      <td>318</td>
      <td>3</td>
      <td>4</td>
      <td>Vista detalle: gráfico</td>
    </tr>
    <tr>
      <td>
      <a href="https://github.com/educielan">Ciezar Lanza, Eduardo</a>
      </td>
      <td>38</td>
      <td>2</td>
      <td>322</td>
      <td>3</td>
      <td>3</td>
      <td>Vista detalle: mapeo, detalles, gráfico</td>
    </tr>
    <tr>
      <td>
      <a href="https://github.com/fermadrod">Madroñal Rodriguez, Fernando</a>
      </td>
      <td>43</td>
      <td>8</td>
      <td>216</td>
      <td>5</td>
      <td>3</td>
      <td>Paginación</td>
    </tr>
    <tr>
      <td>
      <a href="https://github.com/marpedrod3"> Pedráz Rodríguez, Maria Isabel</a>
      </td>
      <td>36</td>
      <td>8</td>
      <td>318</td>
      <td>3</td>
      <td>4</td>
      <td>Vista detalle: gráfico</td>
    </tr>
</table>


## Integración con otros equipos
Nuestro equipo se ha intentado integrar con otro equipo de desarrollo, llamado Decide-Part-Torreon. Intentando en todo momento que la dinámica entre los dos grupos de trabajo haya sido buena, pero por problemas de incompatibilidades la integración ha sido menor a la esperada inicialmente. 

# Resumen ejecutivo.
La finalidad de este proyecto es la mejora e incrementación de las funcionalidades de la plataforma de votos electrónica Decide. 

Dentro de los distintos módulos que ofrece Decide (autenticación, censo, votación, cabina de votación, almacenamiento de votos, recuento/MixNet, Post-procesado, visualización de resultados), nuestro equipo ha tenido como objetivo principal el ofrecer funcionalidades nuevas al módulo de visualización. 

El procedimiento de visualización de los datos de las votaciones consiste en mostrar la información en tiempo real de estas detalladamente incluyendo gráficos. Nos hemos organizado de tal forma en la que se propone una primera visualización que muestra un listado y varias gráficas, y otra propuesta en la que se expone, de forma más detallada, la información de una votación en concreto. Teniendo en cuenta estas dos propuestas la estructura a seguir durante el desarrollo del trabajo ha sido de la siguiente forma:

Una página que muestra el listado de todas las votaciones creadas con sus respectivos estados (empezada, no empezada, finalizada) junto con una gráfica que presenta el porcentaje de las votaciones según los estados en los que se encuentran. También se indica en otra gráfica distinta los estados de las diferentes votaciones en una gráfica temporal de fechas.

La segunda página muestra en detalle más información de una votación seleccionada. Se dispone de una gráfica que muestra el recuento y número de votos que se ha optado por cada opción disponible de la votación.

Cada integrante del grupo se ha focalizado más en una parte distinta, para repartir equitativamente las labores del proyecto.
Por último a comentar, se ha utilizado como tecnología principal React una librería open source de Javascript con la cual hemos logrado desarrollar la interfaz de usuario a satisfacer


## Descripción del sistema.
El sistema ha sido desarrollado haciendo uso de la tecnología React. 
 Hemos optado por esta tecnología por simplicidad: nuestro proyecto se basa en html css y javascript y puestos a aprender un lenguaje optamos por una tecnología que simplifica (react vs django)
 
El lenguaje JSX es una extensión de JavaScript, para ser utilizado con la librería React. Permite describir cómo debe ser la interfaz de usuario.
 
La arquitectura del proyecto está orientada a componentes y hemos dividido la complejidad del proyecto en distintas partes:
 
Un directorio componentes: todos los componentes de la aplicación (listado y resumen)
Los componentes implementados son los siguientes:
BarChart: permite crear un gráfico de barras
DateRangePicker: Permite elegir un rango de fechas.
DoughnutChart: Contiene lo necesario para crear un gráfico en forma de donut (similar al de tarta)
NavBar: configura la barra de navegación
TimelineChart: Contiene lo necesario para crear un gráfico temporal
 
 
Un directorio de páginas: layouts de landing principales accesibles mediante URL:
 Se ha creado VotingDetailPage. Contiene el index.js y el style.module.scss, que permite gestionar los detalles de la página que describe cada una de las votaciones.
Se ha creado también VotingListPage. Contiene el index.js y style.module.scss, que permite gestionar los detalles de la página que describe el listado de votaciones.
Un directorio de enrutamiento donde se definen las rutas de la aplicación y su componente de visualización directa. Se ha utilizado React Router DOM, lo que permite implementar un routing dinámico en una página web.
Un directorio de dominio: hemos agrupado todo el negocio de la aplicación dentro de un directorio que se divide en modelo y servicio. 
En el directorio “domain” se han establecido “modelos” y “servicios”. Dentro de cada uno están los diferentes modelos y servicios utilizados a la hora de desarrollar el proyecto.
Un directorio de infraestructura donde incluímos clases de utilidad y lógica común para toda la aplicación
El punto de entrada de la aplicación será el componente App.jsx
La compilación del proyecto la realizamos a través de la librería react-scripts (build) npm run build
Los tests a través de la librería react-scripts (test) npm test: esta librería nos permite incluir directamente todos los tests al script principal añadiendo un directorio __test__ en cualquier ubicación. En nuestro caso hemos establecido directorios de test a nivel de cada componente individual, servicio, modelo y repositorio
Estos tests se centran en tests unitarios y hacen uso de la librería Jest apoyándose en un complemento @testing-library-react para poder testear los componentes en lenguaje JSX (lenguage propio de react)
El entorno de desarrollo lo levantamos a través de Docker. Este script hace uso de nuevo de la librería react-scripts para levantar un servidor de desarrollo haciendo uso de Webpack (ver webpack-dev-server)


Respecto a la ejecución del script del testing se ejecutará el siguiente comando desde el módulo decide-stats-visualizer: docker exec -it decide-stats-visualizer /bin/sh
Una vez dentro se aplica el comando: npm test
Así se ejecutarán los test previamente realizados.

Para llevar a cabo la compilación del proyecto, nos tendremos que conectar de nuevo a la máquina de docker a través de:
docker exec -it decide-stats-visualizer /bin/sh

Una vez conectados ejecutamos el comando: npm run build
Los minificados estarán disponibles en el directorio "build".

## Visión global del proceso de desarrollo.
Para gestionar la organización del trabajo, elegimos un Project Manager entre los
miembros del grupo, aunque el liderazgo recaía entre todos los miembros del equipo, sí que este tenía un papel crucial (debido a su experiencia como programador senior) además de revisar y supervisar el trabajo realizado. 
Así como, si fuera necesario, asignar tareas a otros integrantes del equipo.

En cuanto a la herramienta utilizadas durante el desarrollo de este proyecto, hemos utilizado: 

 Travis CI: el cual es un servicio de integración continua que se encarga
de probar las funcionalidades y pruebas de nuestro proyecto que se encuentra alojado en
nuestro propio repositorio de GitHub. Realiza un conjunto de scripts y comandos cada vez
que se actualiza cualquier rama de nuestro proyecto (pull request y merge a MASTER) del repositorio con el fin de comprobar el funcionamiento general, para asegurar que no se suba una versión a GitHub que tenga errores.

Codacy: la cual hemos utilizado para llevar a cabo un análisis continuo del código y del estado de las pruebas,que previamente habíamos vinculado a nuestro repositorio de GitHub y el cual analiza cada una de las ramas cada vez que se realice un pull-request. Nos permite valorar la calidad de nuestro código fuente.  

Una vez que Travis CI ha ejecutado los scripts correctamente, el proceso de Travis continúa
para desplegar el código en la siguiente herramienta: 

 Heroku, concretamente desplegamos nuestro proyecto ubicado en nuestra rama master, con el fin de desplegar la aplicación decide en la nube y pueda ser usado de manera pública.

Para el seguimiento de las horas invertidas en el trabajo individual de cada miembro del equipo, así como para contabilizar las horas destinadas al proyecto en las reuniones que tuvieran lugar, hemos utilizado la herramienta Clockify, que funciona como un contador de tiempo en el que podemos tener una visión global e individual del tiempo invertido por cada miembro así como las tareas que han llevado más horas de trabajo. 

En cuanto a la gestión de todo lo anterior para llevar a cabo una buena organización, ha sido esencial mantener una buena comunicación como equipo, para ello hemos utilizado principalmente el canal de comunicación de Discord, en el cual nos creamos un servidor como grupo y manteníamos reuniones telemáticas (debido a la pandemia actual y al periodo vacacional de navidades ha sido imposible reunirnos de manera presencial) así como hicimos uso de los canales de texto para compartir todo tipo de documentación o enlaces que fueran necesarios. Además este grupo de comunicación era también el usado para trabajar de manera conjunta en aquellas tareas que implican a más de un miembro del equipo y por medio de compartir pantalla hacía más ameno el trabajo en equipo de manera remota. 

En esta plataforma de Discord, realizamos distintos reuniones de tipo: 

Reuniones de planificación: en las cuales organizamos las tareas a realizar, la asignación de las mismas a cada miembro del equipo,Este tipo de reuniones solíamos realizarlas con una periodicidad de cada 15 días o coincidía al empiece de cada de planificación por cada sprint/milestone.

Reuniones de seguimiento: se comenta el trabajo realizado por cada miembro actualmente y lo que queda por realizar. Además aprovechamos este tipo de reuniones para la  revisión de las tareas pendientes o simplemente para ver conocer en todo momento la evolución del proyecto o resolver cualquier tipo de incidencias de estas reuniones entre todos los miembros del equipo. Así como resolución de dudas s dudas y dificultades. Normalmente veníamos haciendo unas reuniones de este tipo cada vez que había avances en el proyecto para llevar un seguimiento adecuado. Dichas reuniones nos llevaban a más de 1h y es por ello que las realizamos en fines de semana dado que el 80% de los miembros del equipo, se encuentra actualmente trabajando. 

Reuniones de revisión y retrospectiva: el Project Manager se encarga de revisar el trabajo realizado y se lleva a cabo una sesión de retrospectiva, en la cual se van comentando los aspectos positivos y mejorables del mismo. Dichas reuniones no teníamos una fecha marcada, sino cuando el Project Manager creía oportuno que era necesario dejar algunos conceptos claves de manera clara. 



Además, de Discord, hemos usado la plataforma WhatsApp para coordinar las fechas de las reuniones a través de Discord y para comentar pequeños cambios realizados o pequeñas incidencias que no requerían la reunión de todos los miembros sino que eran pequeñas dudas a comentar o resolver de manera puntual. 

Para la realización de la documentación así como la gestión de todos los entregables y formularios, hemos utilizado la herramienta Google Drive, que nos permite subir los archivos a una carpeta compartida para el equipo. Ya que esta plataforma permite modificar de forma síncrona el mismo archivo a todos los miembros del equipo, siendo muy fácil el trabajo equipo y aumentando así la productividad del equipo y evitando posibles errores y solapamientos con las distintas versiones que tengan los
documentos. Además utilizamos esta plataforma para compartir apuntes y anotaciones realizadas en clase y laboratorios de la asignatura. Así como cualquier otro material que pudiera servir de interés para el equipo. En esta plataforma, subimos la plantilla de la documentación en la que hemos redactado todos los distintos apartados, repartidos equitativamente entre todos los miembros del grupo.

Por último mencionar la herramienta clave de todo el trabajo dado que nos permite trabajar y compartir código de manera remota aportándonos todo tipo de facilidades: 

 Github como sistema de control de versiones para albergar el repositorio y
registrar los cambios que se hacen en código. De esta manera, esta herramienta nos proporciona tener control de los commits que nos permite saber el avance de cada miembro en el proyecto y además trabajar de forma simultánea sin ningún problema de solapamientos. 

Para organizarnos correctamente, creamos una rama personal  por cada miembro del
grupo a partir de la rama master, para que cada miembro pudiera subir su trabajo y sus cambios sin problemas ni conflictos con los cambios de otro compañero. Y una vez finalizadas todas las tareas y supervisadas por el Project Manager del equipo (a partir de una Pull Request), todas estas son unificadas en la rama Master. Posteriormente se pasa a comprobar que la aplicación funciona correctamente y que  no se localicen errores. Una vez esté todo satisfactorio, se fusiona con la rama master. 

En el caso de que se produjeran fallos de mucha gravedad y complejidad, se solucionarían. Y se llevaría a cabo un proceso de incidencia: 

1. Procederemos a la creación de la  incidencia en Github, a la cual se le asignan las etiquetas correspondientes, los puntos de estimación y el milestone al que pertenece y se
le asigna a un miembro del equipo, que será el Problem-Solver de la
incidencia.

2. Una vez se empieza a trabajar con la incidencia, colocamos esa incidencia en la
columna In Progress del tablero de Issues. Y una vez finalizado el desarrollo de la
incidencia (Done) , la incidencia pasará a la columna In review, a la espera de supervisión. En caso de haber realizado una incidencia de tipo ‘documentación’, de igual manera, se deberá pasar a la columna In Reviewed todas estas serán revisadas bien por otro compañero o por el propio Project Manager del equipo. 
Una vez que la incidencia haya sido revisada y aprobada por dicho miembro, la tarea se deberá pasar a la columna Closed. 

De haberse realizado una incidencia de tipo documentación, el proceso habrá finalizado, sin
necesidad de realizar los siguientes puntos del proceso. 

En caso de que la incidencia afecte al código del proyecto, se realizará un commit de la rama en la
que se ha trabajado, creando un pull-request y haciendo merge a la rama de
desarrollo general. Si el merge ha sido exitoso, se pasará la incidencia a la columna Closed.

3. Estando los cambios individuales compartidos en una misma rama de desarrollo,
se comunicará al resto del equipo el cambio realizado y ya implementado en la
rama de desarrollo. Con la mayor brevedad posible, todos los miembros del
equipo tendrán que comprobar el funcionamiento del sistema. En caso de
encontrar algún bug o incongruencia, se comunicará al equipo y se creará una
incidencia de tipo bug

4. Se repiten los apartados 1, 2 y 3 para la realización de los tests asociados a los
incrementos funcionales, en caso de que sean necesarios.

Por último, una vez implementados todos los cambios y comprobado el correcto
funcionamiento, todo quedará perfectamente atado a  la rama master para
cerrar el proyecto.




## Entorno de desarrollo.

Para conseguir y llevar a cabo el proyecto, todos los miembros tuvieron varias alternativas, pero se decidió por unanimidad utilizar Visual Studio Code, en concreto la versión 1.61.2 en los equipos.
El despliegue como tal ha sido gestionado de varias formas, ya que dos de los integrantes han usado MacOS 12.1, el resto de los integrantes han usado Ubuntu, con la versión 20.04.3 LTS ambos tienen incorporados gestión por SSH en los terminales.

Para desplegar la aplicación deberemos tener instalado Ubuntu o MacOS en el caso de tenerlo y se deben cumplir una serie de requisitos y pasos para que funcione de forma correcta, o en el caso de ser necesario una máquina virtual donde ejecutar Ubuntu.

Hemos utilizado Visual Studio Code para la implementación de las funcionalidades y el desarrollo del proyecto.
Debemos tener instalado Docker para que se ejecute Decide y Decide-Stats-Visualizer.

Visual Studio Code: https://code.visualstudio.com
Ubuntu: https://ubuntu.com/download
VirtualBox:  https://www.virtualbox.org
Docker: https://www.docker.com

Cómo Comenzar:
1- Configuraremos el reenvío de puertos. Añadiremos una regla de reenvío de puertos, con el puerto 3000 y 8000.
2- Hacemos un git clone desde la terminal a git clone https://github.com/manoutbar/decide-stats-visualizer.git
y hacemos además otro  git clone -b visualizer https://github.com/Decide-torreon/decide.git
3- Desde la terminal entramos al directorio creado, entramos a la carpeta decide y una vez allí nos metemos en la carpeta docker. 
4- Una vez dentro de la carpeta docker ejecutamos el siguiente comando: docker build -t decide_nginx -f Dockerfile-nginx . 
Esperamos que se complete el build sin errores.
5- Una vez terminado el proceso hacemos cd .. para volver a la carpeta anterior y desde allí ejecutamos el siguiente comando: docker-compose up
Esperamos a que se complete el proceso.
6- Para crear por primera vez un usuario admin en la terminal estando en la carpeta de decide ejecutamos el siguiente comando: docker exec -it $(docker ps -q -f name=decide_web) /bin/sh
y luego en ejecutamos en /app/decide # ./manage.py createsuperuser
Nos pedira una serie de datos, teniendo que introducir como usuario: admin y contraseña pondremos strongadmin, adicional a esto también nos pedirá que se introduzca un correo electrónico.
Una vez realizados los siguientes procesos deberemos hacer un exit en la consola.
Este apartado solo se tendrá que realizar la primera vez que se realice el despliegue, no siendo necesario para futuros despliegues en la misma máquina.
7- Abrimos una nueva ventana en la terminal y desde el directorio entramos en la carpeta decide-stats-visualizer.
8-Una vez dentro de decide-stats-visualizer procederemos a montar la imagen ejecutando el siguiente comando: sh docker-build.sh   Con ello se montará la imagen.
9-Una vez la imagen ha sido montada y desde la misma ventana procederemos a lanzar el contenedor de docker con el siguiente comando desde la terminal:  sh docker-run.sh

Con ello ya habríamos realizado el despliegue de decide y de decide stats visualizer corriendo estos en docker, estando la aplicación lista para su uso y desplegado, siendo accesible desde la dirección http://localhost:8000/admin . Ahí, podremos entrar con el usuario creado anteriormente (Usuario: admin, Contraseña:strongadmin) o con otro usuario que hayamos creado.

Adicional a esto al haber desplegado también Decide-Stats-Visualizer este también será accesible desde la  la dirección http://localhost:3000 donde se mostrarán las votaciones con su detalle, una paginación acorde al número total de votaciones y una gráfica en tiempo real que funciona usando un módulo de react incorporado.

Por otro lado, la aplicación como hemos dicho la desplegamos únicamente con Docker, que automatiza el despliegue de aplicaciones dentro de los contenedores de software.. Aprendimos a desplegar la aplicación con Docker en la práctica 4 (Despliegue de aplicaciones: Contenedores).
Para poder hacerlo podemos instalarlo directamente desde la web de docker indicada anteriormente, pero si queremos realizarlo desde la terminal, previamente deberemos realizar su instalación siguiendo los siguientes pasos:
1- Desinstalamos las versiones antiguas: sudo apt-get remove docker docker-engine
docker.io containerd runc
2- Hacemos sudo apt-get update
3- Instalamos las dependencias: sudo apt-get install \
apt-transport-https \
ca-certificates \
curl \
gnupg-agent \
software-properties-common
4- Nos instalamos la llave: curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
5- Añadimos el repositorio: sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"
6- Realizamos un  sudo apt-get update

7- Instalamos Docker: sudo apt-get install docker-ce docker-ce-cli containerd.io
8-  Instalamos Docker-compose con : sudo apt-get install docker-compose
9-A continuación añadimos el usuario a docker: sudo usermod -aG docker $USER




## Ejercicio propuesta de cambio.

Para hacer cualquier cambio que queramos realizar deberemos seguir los siguientes pasos:

1. El primer paso a realizar es la creación de incidencia en GitHub. Debemos
detallar en qué consiste en la descripción, asignar a los miembros responsables de dicha tarea y añadir las etiquetas pertinentes.

2. Tras esto, la persona asignada a la incidencia creará la rama en la que trabajar
a raíz de Máster. Podemos crear la rama desde la consola con el comando git checkout o desde la propia página de GitHub de manera manual.
 
3. El siguiente paso a realizar es el desarrollo de la implementación. Para ello se trabajará en el entorno hasta que se comprueben que los cambios realizados han sido satisfactorios. Para trabajar en la rama, realizamos un pull para tenerla actualizada con las últimas versiones del repositorio. Una vez terminada la implementación, se hará un commit y un push, para observar los cambios aplicados en el repositorio remoto. Es entonces cuando ya podemos pasar nuestra incidencia a la columna Done.

4. Una vez subido, Travis ejecutará automáticamente todos los test y se deberá
comprobar que los tests han pasado correctamente.

5. Se comprueba que no hayan surgido conflictos y en el caso de que los hubiera solventamos el error.

6. Se comprueba que Travis no haya detectado errores en la rama Master al
actualizarla con los nuevos datos añadidos.

7. Nuestro siguiente paso es comprobar la calidad de código con Codacy. Aquí
nos cercioramos de que se cumplen los valores mostrados. En el caso de no
cumplir con los criterios establecidos, debemos remediar los errores y
comprobar nuevamente la cobertura de código.

8. Tras esto se procede al pull-request a la rama Master de decide-part-
torreon2-postprocesado donde está todo el código funcional y potencialmente
despegado.

9. Y por último, se comprueba que se haya desplegado en Heroku
adecuadamente.



## Conclusiones y trabajo futuro.
Trabajar con la aplicación de Decide ha sido una experiencia enriquecedora a nivel profesional que nos ha ayudado a poner en práctica las técnicas para gestionar la configuración del proyecto de todo lo que vemos en las sesiones de teoría.

Sin embargo, para aprender a gestionar esta configuración, hemos tenido que usar la
aplicación Decide, que usa el framework Django, lo que nos ha supuesto un pequeño  sobreesfuerzo a la hora de invertir una gran cantidad de tiempo investigando en su uso y desarrollo. 

También pensamos que la carga de trabajo de la asignatura se centra al final y debería
estar más repartida.

Por otro lado, pensamos que es esta es una asignatura de las más útiles, ya que en la carrera se nos enseña mayoritariamente a programar, pero se deja un poco de lado esta gestión de la aplicación que tanto se pide en el mercado laboral en los puestos de ‘devops’. 
Ejemplo de ello el Project Manager del equipo, cuyo día a día en su trabajo consiste en hacer una parte de lo que aquí aprendemos. 

Además, aprendemos también al manejo y uso de nuevas herramientas pensamos que nos beneficia enormemente a la hora de realizar otras aplicaciones, ya que nos ahorrará problemas y facilitará la detección

