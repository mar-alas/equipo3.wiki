## * Funcionalidades bajo pruebas
* **Autenticación en ghost:** _Como usuario yo quiero autenticarme en la aplicacion de ghost para manipular mi contenido._
* **Gestión Paginas:** _Como usuario yo quiero poder gestionar las pagina de mi sitio para compartir el contenido con información importante._
* **Gestión de miembros:** _Como usuario yo quiero poder gestionar los miembros de mi plataforma para lograr una comunidad virtual._
* **Gestión de posts:** _Como usuario yo quiero poder gestionar los posts para publicar y actualizar el contenido regularmente._
* **Gestión de Tags:** _Como usuario yo quiero gestionar mis tags para organizar el contenido de mi sitio web._

## * Escenarios de pruebas
| Id          | Escenario de Prueba (Outline)       |
|------------------------|--------------|
01 | Login con exito, creacion y validacion de un post, signout
02 | Login sin datos, login con email no registrado, login con exito
03 | Login 3 veces con contrasena y correo incorrecto, olvidar contrasena, login correcto
04 | Hacer login , crear post, crear tag,  validar post, validar tag
05 | Creacion post programado, validar creacion programada, signout

## * Pros & Contras de las herramientas utilizadas
## Cypress
### Pros
* Es una herramienta conocida con mas de 45 mil estrellas en Github y documentación extensiva en internet.
* Tiene una herramienta visual para depurar y hacer seguimiento a la ejecución del código.
* El desarrollo del código es fácil e intuitivo.
### Con
* No utiliza Gherkin, luego para implementar un patron Given When Then es necesario hacerlo a través de comentarios.

## Kraken
### Pros
* Implementa lenguaje BDD tipo Gherkin, es decir que los usuarios funcionales de un proyecto pueden entender mejor este tipo de códigos al ser un lenguaje más cercano al natural.
* Es transversal a pruebas en aplicaciones web y android. Sin embargo por el momento estamos haciendo pruebas sobre ghost por lo que esté pro no lo hemos evidenciado directamente.
### Con
* Es una herramienta poco conocida con 4 estrellas en Github y poca documentación en internet.
* Tiene una curva de aprendizaje bastante alta. Su instalación es compleja y requiere de acompañamiento de alguien que ya conozca la herramienta, no es suficiente con la documentación del repositorio.

