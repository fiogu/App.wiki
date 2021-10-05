### Producto.
## Identificación

| *Campo| **Información*|
| -----| ---- |
| Autor | Cesar Cifuentes - 01/10/2021 |
| Nombre | Producto|
| Descripción |  Funcional| En la interfaz producto se visualizara por medio de una tabla los productos actuales y podrá agregar, eliminar y editar un producto en la tabla se visualizara los siguientes datos "Nombre del producto", "Valor ", "Cantidad". |
| Datos entrada| N/A|
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  | RQ06|
| Precondiciones  |Estar Autenticado como administrador|
| Postcondiciones | N/A |
| Mockup| ![Producto](https://user-images.githubusercontent.com/16240847/136113646-464e4224-5fc8-4e29-8862-f0165b22d7ea.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Crear Producto |  |
| | 1.1.Validar que estén llenos los dato |
| | 1.2. dar clic en el botón crear producto|


| Actor | Sistema|
| -----| ---- |
| 2. Editar Producto |  |
| | 2.1. Seleccionar producto de la tabla |
| | 2.2. Editar los datos  |
| | 2.3. Dar clic en Editar producto|


| Actor | Sistema|
| -----| ---- |
| 3. Borrar Producto |  |
| | 3.1. Seleccionar producto de la tabla |
| | 3.2. dar clic en Borrar Producto |

## Excepciones

| Paso | Solución|
| :---         |     :---:      |  
| 4. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
| 5. Los datos no son correctos| 4.1. la cantidad y el valor debe de ser un dato numero |




[Volver a los casos de uso](Casos_De_Uso)