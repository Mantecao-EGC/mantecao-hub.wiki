El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Tenga en cuenta los siguientes comentarios generales: 

# Apartados del documento

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Albalat Ortiz, Samuel](https://github.com/samalbalat) | 25 | 37 | 750 | 13 | 13 | Filtros avanzados para datasets, Cuentas de desarrollador 
[García Chavero, Adrián](https://github.com/adrgarcha) | 25 | 21 | 1572 | 17 | 12 | Fakenodo, Mejor interfaz de usuario, Mejor motor de búsqueda 
[Jiménez Adorna, Nerea](https://github.com/nerjimado) | 16 | 12 | 282 | 6 | 10 | Filtros avanzados para datasets, Cuentas de desarrollador
[Hidalgo Rodríguez , Álvaro](https://github.com/alvhidrod) | 18 | 17 | 378 | 6 | 10 | Busqueda de modelos avanzado
[Rosado Raya, Santiago](https://github.com/sangros02) | 16 | 14 | 317 | 11 | 9 | View user profile,  Mejor motor de búsqueda, Fakenodo
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve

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

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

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

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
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