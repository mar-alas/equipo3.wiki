## * Funcionalidades bajo pruebas
A continuación el listado de funcionalidades utilizadas en los escenarios de prueba:

* **Autenticación en ghost:** _Como usuario yo quiero autenticarme en la aplicación de ghost para manipular mi contenido. 
* **Gestión Paginas:** _Como usuario yo quiero poder gestionar las pagina de mi sitio para compartir el contenido con información importante._
* **Gestión de miembros:** _Como usuario yo quiero poder gestionar los miembros de mi plataforma para lograr una comunidad virtual._
* **Gestión de posts:** _Como usuario yo quiero poder gestionar los posts para publicar y actualizar el contenido regularmente._
* **Gestión de Tags:** _Como usuario yo quiero gestionar mis tags para organizar el contenido de mi sitio web._

## * Escenarios de pruebas

Cada uno de los siguientes escenarios se ejecutó tanto en Cypress como en Kraken. El id del escenario es el mismo tanto en Cypress como en Kraken. En Cypress en la carpeta e2e se encuentra un archivo con formato Escenario{n}.cy.js por cada uno de los escenarios y para kraken en la carpeta features hay un archivo Escenario{n}.feature.txt por cada escenario y dentro del archivo main.feature cada escenario es represendado por un usuario cuyo id corresponde al escenario.

| Escenario | Autor         | Descripcion general                                     |
|-----------|---------------|---------------------------------------------------------|
| 1         | Maria del Mar | Login con exito, crear y validacion de un post, signout                       |
| 2         | Maria del Mar | Login sin datos, login con email no registrado, login con exito |
| 3         | Maria del Mar | Hacer login con 3 intentos fallidos y posteriormente da en olvidar contraseña |
| 4         | Maria del Mar | Hacer login, crear post, crear tag, validar post, validar tag |
| 5         | Maria del Mar | Hacer login, crear post programado, validar creacion programada |
| 6         | Daniel        | Crear tres posts y validar su correcta creacion         |
| 7         | Daniel        | Crear post, eliminarlo y validar eliminacion             |
| 8         | Daniel        | Crear post 1, crear post 2, eliminar post 2 y validar eliminacion post 2 |
| 9         | Daniel        | Crear post 1, crear post 2, editar post 2, validar edicion |
| 10        | Daniel        | Crear 5 posts repetidos y validar creacion 5 posts repetidos |
| 11        | Robert        | Hacer login y crear 1 tag normal                        |
| 12        | Robert        | Hacer login y crear 3 tags normal y validar su correcta creacion |
| 13        | Robert        | Hacer login, crear tag, asignarle metadatos a tag        |
| 14        | Robert        | Hacer login, crear tag, asignarle x card                |
| 15        | Robert        | Hacer login, crear tag, asignar facebook card, eliminar tag |
| 16        | Jhon          | Hacer login y crear 1 pagina                            |
| 17        | Jhon          | Hacer login y crear 1 pagina y editarla                 |
| 18        | Jhon          | Hacer login, crear pagina, eliminar pagina              |
| 19        | Jhon          | Hacer login, crear 3 paginas diferentes, validar creacion 3 paginas |
| 20        | Jhon          | Hacer login, crear 3 paginas indenticas, validar creacion 3 paginas |




## * Pros & Contras de las herramientas utilizadas
## Cypress
### Pros
* Es una herramienta conocida con mas de 45 mil estrellas en Github y documentación extensiva en internet.
* Tiene una herramienta visual para depurar y hacer seguimiento a la ejecución del código.
* El desarrollo del código es fácil e intuitivo con los comandos tipo cy.
* Es de código abierto y gratis en sus funcionalidades básicas. Ofrece funcionalidad avanzadas pagando.
### Con
* No utiliza Gherkin, luego para implementar un patron Given When Then es necesario hacerlo a través de comentarios.
* Se pueden tener archivos .cy.js independientes para cada prueba lo que ayuda a organizar el código.
## Kraken
### Pros
* Implementa lenguaje BDD tipo Gherkin, es decir que los usuarios funcionales de un proyecto pueden entender mejor este tipo de códigos al ser un lenguaje más cercano al natural.
* Es transversal a pruebas en aplicaciones web y android. Sin embargo, por el momento estamos haciendo pruebas sobre ghost que es una aplicación web por lo que este pro no lo hemos evidenciado directamente.
* Es de código abierto y gratis.
* Si bien kraken no es tan conocido como se habla en los contras, está construido sobre librerías de node bastante conocidas como cucumber y webdriver.io.
### Con
* Es una herramienta poco conocida con 4 estrellas en Github y poca documentación en internet.
* Tiene una curva de aprendizaje bastante alta. Su instalación es compleja y requiere de acompañamiento de alguien que ya conozca la herramienta, no es suficiente con la documentación del repositorio.
* Solamente se puede tener un archivo .feature dado que el comando kraken-node run lee el primer archivo encontrado y no hay funcionalidad para correr en bache o independientemente varios archivos .feature. Esto implica que no hay una forma clara e intuitiva de organizar los 20 escenarios de prueba.
* Hay errores en la aplicacion, por ejemplo el archivo properties.json no funciona como se describe en la documentación. 
* El ultimo commit sobre la herramienta fue en abril de 2022 por lo que es una herramienta de bajo mantenimiento. Seguramente con mayores seguidores y estrellas se puede lograr una comunidad que soporte la herramienta. Esto se evidencia en los conflictos que tiene la herramienta con versiones recientes de node por ejemplo.
