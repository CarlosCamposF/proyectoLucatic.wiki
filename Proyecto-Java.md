# Proyecto en Java
A continuación se enumeran y se explican los distintos paquetes existentes en el proyecto java.
### Beans
En este paquete se incluyen las siguientes clases:
* **Producto:** esta clase contiene los atributos que tendrán en común todos los productos que se encuentren a la venta en la tienda.
* **Camiseta**: esta clase hereda de producto y añade atributos propios (el id de la camiseta y su dibujo).
* **Carrito:** esta clase consiste en una lista (ArrayList) que se compone de objetos de la clase Producto.
* **Cliente:** esta clase contiene los datos (atributos) de los clientes.
* **Usuario:** esta clase importa la clase Rol, que se explica más adelante, y define el rol (administrador o cliente) que tiene cad usuario de la página web.
* **Detalle:** esta clase se refiere al detalle de una compra, es decir, el producto que se ha comprado, la cantidad y el precio.
* **Factura:** de forma similar a la calse Carrito, esta clase consiste en una lista (ArrayList) que se compone de objetos de la Clase detalle.
Todas estas clases incluyen geters y seters.