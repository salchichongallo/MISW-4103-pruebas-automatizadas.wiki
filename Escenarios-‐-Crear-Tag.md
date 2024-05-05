# Semana 5

|Identificador|Nombre|Descripción|Requerimiento|Tipo|
|-------------|------|-----------|-------------|----|
|T1| Con nombre vacío | Como usuario, inicio sesión, voy a la sección de tags, intento crear un nuevo tag sin proporcionar un nombre y verifico que el sistema no permite la creación de tags vacío. |Funcional | Negativo |
|T2| Con caracteres especiales| Como usuario, inicio sesión, voy a la sección de tags, creo un nuevo tag con caracteres especiales y verifico que el sistema permite la creación de tags con caracteres especiales. | Funcional | Positivo |
|T3| Creación de tag con nombre muy largo | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un nombre que excede el límite de 191 caracteres. Verifico que el sistema limita la longitud del nombre del tag a 191 caracteres o impide la creación del tag. | Funcional | Negativo|
|T4|Creación de tag con color no hexadecimal | Como usuario, inicio sesión y voy a la sección de tags. Intento crear un nuevo tag con un nombre, una descripción y un valor de color que no es hexadecimal válido (por ejemplo, "GHI789") |Funcional| Negativo|
