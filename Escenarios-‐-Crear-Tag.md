# Semana 5

|Identificador|Nombre|Descripción|Requerimiento|Tipo|
|-------------|------|-----------|-------------|----|
|T1| Con nombre vacío | Como usuario, inicio sesión, voy a la sección de tags, intento crear un nuevo tag sin proporcionar un nombre y verifico que el sistema no permite la creación de tags vacío. |Funcional | Negativo |
|T2| Con caracteres especiales| Como usuario, inicio sesión, voy a la sección de tags, creo un nuevo tag con caracteres especiales y verifico que el sistema permite la creación de tags con caracteres especiales. | Funcional | Positivo |
|T3| Con nombre muy largo | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un nombre que excede el límite de 191 caracteres. Verifico que el sistema limita la longitud del nombre del tag a 191 caracteres o impide la creación del tag. | Funcional | Negativo|
|T4| Con color no hexadecimal | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un nombre, una descripción y un valor de color que no es hexadecimal válido (por ejemplo, "GHI789") |Funcional| Negativo|
| T5 | Con datos requeridos | Como usuario, inicio sesión, voy a la sección de tags, creo un nuevo tag proporcionando todos los campos requeridos (nombre, slug, color hexadecimal y descripción) y verifico que el sistema permite la creación del tag. | Funcional | Positivo |
| T6 | Con SLUG vacío | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag dejando el campo SLUG vacío y verifico que el sistema permita la creación del tag.| Funcional | Positivo |
| T7 | Con descripción mayor a 500 caracteres | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con una descripción que excede los 500 caracteres y verifico que el sistema impide la creación del tag. |Funcional | Negativo |
| T8 | Con descripción vacía| Como usuario, inicio sesión, voy a la sección de tags, creo un nuevo tag dejando el campo de descripción vacío y verifico que el sistema permite la creación del tag.| Funcional | Positivo |
| T9 | Con SLUG mayor a 191 caracteres |Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un SLUG que excede los 191 caracteres y verifico que el sistema limita la longitud del SLUG o impide la creación del tag. |Funcional | Negativo |
| T10 |Con SLUG con caracteres especiales | Como usuario, inicio sesión, voy a la sección de tags, intento crear un nuevo tag con un SLUG que contiene caracteres especiales y verifico que el sistema permita la creación del tag| Funcional | Positivo |
