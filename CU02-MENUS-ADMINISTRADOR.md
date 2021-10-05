### Menus Adminitrador.
## Identificación

| *Campo| **Información*|
| -----| ---- |
| Autor | Cesar Cifuentes - 01/10/2021 |
| Nombre | Menus Administrador|
| Descripción | Se mostrara en una ventana tres botones (Menús, Productos, Históricos), en donde el usuario administrador deberá escogen uno de estos para así, ser llevado a la ventana correspondiente |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ05|
| Precondiciones  | Autenticarse como usuario administrador|
| Postcondiciones | N/A |
| Mockup| ![ADMINISTRADOR](https://user-images.githubusercontent.com/16240847/136105966-e7c55328-80d8-483c-bf1a-46929f3012b8.png)
|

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