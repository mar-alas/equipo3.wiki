# Pro & Contras de las herramientas
## Backstopjs
### Pros
* Es una herramienta de codigo abierto, con mantenimiento activo
* Se pueden comparar elementos especificos seleccionando CSS
* Se puede personalizar el panel para la comparacion visual entre las imagenes. 
* Automatiza el proceso de comparación de capturas de pantalla, lo que ahorra tiempo y reduce el esfuerzo manual.
* Se integra con sistemas de integración continua
* Puede identificar incluso los cambios más pequeños que podrían pasarse por alto durante las revisiones manuales.
* Ofrece informes detallados con imágenes  lado a lado para una fácil comparación.
* Permite probar en múltiples resoluciones 
* Permite realizar una personalización en la configuración de pruebas

### Contras
* Es un poco tecnico lo que requiere conocimientos en programacion
* Solo puede detectar cambios visuales, no puede identificar problemas de funcionalidad o rendimiento
* Requiere una configuración inicial y creación de capturas de pantalla de referencia
* Puede generar falsos positivos, especialmente en aplicaciones web dinámicas o con contenido que cambia frecuentemente
* Los resultados pueden variar según el entorno de renderizado, como diferentes navegadores o dispositivos
* Las pruebas pueden requerir mantenimiento regular para actualizar las capturas de pantalla de referencia y ajustar configuraciones
* Puede haber una curva de aprendizaje para usuarios nuevos o para aquellos que no están familiarizados con herramientas de pruebas automatizadas
***

## Resemblejs
### Pros
* Es una herramienta de código abierto, lo que permite a los usuarios ajustar el código si es necesario
* La diferenciación de imágenes es flexible, se pueden ignorar colores
* Se puede ignorar regiones de la imagen durante la comparación
* Identifica rápidamente las diferencias visuales, superando la inspección manual.
* Ofrece configuraciones para ajustarse a diferentes necesidades de pruebas
* Produce imágenes de diferencias claras para revisión
* Reduce el tiempo de las revisiones manuales al enfocarse en áreas de cambio

### Contras
* La funcionalidad se centra en coincidencia de pixeles
* Requiere mantener un conjunto de imágenes base actualizadas para comparar
* El procesamiento puede ser lento para imágenes grandes o numerosas comparaciones
* Los resultados pueden cambiar con variaciones en la resolución de las imágenes
* Necesita configuración para evitar ruido en las comparaciones
* No ofrece informes 

# Reporte de incidencias
Puede ver las incidencias en el siguiente link: https://uniandes-miso-pruebas-automatizadas-equipo-01.atlassian.net/jira/software/projects/TSDC/boards/1?sprints=6 

Estas son las credenciales para la instancia de Jira donde se da seguimiento al proyecto:
* Iniciar sesión: https://id.atlassian.com/login
* Use el email: pirika9264@ksyhtc.com
* Use la clave: B-6FqmVWjJE_#Pa


