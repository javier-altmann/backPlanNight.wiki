## Título	
El nombre de su llamada de API

Ejemplo: Mostrar todos los usuarios

Nota: intente utilizar verbos que coincidan con el tipo de solicitud (obtención versus modificación) y con la pluralidad (una contra varias).
Nota: También agregue información adicional aquí, como una descripción, si es necesario.
## URL	
La estructura de URL (solo ruta, sin url raíz)

/userso /users/:ido/users?id=:id

Para las URL fijas: / users o / photos
Para las URL con parámetros en ellos: / users /: id o / photos /: photo_id o / users? Id =: id
Método	
El tipo de solicitud

GET| POST| DELETE|PUT
Parámetros de URL	
Si existen parámetros de URL, especifíquelos de acuerdo con el nombre mencionado en la sección de URL. Separado en opcional y requerido.


## Obligatorio: 
id=[integer] 
ejemplo: id = 12 Ejemplo 

## opcional 
photo_id=[alphanumeric] 
: photo_id = 2345kj3
Parámetros de datos	
Si realiza una solicitud posterior, ¿cómo debería ser la carga útil del cuerpo? Este es un buen momento para documentar sus diversas restricciones de datos también.

## Ejemplo: 
{
  u: {
    correo electrónico: [cadena],
    nombre: [cadena],
    current_password: [alfanumérico]
    contraseña: [alfanumérica],
    contraseña_confirmación: [alfanumérico]
  }
}


## Respuesta exitosa	
¿Cuál debería ser el código de estado de éxito y hay datos devueltos? ¡Esto es útil cuando las personas necesitan saber lo que deben esperar sus callbacks!

Ejemplo: 
Código: 200 
Contenido: { id : 12 }
Respuesta de error	
La mayoría de los puntos finales tendrán muchas formas en que pueden fallar. Desde el acceso no autorizado, a los parámetros incorrectos, etc. Todos estos deben enumerarse aquí. Puede parecer repetitivo, pero ayuda a evitar que se hagan suposiciones donde no deberían estar.

Ejemplo: 
Código: 401 
Contenido NO AUTORIZADO : Código { error : "Log in" }
OR 
: 422 Contenido de entrada no 
procesable: { error : "Email invalid" }
Ejemplo de llamada	
Solo una muestra de llamada a su endpoint en un formato ejecutable (llamada $ .ajax o una solicitud curl): esto hace la vida más fácil y más predecible.
