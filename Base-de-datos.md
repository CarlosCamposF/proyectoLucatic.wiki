# Base de datos
La base de datos contendrá toda la información sobre los productos de la tienda y sus subclases, así como información sobre los clientes, los usuarios y las compras.
En la base de datos también se desarrollarán las relaciones entre las diferentes entidades que la conforman.

***

>Contenidos:  
>>[Modelo ER](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Base-de-datos#modelo-er)  
>>[Tablas de la base de datos](https://github.com/CarlosCamposF/proyectoLucatic/wiki/Base-de-datos#tablas-de-la-base-de-datos)

***

### Modelo ER
Uno de los primeros pasos en la realización del proyecto fue el diseño de un modelo entidad-relación (ER) sobre el que se construiría la base de datos más adelante.  
![Modelo ER](https://github.com/CarlosCamposF/proyectoLucatic/blob/master/ModeloER.png)

### Tablas de la base de datos
A continuación se muestran las diferentes tablas que se incluyen en la base de datos así como sus columnas y sus formatos:
* Camiseta
  * idcamiseta INT(11)
  * nombre VARCHAR(45)
  * dibujo VARCHAR(80)
  * prodid INT(11)
* Categoría:
  * idcategoria INT(11)
  * nombre VARCHAR(45)
* Cliente
  * idcliente INT(11)
  * nombre VARCHAR(45)
  * apellido VARCHAR(45)
  * dni INT(9)
  * direccion VARCHAR(80)
  * correo VARCHAR(60)
  * telefono1 INT(11)
  * telefono2 INT(11)
  * usuario INT(11)
* Detalle_compra:
  * iddetalle_compra INT(11)
  * cantidad INT(11)
  * precio FLOAT
  * factura INT(11)
  * producto INT(11)
* Producto:
  * idproducto INT(11)
  * descripcion CHAR(60)
  * categoria INT(11)
  * genero INT(11)
  * talla INT(11)
  * color INT(11)
  * precio FLOAT
* Rol:
  * idrol INT(11)
  * nombre VARCHAR(45)
* Stock:
  * idstock INT(11)
  * cantidad INT(11)
  * produc INT(11)
* Talla:
  * idtalla INT(11)
  * nombre VARCHAR(45)
* Tipo_pago:
  * idtipo_pago INT(11)
  * nombre VARCHAR(45)