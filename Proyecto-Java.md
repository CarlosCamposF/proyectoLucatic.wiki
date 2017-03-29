# Proyecto en Java
***

>Contenidos:  
***
>>[Diagrama de clases](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#diagrama-de-clases)  
***
>>[Paquetes](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#paquetes)  
>>>[beans](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#beans)  
>>>[control](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#control)  
>>>[model](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#model)  
>>>[dao](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#dao)  
>>>[menu](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#menu)  
>>>[servlets](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#servlets)  
***
>>[WebContent](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Proyecto-Java#webcontent)

***
## Diagrama de clases
El primer paso antes de empezar a programar en java fue el diseño de un diagrama de clases para establecer una estructura adecuada para el proyecto.  
![Diagrama de clases](https://github.com/CarlosCamposF/proyectoLucatic/blob/master/Diagrama%20clases%20v5.png)
## Paquetes
A continuación se enumeran y se explican los distintos paquetes existentes en el proyecto java.
### beans
En este paquete se incluyen las siguientes clases:
* **Producto:** esta clase contiene los atributos que tendrán en común todos los productos que se encuentren a la venta en la tienda.
* **Camiseta**: esta clase hereda de producto y añade atributos propios (el id de la camiseta y su dibujo).
* **Carrito:** esta clase consiste en una lista (ArrayList) que se compone de objetos de la clase Producto.
* **Cliente:** esta clase contiene los datos (atributos) de los clientes.
* **Usuario:** esta clase define el rol (administrador o cliente) que tiene cad usuario de la página web.
* **Detalle:** esta clase se refiere al detalle de una compra, es decir, el producto que se ha comprado, la cantidad y el precio.
* **Factura:** de forma similar a la calse Carrito, esta clase consiste en una lista (ArrayList) que se compone de objetos de la Clase detalle.
Todas estas clases incluyen geters y seters, algunas de ellas tienen atributos que son clases definidas más adelante.

### model
Las clases incluidas en este paquete se utilizan para crear los atributos de algunas clases del paquete beans.
* Categoría
* Color
* Colores (enumerado)
* Genero
* Talla
* TipoPago
* Rol
Las cinco primeras clases se utilizan en la clase Producto, la sexta en Factura y la séptima en Usuario.  

### control  
En este paquete se incluye la clase Main, que es la encargada de iniciar el programa. También contiene clases con métodos que permiten crear, borrar, modificar o listar los elementos de las categorias definidas en el apartado enterior.

### dao
Los objetos de este paquetes suministran interfaces y conectan la aplicación con la [base de datos](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Base-de-datos). Así, primero se creó una interfaz, llamada GestorDAO, en la que se definen los métodos para crear, eliminar, actualizar y obtener objetos. Estos metodos se utilizan en las otras clases DAO existentes.  
Las clases de las que se crearon DAOs son:
* Categoría
* Cliente
* Color
* Detalle
* Género
* Producto
* Rol
* Tipo de pago
* Usuario

### menu
En este paquete está la clase MenuPrincipal, que inicia un menú desde el que se puede elegir el test interactivo a ejecutar.

### servlets
En este paquete se guardan las clases servlet que se utilizan para poner en contacto los DAOs con las páginas html y jps correspondientes.

## WebContent
En el proyecto java existe también una carpeta llamada WebContent en la que se guardan todas las páginas html y jps que serán la cara visible de la web de venta de camisetas.
En esta carpeta también están los archivos css de bootstrap que definen la estética de la web.