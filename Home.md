Video Semana 6: https://uniandes-my.sharepoint.com/:v:/g/personal/da_gamez96_uniandes_edu_co/Eciq8PqeMzpEp9SSWJeYsDIBK4qfN4E2l9R1JGj6aZypKA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=ihMsnI 


## * Funcionalidades bajo pruebas
A continuación el listado de funcionalidades utilizadas en los escenarios de prueba:

* **Autenticación en ghost:** _Como usuario yo quiero autenticarme en la aplicación de ghost para manipular mi contenido._
* **Creación Paginas:** _Como usuario yo quiero poder crear las pagina de mi sitio para compartir el contenido con información importante._
* **Edición Paginas:** _Como usuario yo quiero poder editar las pagina de mi sitio para compartir el contenido con información importante._
* **Creación de posts:** _Como usuario yo quiero poder crear los posts para publicar y actualizar el contenido regularmente._
* **Edición de posts:** _Como usuario yo quiero poder editar los posts para publicar y actualizar el contenido regularmente._
* **Creación de Tags:** _Como usuario yo quiero crear mis tags para organizar el contenido de mi sitio web._
* **Edición de Tags:** _Como usuario yo quiero editar mis tags para organizar el contenido de mi sitio web._

## * Escenarios de pruebas

Cada uno de los siguientes escenarios se ejecutó tanto en Cypress como en Kraken. El id del escenario es el mismo tanto en Cypress como en Kraken. En Cypress en la carpeta e2e se encuentra un archivo con formato Escenario{n}.cy.js por cada uno de los escenarios y para kraken en la carpeta features hay un archivo Escenario{n}.feature.txt por cada escenario y dentro del archivo main.feature cada escenario es represendado por un usuario cuyo id corresponde al escenario.

# Test Scenarios

| Scenario | Author       | Description                                |
|----------|--------------|--------------------------------------------|
| 1        | Maria del Mar | Login with success, create and validate a post, sign out |
| 2        | Maria del Mar | Login without data, login with unregistered email, successful login |
| 3        | Maria del Mar | Attempt login with 3 failed attempts, then use "forgot password" |
| 4        | Maria del Mar | Login, create a post, create a tag, validate the post, validate the tag |
| 5        | Maria del Mar | Login, create a scheduled post, validate the scheduled creation |
| 6        | Daniel       | Create three posts and validate their correct creation |
| 7        | Daniel       | Create a post, delete it, and validate the deletion |
| 8        | Daniel       | Create post 1, create post 2, delete post 2, and validate the deletion of post 2 |
| 9        | Daniel       | Create post 1, create post 2, edit post 2, and validate the edition |
| 10       | Daniel       | Create 5 identical posts and validate the creation of 5 identical posts |
| 11       | Robert       | Login and create 1 normal tag |
| 12       | Robert       | Login and create 3 normal tags and validate their correct creation |
| 13       | Robert       | Login, create a tag, assign metadata to the tag |
| 14       | Robert       | Login, create a tag, assign an 'x' card |
| 15       | Robert       | Login, create a tag, assign a Facebook card, and delete the tag |
| 16       | Jhon         | Login and create 1 page |
| 17       | Jhon         | Login and create 1 page and edit it |
| 18       | Jhon         | Login, create a page, and delete the page |
| 19       | Jhon         | Login, create 3 identical pages, and validate the creation of 3 pages |
| 20       | Jhon         | Login, create 3 different pages, and validate the creation of 3 pages |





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

## * Resultados Cypress
![image](https://github.com/mar-alas/equipo3/assets/17055234/36788e0d-c7ae-4ac8-bbfa-57e4ab00c802)

## * Algunos Resultados Kraken

![image](https://github.com/mar-alas/equipo3/assets/17055234/07ca522f-13f1-4636-aa11-45981d001020)

<img width="626" alt="Screenshot 2023-11-12 at 6 17 33 PM" src="https://github.com/mar-alas/equipo3/assets/142242801/150894b7-8642-4ba3-8bcc-dc5509ceea0c">



