Descripción: Este escenario sirve para validar si es permitido crear un post con contenido HTML usando el shortcut "/" el cual es transversal a todas las funcionalidades de post.

Escenario: Intentar a crear un post con contenido HTML usando el shortcut
Dado que hago login en ghost
Y hago click en nuevo post
Y hago click título del post
Y hago escribo el título del post
Y hago click en el cuerpo del post
Y hago escribo "/"
Y hago click en la opción de HTML
Y lleno los campos requeridos de HTML
Y hago click en publicar post
Entonces verifico que el post creado tenga el contenido HTML.

