### Autenticar Administrador.
## Identificación

| *Campo| **Información*|
| -----| ---- |
| Autor | Cesar Cifuentes - 01/10/2021 |
| Nombre | Autenticar Administrador|
| Descripción | Se debe autenticar al usuario y así validar que tipo de usuario es, y determinar que características le cargaran en la siguiente ventana, si se equivoca con el usuario y/o la contraseña, debe aparecer una ventana emergente con el siguiente mensaje "Intente nuevamente". |
| Datos entrada| usuario, clave |
| Datos salida| N/A |
| Actor | Administrador y vendedor |
| Requerimiento  base  | RQ01|
| Precondiciones  | Estar registrado correctamente para tener acceso al perfil|
| Postcondiciones | N/A |
| Mockup| ![LOGIN](https://user-images.githubusercontent.com/16240847/136103378-c3ca707b-eb81-408c-8ee6-eda8f247b7c9.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "INGRESAR"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que los datos estén digitados correctamente |
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| :---         |     :---:      |  
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de acceso|
| 4. Los datos no son correctos| 4.1. No digito datos correctamente|
|  | 3.2. Mensaje en pantalla "Nombre de usuario y/o contraseña incorrecta, favor validar nuevamente"|
|  | 3.3. Volver a la pantalla de acceso|

[Volver a los casos de uso](Casos_De_Uso)