El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Tenga en cuenta los siguientes comentarios generales: 

# Apartados del documento

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Albalat Ortiz, Samuel](https://github.com/samalbalat) | 25 | 41 | 927 | 13 | 13 | Filtros avanzados para datasets, Cuentas de desarrollador 
[García Chavero, Adrián](https://github.com/adrgarcha) | 27 | 34 | 2158 | 17 | 13 | Fakenodo, Mejor interfaz de usuario, Mejor motor de búsqueda 
[Jiménez Adorna, Nerea](https://github.com/nerjimado) | 16 | 14 | 370 | 6 | 10 | Filtros avanzados para datasets, Cuentas de desarrollador
[Hidalgo Rodríguez , Álvaro](https://github.com/alvhidrod) | 18 | 17 | 378 | 6 | 10 | Busqueda de modelos avanzado
[Rosado Raya, Santiago](https://github.com/sangros02) | 16 | 14 | 406 | 11 | 9 | View user profile,  Mejor motor de búsqueda, Fakenodo
**TOTAL** | 102  | 120 | 4239 | 53 | 55 | Todos los WI anteriores

Las adiciones de cada miembro al proyecto pueden identificarse [aquí](https://github.com/Mantecao-EGC/mantecao-hub/graphs/contributors), los tests realizados se pueden comprobar en los commits individuales de cada miembro en el primer link que incluimos en commits de cada contribuidor, todos tienen como comienzo de titulo "feat(test)" o en su defecto incluyen la palabra "testing"

Las issues asignadas a cada miembro pueden consultarse [aquí](https://github.com/orgs/Mantecao-EGC/projects/1/views/3) y [aquí](https://github.com/orgs/Mantecao-EGC/projects/2/views/7), las horas se puede comprobar con el campo "estimate" de las issues visibles

## Resumen ejecutivo

El proyecto "Mantecao-Hub" se presenta como un sistema integral de gestión y análisis diseñado para trabajar con modelos en formato UVL (Universal Variability Language). Este lenguaje es ampliamente utilizado en la modelización y análisis de sistemas configurables, proporcionando una base sólida para manejar la variabilidad en productos y servicios tecnológicos. Puedes consultar más información sobre ello en este [enlace](https://universal-variability-language.github.io/).

Derivado del proyecto original "UVLHub", desarrollado por DiversoLab, este repositorio **fork** busca ampliar las funcionalidades existentes mientras mantiene un compromiso con la filosofía de ciencia abierta, promoviendo la colaboración y accesibilidad.

El objetivo principal de "Mantecao-Hub" es proporcionar una mejora significativa en la herramienta ya existente desarrollada por DiversoLab. Principalmente, se han abordado cuestiones relacionadas con el diseño de la interfaz, el filtrado, el uso de una implementación que permite trabajar en ausencia de conexión con su base en línea en Zenodo, así como mejoras menores en el apartado de inicio de sesión y cuentas de usuario.

Además, se ha optimizado el proceso de desarrollo mediante la automatización de pruebas y la integración continua, presente en los flujos de trabajo del proyecto, utilizando herramientas como GitHub Actions. Esto no solo mejora la eficiencia del desarrollo, sino que también garantiza la calidad del código en cada iteración.

Otro aspecto destacado es la mejora en la documentación técnica. En la propia portada del repositorio se incluyen enlaces que son fundamentales para el entendimiento de los datos que se manejan, así como su análisis y operación. Estos enlaces, que no se encontraban referenciados en el proyecto original, incluyen explicaciones extendidas de los modelos UVL y Flamapy.

El entorno de desarrollo también ha sido diseñado con un enfoque modular y escalable. Esto permite a los desarrolladores trabajar en un entorno uniforme, donde cada componente del sistema está claramente definido y separado. Gracias a esta modularidad, el proyecto puede adaptarse fácilmente a nuevas necesidades y requisitos, asegurando su relevancia a largo plazo.

El proyecto también aborda el análisis avanzado de modelos mediante el uso de técnicas como BDD (Binary Decision Diagrams) y SAT (Satisfiability Testing). Estas técnicas permiten identificar y resolver dependencias y restricciones dentro de los modelos, mejorando así la calidad y precisión de los resultados obtenidos.

Flamapy, una de las herramientas clave integradas en el sistema, juega un papel fundamental en este análisis avanzado.

La colaboración y el trabajo en equipo han sido fundamentales para el éxito del proyecto. Mediante la utilización de GitHub como plataforma central, los miembros del equipo pueden colaborar de manera eficiente, gestionando tareas a través de *Issues* y *Pull Requests*. Además, se crean proyectos ricos que permiten priorizar, estimar tiempos y organizar lapsos de trabajo de cada *issue*, separando el desarrollo de las correcciones, entre otros aspectos.

---

### Descripción del sistema
Mantecao-hub es un fork del proyecto Uvl Hub, el cual está basado en Django y Flask que se divide en distintos módulos los cuales interconectan las distintas funcionalidades que se dan en el código. 
Primeramente , el módulo auth es el que se encarga de todas las funcionalidades que tengan que ver con el inicio de sesión, la creación de una cuenta nueva y cerrar sesión en la página. Las rutas definidas aquí son para iniciar sesión, cerrar sesión, y enseñar la creación de cuenta. En los servicios podemos observar que auth también se dedica a actualizar el perfil del usuario y a asegurarse de que todos los parámetros son válidos y los que sean únicos no estén repetidos, además de poder recoger de la página el usuario autenticado. En su repositorio solo existe crear un usuario y adquirirlo por el email. En auth se añadió la posibilidad de pulsar el botón de “Remember me” y que la sesión se guarde incluso al cerrar el navegador(en navegadores que no la guardan por defecto), además de esto se añadió la propiedad is_developer para diferenciar entre las cuentas de desarrollador y de público general.

El módulo de dataset se encarga de gestionar los datasets del sistema y sus relaciones con los archivos que tiene en su interior. Sus rutas se basan en crear datasets, listarlos, subirlos a la plataforma, eliminarlos de la página, descargar los archivos en zip en todos los formatos disponibles, mostrar un dataset específico en pantalla y mostrar en pantalla un dataset no sincronizado con el zenodo. En los servicios se definen funcionalidades para el filtrado de los archivos en la vista de los datasets, distintas operaciones para tratar los datasets tales como sincronizarlos y desincronizarlos del nodo, calcular el total de datasets, etc, la funcionalidad para crear los datasets y otras funciones para tratar con los metadatos de tanto los datasets como los archivos uvl y le mapeo de los mismos. En el repositorio se definen las funciones para complementar al servicio en todas sus definiciones además del filtro para los archivos uvl. En cuanto a los cambios de los work items se ha añadido la paginación de los archivos uvl en grupos de 5 y unos filtros en base a sus configuraciones y features, además se ha mejorado la interfaz gráfica de los archivos para que se asimile a la de github y como último cambio para mejorar los filtros de explore se ha añadido una funcionalidad en el model para que se pueda calcular el número máximo de features y configuraciones de un dataset respecto a sus archivos.

El módulo de explore se encarga de llevar la búsqueda de datasets teniendo en cuenta filtros de todo tipo. Su única ruta manda al buscador de datasets el cual gestiona los filtros tanto antiguos como recién añadidos. Su único servicio “limpia” dos de los parámetros para no tener conflicto al introducirlo en la función de repositorio. En esta única función se filtran todos los datasets disponibles según los parámetros dados en el html para después ordenarlos según el baremo dado. En este módulo se añadieron nuevos filtros para los datasets y se mejoró el motor de búsqueda añadiendo aún más filtros al buscador.
El módulo de fakenodo crea un nodo falso en el cual se suben en local los datasets nuevos y se sincronizan a este nodo para evitar que se dependa del zenodo para sincronizar los datasets, esto se hace para poder usar la aplicación en su totalidad sin usar el servicio del zenodo habitual. Todas sus funciones emulan al zenodo para conseguir los datasets del nodo artificial en vez de directamente de la base de datos.

Los módulos siguientes son los que permiten a la aplicación funcionar con normalidad dando modelos y funciones varias para aumentar la seguridad de estos datos pero no se han editado para los Work Items planteados inicialmente, excluyendo testeos y además mejorar la eficiencia de la aplicación. Por ejemplo el módulo profile se encarga del buen funcionamiento de la página del perfil, con las rutas dando acceso a la página del perfil y la página de edición del mismo, además de poder ver el perfil de cualquier usuario de la página. En sus servicios solo se da soporte a estas funcionalidades y su repositorio no se usa ya que no es necesario acceder a la base de datos como tal ya que solo se muestra el usuario logueado. El único cambio dado a este módulo es la capacidad de poder ver cualquier perfil en la plataforma sin ser el del usuario logueado.

El módulo public se encarga de mostrar en el índice inicial los datasets más importantes y estadísticas varias de la página tales como la cantidad de descargas, los datasets subidos, y las features totales subidas. El módulo hubfile se encarga de gestionar la vision y descargas de los archivos subidos a la página. Las rutas dan acceso a estas vistas y el servicio y repositorio se encargan de dar acceso a la base de datos a las rutas para poder descargar estos archivos.


### Visión global del proceso de desarrollo
El proceso de desarrollo que seguimos está diseñado para garantizar que los cambios se implementen de manera estructurada, eficiente y con un alto nivel de calidad. A continuación describimos cómo manejamos los cambios desde su solicitud inicial hasta su despliegue en producción, destacando las herramientas utilizadas en cada etapa y proporcionando un ejemplo práctico de implementación de un cambio.

---

#### Etapas del Proceso de Desarrollo

##### 1. Recepción de la Petición de Cambio
- Usamos un tablero Kanban en **GitHub Projects** para registrar las solicitudes de cambio. Uno de los miembros del grupo crea el draft para documentarla y así facilitar la posterior realización de la tarea.
##### 2. Documentación y Priorización
- Las peticiones se crean como drafts en el estado "Backlog", donde se documenta inicialmente la solicitud.
  - Le añadimos la tag apropiada.
  - Le asignamos la prioridad que se recomiende dada la feat.
  - Le asignamos una estimación en horas por asignado, siempre a la alza, valorando el esfuerzo aproximado dependiendo de la tarea, y se asigna una prioridad basada en criterios como impacto en el usuario final y urgencia del cambio.
  - Le asignamos su milestone correspondiente, manteniendo su alineación con los objetivos del proyecto.
- Se utiliza una plantilla estándar para documentar las peticiones. Esta plantilla incluye:
   - Título: ⭐️ feat: <"nombre de la feat">
  - Descripción: Se crearán al menos 3 apartados:
    - Descripción General (obligatorio): Se ha de indicar una breve descripción de lo que trata.
    - Detalles (Obligatorio): Se realiza una descripción más exacta de la feature
        - Listado de módulos (opcional): Se han de listar los módulos de la apliación que se han de alterar como una lista de cuadrículas
    - Orientación (opcional): Si se puede incluir una orientación breve de como afrontar la issue
    - Política de Ítems (Obligatorio): Se incluirá una casilla que verifique que la issue cumple con la política
- Las issues se etiquetan como "bug", “fix”, "feature", “documentation” o "enhancement” para facilitar su clasificación, dependiendo de su naturaleza.
##### 3. Preparación
- Las issues priorizadas, o las que se han decidido priorizar, se mueven al estado "Preparado".
- Se asignan al menos dos desarrolladores responsables, excepto en casos excepcionales donde la tarea es muy compleja. La prioridad es intentar evitar que haya uno solo.
##### 4. Implementación
- Se crea una rama derivada de la rama principal (`main`) siguiendo la convención: `Feat-N/Nombre-de-la-issue`.
- Los desarrolladores trabajan en esta rama aplicando las siguientes prácticas:
  - Realización de pruebas locales.
  - Validación de requisitos funcionales.
  - Documentación de los cambios realizados.
 - El progreso se actualiza regularmente en la issue correspondiente. En el momento en el que los desarrolladores comienzan a trabajar en la issue, se asigna a “En proceso” en el tablero. 

##### 5. Revisión y Validación
- Al finalizar el desarrollo, la rama pasa al estado "En Revisión".
- Se crea una Pull Request (PR) hacia `main`, asegurando:
  - Ejecución de workflows automáticos, de los cuales nuestro proyecto tiene tres: Codacy, Docker, y el deploy a Render. 
  - Asignación de reviewers y responsables. El reviewer debe dejar un comentario dejando constancia de que ha analizado los cambios y que todo funciona correctamente.
- En el caso de que ocurra, se resuelven posibles conflictos con la rama `main` antes de proceder a la integración. Si se detectara un error, se abriría la issue pertinente en el tablero de fixes y bugs.
- Al menos un revisor debe aprobar los cambios antes de la integración.

##### 6. Integración y Despliegue
- Los cambios aprobados se fusionan en `main`. Esto desencadena los siguientes procesos:
  - Validación adicional mediante los workflows automáticos de nuevo.
---

#### Ejemplo de Implementación de un Cambio

##### Solicitud
**Cambio Propuesto**: Añadir funcionalidad de poder registrarse como developer.
##### 1. Recepción y Creación del Draft
- Después de elegir los WI del proyecto, se crea un draft en el tablero "Backlog" describiendo:
  - **Descripción y módulos**: Se ha de implementar un nuevo tipo de usuario, conocido como "Desarrollador", esto implica cambio en los siguientes módulos siguiendo la documentación indicada por la Wiki de EGC: Public, Auth, Profile.
  - **Orientación**: El método de implementación recomendable al no tener que crear un nuevo módulo es crear un campo nuevo dentro de la entidad de los usarios que mediante un valor Boolean verifique que un usuario es developer o no
Y luego compaginar el correcto funcionamiento del resto de módulos
##### 2. Priorización y Estimación
- La funcionalidad se clasifica como "feature" y se le asigna una prioridad alta (P0).
- Se estima un esfuerzo de 2 horas por persona aproximadamente.
- Se asigna a Samuel Albalat Ortiz y a Nerea Jiménez Adorna.
- Se asigna al milestone "M2".
##### 3. Preparación
- La issue se mueve al estado "Preparado".
- Se asigna a Samuel Albalat Ortiz y a Nerea Jiménez Adorna.
##### 4. Implementación
- Se crea la rama `Feat-8/Registrarse_como_desarrollador`.
- Se trabaja de modo que los dos desarrolladores se ponen de acuerdo en qué hacer, si trabajar haciendo “Pair Programming” o si van a trabajar por módulos de forma separada mientras se comunican. En este caso, se hizo “Pair Programming” al mismo tiempo que se hizo una repartición de commits. Se implementó la funcionalidad.
- Se realizaron pruebas unitarias, de carga con Locust y de interfaz con Selenium, para comprobar el correcto funcionamiento de la implementación.
##### 5. Revisión
- Se crea una Pull Request (Feat 8/registrarse como desarrollador #11) hacia `main`. 
- **Validación**:
  - Se ejecutan los workflows automáticos. No hay errores.
  - Hubo una revisión de código por parte de un revisor asignado, en este caso Samuel Albalat Ortiz, que también estaba asignado a la tarea.
- La Pull Request es aprobada tras ser revisada.

##### 6. Integración y Despliegue
- La rama se fusiona en `main`.
- **Workflows automáticos**:
  - Validación con Codacy.
  - Despliegue en **Render** para entornos de producción.
  - Construcción de imagen con Docker.
---
Este enfoque estructurado asegura la entrega eficiente y de alta calidad de los cambios, minimizando riesgos y promoviendo la colaboración entre los equipos de desarrollo y operaciones.


## Entorno de desarrollo

El entorno de desarrollo es un componente crucial para asegurar que todos los colaboradores del proyecto puedan trabajar de manera eficiente y consistente. En este caso, se han utilizado herramientas y configuraciones adaptadas para un sistema basado en Python y desplegado en sistemas Linux, particularmente Ubuntu 22.04 LTS o versiones superiores. A continuación, se detallan las especificaciones y los pasos necesarios para configurar el entorno de desarrollo.

#### Especificaciones del Entorno de Desarrollo

1. **Lenguaje de Programación**:

   - **Python**: Se recomienda Python 3.12 o superior para asegurar compatibilidad con las dependencias utilizadas.
   - Se empleó un entorno virtual de Python para aislar las dependencias del proyecto y evitar conflictos con otros entornos o proyectos.

2. **Sistema Operativo**:

   - Este proyecto está diseñado y probado exclusivamente para Ubuntu 22.04 LTS o versiones superiores.
   - Se asume que el sistema operativo está actualizado para garantizar la compatibilidad y seguridad del entorno.

3. **Base de Datos**:

   - **MariaDB**: Se utiliza esta base de datos relacional para gestionar la información. Se incluyen configuraciones de seguridad y creación de usuarios específicos para el sistema.

4. **Dependencias**:

   - Todas las dependencias de Python se gestionan a través de un archivo `requirements.txt`.
   - Adicionalmente, se instala Rosemary CLI para facilitar el desarrollo.

5. **Framework de Desarrollo**:

   - **Flask**: Se utiliza para construir la aplicación web.
   - Incluye soporte para migraciones de base de datos y datos de prueba para un desarrollo más rápido.

#### Configuración del Sistema y Entorno

1. **Actualizar el sistema**: Antes de comenzar, es fundamental tener un sistema actualizado:

   ```bash
   sudo apt update -y
   sudo apt upgrade -y
   ```

2. **Clonar el repositorio del proyecto**: Puedes clonar el repositorio usando SSH (recomendado) o HTTPS:

   ```bash
   git clone git@github.com:Mantecao-EGC/mantecao-hub.git
   cd mantecao-hub
   ```

3. **Instalar MariaDB**: MariaDB está disponible en los repositorios oficiales de Ubuntu y se instala mediante `apt`:

   ```bash
   sudo apt install mariadb-server -y
   sudo systemctl start mariadb
   ```

   Tras instalar MariaDB, es necesario realizar configuraciones iniciales para asegurar la base de datos:

   ```bash
   sudo mysql_secure_installation
   ```

   Ingresa los valores recomendados indicados para que la instalación funcione correctamente:

   ```bash
   - Enter current password for root (enter for none): (enter)
   - Switch to unix_socket authentication [Y/n]: `y`
   - Change the root password? [Y/n]: `y`
       - New password: `uvlhubdb_root_password`
       - Re-enter new password: `uvlhubdb_root_password`
   - Remove anonymous users? [Y/n]: `y`
   - Disallow root login remotely? [Y/n]: `y` 
   - Remove test database and access to it? [Y/n]: `y`
   - Reload privilege tables now? [Y/n] : `y`
   ```

   Posteriormente, crea las bases de datos y usuarios necesarios:

   ```sql
   sudo mysql -u root -p
   CREATE DATABASE uvlhubdb;
   CREATE DATABASE uvlhubdb_test;
   CREATE USER 'uvlhubdb_user'@'localhost' IDENTIFIED BY 'uvlhubdb_password';
   GRANT ALL PRIVILEGES ON uvlhubdb.* TO 'uvlhubdb_user'@'localhost';
   GRANT ALL PRIVILEGES ON uvlhubdb_test.* TO 'uvlhubdb_user'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;
   ```

4. **Configurar variables de entorno**: Copia el archivo de plantilla y ajusta las variables de entorno si fuera necesario:

   ```bash
   cp .env.local.example .env
   ```

5. **Ignorar el módulo de webhook**: En entornos de desarrollo, el módulo de webhook puede causar conflictos. Añádelo al archivo `.moduleignore`:

   ```bash
   echo "webhook" > .moduleignore
   ```

6. **Instalar dependencias de Python**: Primero, instala un entorno virtual y actívalo:

   ```bash
   sudo apt install python3.12-venv
   python3.12 -m venv venv
   source venv/bin/activate
   ```

   Luego, instala las dependencias:

   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

   Para instalar Rosemary CLI:

   ```bash
   pip install -e ./
   rosemary
   ```

7. **Aplicar migraciones y popular la base de datos**:

   ```bash
   flask db upgrade
   rosemary db:seed
   ```

8. **Iniciar el servidor de desarrollo**:

   ```bash
   flask run --host=0.0.0.0 --reload --debug
   ```

   Si todo funciona correctamente, la aplicación estará disponible en [http://localhost:5000](http://localhost:5000).

### Despliegue con Docker

Para simplificar el despliegue y asegurarse de que todos los desarrolladores tienen un entorno uniforme, se puede usar Docker. A continuación, se detalla cómo configurar y ejecutar el entorno utilizando contenedores Docker.

#### Requisitos Previos

- Docker y Docker Compose deben estar instalados en la máquina donde se realizará el despliegue.

#### Configuración del Entorno

1. **Establecer archivos de entorno**: Copia el archivo de plantilla `.env.docker.example` al archivo `.env` que se usará para definir las variables de entorno:

   ```bash
   cp .env.docker.example .env
   ```
2. **Parar el servicio de SQL en caso de que esté activo**: Ejecuta el comando  y en caso de querer volver a usar flask se debe cambiar el "stop" por "start"
   ```bash
   sudo systemctl stop mysql
   ```
3. **Ejecutar los contenedores**: Para iniciar los contenedores en modo desarrollo, usa el archivo `docker-compose.dev.yml` ubicado en el directorio `docker`. El comando se ejecutará en segundo plano utilizando la opción `-d`:

   ```bash
   docker compose -f docker/docker-compose.dev.yml up -d
   ```

4. **Verificar los contenedores en ejecución**: Asegúrate de que los contenedores están funcionando correctamente con el siguiente comando:

   ```bash
   docker ps
   ```

   Si todo funciona correctamente, la aplicación estará disponible en [http://localhost](http://localhost).

#### Detener los Contenedores

1. **Detener los contenedores**: Usa el mismo archivo `docker-compose.dev.yml` para detener los contenedores:

   ```bash
   docker compose -f docker/docker-compose.dev.yml down
   ```

2. **Eliminar también los volúmenes**: Para detener los contenedores y eliminar los volúmenes (por ejemplo, para reiniciar MariaDB con una configuración limpia):

   ```bash
   docker compose -f docker/docker-compose.dev.yml down -v
   ```

#### Recargar la Configuración

   Si se modifica algún archivo `Dockerfile` o `docker-compose.*.yml`, es necesario reconstruir las imágenes utilizando el flag `--build`:

   ```bash
      docker compose -f docker/docker-compose.dev.yml up -d --build
   ```

---

## Ejercicio de propuesta de cambio

### Descripción

En el perfil de usuario, sustituir el texto "Developer Account" por un icono de etiqueta HTML (< />) ubicado junto al título del perfil. Idealmente al hacer hover sobre el icono, aparecerá un tooltip con la descripción "Developer Account". Los detalles son los siguientes:

* Icono: Un símbolo < /> representando un tag HTML, que es reconocible y visualmente más limpio que un texto.
* Tooltip: Al posicionar el cursor sobre el icono, se mostrará una pequeña caja flotante con el texto "Developer Account" para mantener la claridad funcional.
* Ventajas: Mejora la interfaz visual al reducir la cantidad de texto y otorga una apariencia más moderna, mientras mantiene la información accesible de forma intuitiva.

### Evolución y Gestión de la Tarea

1. Se crea una nueva issue usando la plantilla proporcionando, indicando que se trata de un "Enhancement", ya que no es una tarea troncal del proyecto, junto con una descripción y tareas a realizar para su implementación.
2. Se asignan las personas encargadas, se le proporciona una etiqueta dependiendo del cambio, se agrega al tablero del equipo junto con sus propiedades, y se crea la rama correspondiente.
3. Una vez creada la rama, se realiza el trabajo de implementación sobre esa rama.
4. Al finalizar la tarea, se crea una Pull Request hacia la rama "main" del repositorio, en la cual se detallan los cambios realizados y los casos de uso a seguir para probar dichos cambios. De esta forma, se consigue que el proceso de revisión sea mucho más ágil.
5. Si los cambios han pasado todos los checks de los workflows y la revisión ha sido positiva, los cambios se unen con la rama "main" del repositorio. Dichos cambios se despliegan automáticamente en Render, consiguiendo una mejora y despliegue continuo del proyecto.

---

## Conclusiones y trabajo futuro
El desarrollo del proyecto 'UVLHub' ha sido una experiencia profundamente enriquecedora a nivel académico y personal. Nos ha permitido adquirir habilidades prácticas fundamentales para el ámbito profesional, especialmente en lo relacionado con la resolución de problemas y la adaptación a proyectos ya iniciados. A lo largo de esta experiencia, hemos enfrentado desafíos que nos han impulsado a pensar de manera crítica y a implementar soluciones efectivas.

Uno de los aspectos más relevantes del proyecto ha sido nuestra capacidad para integrarnos en un código preexistente, entendiendo su estructura y funcionamiento, lo que nos ha facilitado la identificación de problemas y la implementación de mejoras. Esta habilidad es sumamente valiosa en el mercado laboral actual, donde muchas veces es necesario adaptarse a proyectos en curso y trabajar en colaboración con otros desarrolladores.

Hemos aprendido a organizar un proceso de desarrollo estructurado y con estándares bien definidos, lo que nos ha permitido establecer normas y procesos claros que facilitan el flujo de trabajo. En particular, hemos implementado prácticas de despliegue e integración continua (CI/CD), una metodología que ha sido clave para garantizar que las nuevas funcionalidades y mejoras se integren de manera gradual y controlada.
La integración continua nos ha permitido detectar y corregir errores de forma temprana, ya que los cambios en el código se prueban y validan automáticamente. A su vez, el despliegue continuo nos ha ofrecido la posibilidad de contar con una versión funcional del proyecto en todo momento, lo que resulta especialmente útil para realizar pruebas y demostrar avances de manera ordenada y progresiva.

Gracias a estas prácticas, hemos podido mantener un proceso de trabajo estructurado y eficiente, donde cada integrante del equipo sabe qué debe realizar y cómo sus aportaciones se integran en el proyecto global. La combinación de estándares, procesos establecidos y la automatización del flujo de trabajo ha sido fundamental para optimizar nuestro tiempo, mejorar la calidad del producto final y garantizar la estabilidad de nuestro entorno de desarrollo en todo momento.

**Mejoras para cursos futuros:**

Como equipo, nos gustaría proponer algunas mejoras basadas en nuestra experiencia con el proyecto, con el objetivo de facilitar el proceso de aprendizaje y optimizar el desarrollo de trabajos similares en cursos futuros:

* Uso de Selenium y configuración del navegador:
Uno de los principales desafíos que hemos enfrentado durante la implementación del testeo de interfaz ha sido la configuración de Selenium con Google Chrome, lo cual ha ocasionado numerosos problemas técnicos y dificultades en la configuración. Este inconveniente no solo nos ha consumido tiempo adicional, sino que también ha generado frustración en muchos grupos. En este sentido, proponemos la adopción de Firefox como navegador principal para las pruebas de Selenium, ya que su configuración resulta más sencilla y compatible, tal como ya ha comentado el profesor. Este cambio permitiría una experiencia más fluida y menos propensa a errores durante las fases de prueba de interfaz. 

* Mejor descripción de los Work Items:
Al inicio de la asignatura y del proyecto, nos encontramos con dificultades relacionadas con la definición escueta y poco detallada de algunos Work Items. La falta de claridad en estas descripciones generó confusión sobre el verdadero alcance y los objetivos específicos de algunas tareas. Esto provocó numerosas consultas al profesor para comprender exactamente qué se esperaba de nosotros en algunos Work Item. Sugerimos que, en cursos futuros, se proporcionen descripciones más detalladas y precisas de los Work Items, incluyendo ejemplos claros o criterios de aceptación, de modo que los estudiantes puedan comprender de inmediato el trabajo requerido y gestionar mejor su tiempo.

Estas propuestas tienen como objetivo optimizar la experiencia del curso, garantizar un desarrollo más eficiente y, en última instancia, mejorar el aprendizaje de todos los estudiantes.