El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Tenga en cuenta los siguientes comentarios generales: 

# Apartados del documento

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Albalat Ortiz, Samuel](https://github.com/samalbalat) | 18 | 26 | 363 | ZZ | 8 | Filtros avanzados para datasets 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve

Las adiciones de cada miembro al proyecto pueden identificarse [aquí](https://github.com/Mantecao-EGC/mantecao-hub/graphs/contributors), los tests realizados se pueden comprobar en los commits individuales de cada miembro en el primer link que incluimos en commits de cada contribuidor, todos tienen como comienzo de titulo "feat(test)" o en su defecto incluyen la palabra "testing"

Las issues asignadas a cada miembro pueden consultarse [aquí](https://github.com/orgs/Mantecao-EGC/projects/1/views/3) y [aquí](https://github.com/orgs/Mantecao-EGC/projects/2/views/7), las horas se puede comprobar con el campo "estimate" de las issues visibles

## Resumen ejecutivo

El proyecto "Mantecao-Hub" se presenta como un sistema integral de gestión y análisis diseñado para trabajar con modelos en formato UVL (Universal Variability Language). Este lenguaje es ampliamente utilizado en la modelización y análisis de sistemas configurables, proporcionando una base sólida para manejar la variabilidad en productos y servicios tecnológicos. Puedes consultar más información sobre ello en este [[enlace](https://universal-variability-language.github.io/)](https://universal-variability-language.github.io).

Derivado del proyecto original "UVLHub", desarrollado por DiversoLab, este repositorio **fork** busca ampliar las funcionalidades existentes mientras mantiene un compromiso con la filosofía de ciencia abierta, promoviendo la colaboración y accesibilidad.

El objetivo principal de "Mantecao-Hub" es proporcionar una mejora significativa en la herramienta ya existente desarrollada por DiversoLab. Principalmente, se han abordado cuestiones relacionadas con el diseño de la interfaz, el filtrado, el uso de una implementación que permite trabajar en ausencia de conexión con su base en línea en Zenodo, así como mejoras menores en el apartado de inicio de sesión y cuentas de usuario.

Además, se ha optimizado el proceso de desarrollo mediante la automatización de pruebas y la integración continua, presente en los flujos de trabajo del proyecto, utilizando herramientas como GitHub Actions. Esto no solo mejora la eficiencia del desarrollo, sino que también garantiza la calidad del código en cada iteración.

Otro aspecto destacado es la mejora en la documentación técnica. En la propia portada del repositorio se incluyen enlaces que son fundamentales para el entendimiento de los datos que se manejan, así como su análisis y operación. Estos enlaces, que no se encontraban referenciados en el proyecto original, incluyen explicaciones extendidas de los modelos UVL y Flamapy.

El entorno de desarrollo también ha sido diseñado con un enfoque modular y escalable. Esto permite a los desarrolladores trabajar en un entorno uniforme, donde cada componente del sistema está claramente definido y separado. Gracias a esta modularidad, el proyecto puede adaptarse fácilmente a nuevas necesidades y requisitos, asegurando su relevancia a largo plazo.

El proyecto también aborda el análisis avanzado de modelos mediante el uso de técnicas como BDD (Binary Decision Diagrams) y SAT (Satisfiability Testing). Estas técnicas permiten identificar y resolver dependencias y restricciones dentro de los modelos, mejorando así la calidad y precisión de los resultados obtenidos.

Flamapy, una de las herramientas clave integradas en el sistema, juega un papel fundamental en este análisis avanzado.

La colaboración y el trabajo en equipo han sido fundamentales para el éxito del proyecto. Mediante la utilización de GitHub como plataforma central, los miembros del equipo pueden colaborar de manera eficiente, gestionando tareas a través de *Issues* y *Pull Requests*. Además, se crean proyectos ricos que permiten priorizar, estimar tiempos y organizar lapsos de trabajo de cada *issue*, separando el desarrollo de las correcciones, entre otros aspectos.

---

Si necesitas más ajustes o verificaciones, házmelo saber. 😊 

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega