## Versiones desplegadas
[Versión Ghost: 3.42.9](http://ec2-54-158-234-189.compute-1.amazonaws.com:2368/ghost)

[Versión Ghost: 5.82.2](http://ec2-54-91-89-99.compute-1.amazonaws.com:2368/ghost/)

## Descripción de escenarios

| Identificador |Escenario| Nombre | Descripción | Requerimiento | Tipo | 
|---------------|---------|--------|-------------|---------------|------|
| T1 |Crear tag|  Con nombre vacío | Como usuario, inicio sesión, voy a la sección de tags, intento crear un nuevo tag sin proporcionar un nombre y verifico que el sistema no permite la creación de tags vacío.| Funcional | Negativo | 
| T2 |Crear tag| Con caracteres especiales | Como usuario, inicio sesión, voy a la sección de tags, creo un nuevo tag con caracteres especiales y verifico que el sistema permite la creación de tags con caracteres especiales. | Funcional | Positivo | 
| T3 |Crear tag| Con nombre muy largo | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un nombre que excede el límite de 191 caracteres. Verifico que el sistema limita la longitud del nombre del tag a 191 caracteres o impide la creación del tag. | Funcional | Negativo | 
| T5|Crear páginas| Creación de página| Como usuario, inicio sesión, voy a la sección de páginas, creo una nueva página con título, contenido e imagen y verifico que la página se crea correctamente.| Funcional | Positiva|
|T6 |Crear páginas| Creación de página como borrador| Como usuario, inicio sesión, voy a la sección de páginas, creo una nueva página como borrador con solo título y verifico que la página se guarda como borrador correctamente.| Funcional| Positiva|
|T9|Crear post| Creación de Post| Como usuario inicio sesión, entro a la sección Publicaciones, creo una nueva Publicación y verifico su creación en la lista de Publicaciones| Funcional| Positivo|
|T11|Crear post| Sin publicar| Como usuario, inicio sesión, entro a la sección Posts, creo un Post nuevo, sin publicarlo y debe aparecer en la lista de borradores para publicarlo más adelante| Funcional| Positivo| 
|T12|Crear post| Sin publicar en lista| Como usuario inicio sesión, entro a la sección Publicaciones, creo una nueva Publicación, sin publicarla y no debería aparecer en la página publicada| Funcional| Negativo | 
| DELTAG1 |Borrar tag| La etiqueta es eliminada del sitio público | Dado que estoy en la página de inicio de sesión, inicio sesión con mi correo electrónico y contraseña. Espero a que cargue el panel de control y luego navego a la sección de etiquetas donde creo una nueva etiqueta. <br /><br />Cuando regreso a la sección de etiquetas, selecciono la etiqueta que acabo de crear y la elimino. <br /><br />Entonces, no debería poder ver la etiqueta que eliminé en la lista de etiquetas. Además, la etiqueta eliminada no debería existir en la página pública. | Funcional | Positivo |
| DELTAG4 |Borrar tag| Los administradores cancelan la eliminación de los tags | Dado que estoy en la página de inicio de sesión, ingreso con mi correo electrónico y contraseña. Espero a que cargue el panel de control y luego navego a la sección de etiquetas donde añado una nueva etiqueta. Después, vuelvo al panel de control. <br /><br /> Cuando regreso a la sección de etiquetas, selecciono la etiqueta que acabo de crear y hago clic en el botón para eliminarla. Sin embargo, decido cancelar la acción de eliminación. <br /> <br /> Entonces, vuelvo a la sección de etiquetas y debería ser capaz de ver la etiqueta que había creado anteriormente. | Funcional | Negativo |




## Herramientas Evaluadas

|Herramienta| Descripción|
|-----------|------------|
|[Resemble JS](Resemble-JS)| Resemble.js es una herramienta que permite realizar análisis visual sobre imágenes haciendo uso de JavaScript y HTML. Esta se distribuye como una librería de Node.js, permite extraer información sobre una imagen y también realizar comparaciones entre imágenes.   |
|[Backstop JS](Backstop-JS)| Backstop.js es una herramienta interesante para realizar comparaciones visuales y obtener información a partir de imágenes sobre una interfaz gráfica se llama Backstop.js. Ésta permite generar reportes de comparación sobre una aplicación web haciendo uso de JavaScript y HTML. Se distribuye como una herramienta de línea de comandos integrada con Node.js y permite extraer información de la interfaz y realizar comparaciones visuales.  |

## Sistema de registro de incidencias
1. [Login](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/47)
2. [Dashboard](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/48)
3. [Formulario Crear Tag](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/49)
4. [List Pages](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/50)
5. [List Posts](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/51)

## Sustentación y análisis (Video)
[Análisis regresión visual (VIDEO)](https://drive.google.com/file/d/12bqIjAq1r4c38ielqh8P5VsaDRyjrob0/view)

## Release - visual regression
https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/releases/tag/v1.0.1
