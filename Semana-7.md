# Trabajo Semanal 

## Listado de funcionalidades para Generación de Datos

|Funcionalidad|Descripción|
|-------------|-----------|
|[Crear posts](Escenarios-‐-Crear-Post)| La función de creación de posts en Ghost permite a los usuarios generar contenido a través de la plataforma. Los usuarios pueden redactar texto, adjuntar imágenes y enlaces, y personalizar el formato de sus publicaciones para los diferentes miembros|
|[Crear tags](Escenarios-‐-Crear-Tag)| La creación de un tag en Ghost te permite organizar tus publicaciones mediante etiquetas. Estas etiquetas son una lista vinculada por defecto, pero puedes personalizar el formato y desactivar los enlaces. Las etiquetas se muestran en el orden en que las agregas y puedes reorganizarlas fácilmente. Cada tag tiene su propia página que lista todas las publicaciones asociadas a él, pero este contexto solo se establece en la lista de publicaciones para ese tag, no en las publicaciones individuales. |
|[Crear Páginas](Escenarios-‐-Crear-Página)| La función de creación de páginas en Ghost permite a los usuarios generar contenido estático y estructurado en su sitio web. Los usuarios pueden agregar títulos, descripciones, contenido textual, imágenes y enlaces a estas páginas. Además, tienen la opción de asociar etiquetas específicas para organizar y clasificar el contenido de manera similar a los posts. |
|[Crear Miembro](Escenarios-‐-Crear-Miembro)| Permite a los usuarios administradores agregar nuevos miembros. Esta funcionalidad posibilitará la inclusión de información detallada sobre nuevos colaboradores, como nombre y correo, para presentarlos de manera adecuada y que ellos puedan hacer uso de la aplicación de manera preferencial. |

## Descripción de las estrategias utilizadas

|Estrategia| Descripción | Aplicación | Herramienta|
|----------|------------|------------| ------------|
|A-priori| Esta estrategia implica la preparación previa de conjuntos de datos de prueba antes de ejecutar las pruebas automatizadas. La data se selecciona y organiza con anticipación según los requisitos y escenarios de prueba definidos, lo que permite una ejecución planificada y sistemática de las pruebas. | Se crea un schema definido de datos para cada funcionalidad y se guarda en el proyecto como formato JSON o CSV para luego leerlo dentro de las pruebas | Mockaroo |
|Pseudo aleatorio dinámico| En esta estrategia, los datos de prueba se generan automáticamente durante la ejecución del software utilizando algoritmos pseudoaleatorios. Estos algoritmos generan datos de manera dinámica en tiempo real, lo que puede ayudar a probar el software con una amplia variedad de datos sin necesidad de preparación previa| Se crea un schema definido de datos para cada funcionalidad, pero se expone como servicio (API) para utilizar un cojunto de datos para cada caso cuando se ejecuten las pruebas | Mockaroo |
|Escenario aleatorio|Aquí, los datos de prueba se generan de manera aleatoria y sin un patrón predefinido durante la ejecución de las pruebas automatizadas. Esta estrategia busca explorar escenarios inesperados o poco comunes en el software, lo que puede ayudar a descubrir errores difíciles de detectar con datos predefinidos. Sin embargo, puede resultar en una cobertura de prueba menos exhaustiva que las estrategias planificadas. | En el tiempo de ejecución de la prueba se generan aleatoriamente por medio de alguna herramienta sin predefinir este tipo de dato a ingresar como en las anteriores dos | Faker |

## Escenarios de prueba 

|Identificador|Nombre|Descripción|Requerimiento|Tipo| Observaciones |
|-------------|------|-----------|-------------|----| --------------|
|POST-1|Creación de Post|Como usuario inicio sesión,ingresa a la sección de Publicaciones, crear una nueva publicación (con título, descripción, fragmento, extracto), y luego verifico su creación en la lista con los datos ingresados en la lista correspondiente | Funcional|Positivo| |
|POST-2|Solo para miembros|Como usuario inicio sesión, ingresa a la sección de Publicaciones, crear una nueva publicación solo para miembros con título y descripción,y valido su creación con los datos y especificaciones dadas| Funcional| Positivo| |
|POST-3|Sin publicar| Como usuario, inicio sesión, ingresa a la sección de Publicaciones,crear una nueva publicación, sin publicarla con título, descripción y extracto,y debe aparecer en la lista de borradores con la información proporcionada correspondiente|Funcional|Positvo| |
|POST-4|Sin publicar en lista|Como usuario inicio sesión, ingresa a la sección de Publicaciones,crear un nuevo Post con título y slug, sin publicarlo, debería guardar la información ingresada y no aparecer en la página de publicaciones| Funcional| Negativo|  |
|POST-5|Título 255|Como usuario inicio sesión, Entro a la sección de Publicaciones, Ingresé 255 caracteres en el título, descripción y extracto de una nueva publicación. Luego verifique su creación en la lista de Publicaciones verificando el límite de carácteres máximo de título de Post| Funcional| Positivo|  |
|POST-6|Título 256|Como usuario inicio sesión,Entro a la sección de Publicaciones,Ingresé 256 caracteres en el título. Ingresé una descripción. Hago clic en el botón publicar y luego esperó un mensaje de error que no puede tener más de 255 caracteres| Funcional| Negativo |  |
|POST-7|Extracto 301|Como usuario inicio sesión,Entro a la sección de Publicaciones,Entré un título,Hago clic en la publicación de descripción. Ingresé una descripción, Hago clic en el botón de configuración, Ingresé un extracto con más de 300 caracteres.Hago clic en el botón publica, luego esperó un mensaje de error -El extracto no puede tener más de 300 caracteres-| Funcional| Negativo |  |
|POST-8|Author Null|Como usuario inicio sesión,Entro a la sección de Publicaciones,Entré un título, Hago clic en la publicación de descripción.Hago clic en el botón de configuración, Lleno el slug, Lleno el extracto, pongo el autor en null, Hago clic en el botón publicar, luego esperó un mensaje de error -Se requiere al menos un autor-| Funcional| Negativo |  |
|POST-9|Fecha de publicación incorrecta|Como usuario inicio sesión,Entro a la sección de Publicaciones,Entré un título, Lleno la descripción con un párrafo, Hago clic en el botón de configuración, Lleno el slug,Completo la fecha de publicación con un número valor adicional,Hago clic en el botón publicar, entonces no debería publicarse y mostrar un mensaje de error -Formato de fecha no válido, debe ser AAAA-MM-DD -| Funcional| Negativo | Issue: Error message expected, but allows publication |
|POST-10|Slug incorrecto|Como usuario inicio sesión,Entro a la sección de Publicaciones,Entré un título, Hago clic en la publicación de descripción.Lleno la descripción,Hago clic en el botón de configuración, Lleno el slug con un emoji, Hago clic en el botón publicar,entonces no debería publicarse y mostrar un mensaje de error -Slug no válido-| Funcional| Negativo | Issue: Error message expected, but allows publication |

## Reporte de Issues

|#|Nombre| Descripcción| Funcionalidad |
|-|------|-------------|---------------|
|[54](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/54)|Publicación con formato de fecha inválido| El sistema, al crear un Post y se ha ingresado una fecha inválida, debería no sólo mostrar el mensaje de invalidez sino NO permitir la creación del Post hasta que se seleccione una fecha válida| Crear Post |
|[55](https://github.com/salchichongallo/MISW-4103-pruebas-automatizadas/issues/55)| Publicación con Slug inválido| Se permite la modificación del slug del post, pero no se notifica de un error al usuario con elementos inválidos. Sino que asume un slug y deja la publicación sin notificar al usuario. | Crear Post|