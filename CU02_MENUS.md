### Menús.
## Identificación

| *Campo| **Información*|
| -----| ---- |
| Autor | Cesar Cifuentes - 01/10/2021 |
| Nombre | Menús|
| Descripción | En la interfaz menús se visualizara por medio de una tabla los menús y sus productos correspondientes. También una tabla de los productos los cuales por medio de un botón podrá asignar a un menú. En esta ventana abran tres botones (Nuevo Menú, Guardar Menú, Borrar Menú) |
| Datos entrada| N/A|
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ07|
| Precondiciones  |Estar Autenticado como administrador|
| Postcondiciones | N/A |
| Mockup| ![Menus](https://user-images.githubusercontent.com/16240847/136111485-ea704f70-31ec-4e3e-bff2-8968c2e0239a.png)|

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