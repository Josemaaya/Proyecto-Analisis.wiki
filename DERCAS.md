***Correlativo No. 001 Versión No. 01*** 

*DERCAS*

**Documento de Especificaciones, Requerimientos y Criterios de**   **Aceptación de Software**   


1. **DATOS GENERALES DEL SOLICITANTE:**   



**Lugar y fecha:**   

|<p>Ubicación:   </p><p>**(Región Geográfica)**   </p>|<p>Zacapa.   </p><p>   </p>|
| :- | :- |
|<p>Dirección: (Unidad  </p><p>Administrativa)   </p>|` `Universidad Mariano Galvez   |
|<p>Fecha:   </p><p>   </p>|26 de Abril de 2021   |
**   

**Sistema, Aplicación o Programa:**     

|Nombre:    |Sistema de servicios “Almacén El Ahorro”  |
| :- | :- |
|Módulo:   |Administracion  |
|Componente:  |Compra y venta de productos   |
**   

1. **FUNCIONALIDAD GENERAL REQUERIDA (OBJETIVOS Y ALCANCE  - concretos, medibles, realizables):*   


|<p>Creación sistema Validaciones con las siguientes características:   </p><p>A. **Menú principal**   </p><p>B. **Sub menús**   </p><p>C. **Roles de usuario**   </p><p>D. **Menú panel de control ( usuario administrador )**   </p>|
| :- |
**   
**




(Marque con una ‘X’ los cuadros, para desmarcar presione la tecla ‘Q’.)   

`  	`**Tipo de FuncionalidadRequerida:***   	   

|CREAR:   |MODIFICAR O SUPRIMIR:   |
| :- | :- |
|x  |<p>Nueva funcionalidad a través de la</p><p> </p><p>elaboración de nuevo módulo.   </p>|x  |La funcionalidad actual de algún proceso automático, debido a modificaciones en cálculos, políticas o reglas establecidas.   |
|x  |<p>Un nuevo proceso automático.   </p><p> </p>|||
|x  |<p>Un nuevo reporte.   </p><p> </p>|x  |La presentación de información en Reportes.   |
|x  |<p>` `Otro:  </p><p>Especifique)   </p>|   	  ||
**   

1. **REQUERIMIENTOS DEL NUEVO COMPONENTE:**   
**


En esta sección se deberá conformar un grupo de personas involucradas para especificar a detalle las condiciones técnicas y la funcionalidad esperada para el nuevo componente a 

desarrollar. Por favor incluya los siguientes tipos:   

- Técnicos:(Plataforma, Lenguajes de Programación, Base de Datos, Capacidad de proceso de la PC, Interconexión con otros Sistemas, Multiusuario,  etc.).   
- Seguridad:(Contraseñas, Restricciones, Bitácoras, Privilegios, Accesos y perfiles de usuario).   
- Integridad de Datos:(Validación, fechas, cantidades, campos obligatorios).   
- Presentación: (Orden de campos en pantallas y reportes).   
- Desempeño. (Velocidad de proceso, capacidad de respuesta, carga de trabajo, volumen de datos esperados).   



- Funcionalidad Esperada: (Detalle del proceso, fórmulas, cálculos, restricciones).   
- Administración: (entradas y salidas de información, mensajes, alarmas).  Otros: (Requerimientos de otro tipo).   



|**Tipo de Requerimiento** |**Descripción, Justificación o detalles a tomar en cuenta**  |
| :- | :-: |
|Funcionalidad 1 Crear Cuentas Clientes*  |<p>Registro de clientes en un formulario para un base de datos incluyendo los siguientes parámetros. Teniendo un código único mediante llave primaria para cada uno.  </p><p>  </p><p>- *Nombre del cliente*  </p><p>- *Correo electrónico*  </p><p>- *Contraseña*  </p><p>- *DPI*  </p><p>- *Nit*  </p><p>- *Teléfono*  </p><p>- *Dirección*  </p><p>- *Fecha de nacimiento*  </p><p>- *Genero*  </p><p>  </p>|
|Funcionalidad 2 Registro de productos  |<p>Registro de productos disponibles para “Almacén El Ahorro” para que los clientes puedan disponer de una vista de los productos posibles a adquirir. Los productos se registrarán de la siguiente manera.  </p><p>  </p><p>- *Código único*  </p><p>- *Nombre del producto*  </p><p>- *Descripción*  </p><p>- *Proveedor/Distribuidor*  </p><p>- *Cantidad en Stock*  </p><p>- *Precio de venta*  </p><p>- *Precio de compra*  </p><p>- *Fecha de caducidad*  </p><p>*  </p>|
|<p>Funcionalidad 3  </p><p>Organizar los productos según su  caso  </p>|<p>Organizar los productos disponibles en categorías según su caso, esto para llevar un mejor orden de lo que se quiere vender y que los clientes tengan una vista simple de los productos.  </p><p>  </p>|
| |<p>- *Correlativo de Categoría*  </p><p>- *Tipo*  </p><p>*  </p>|
|Funcionalidad 4 Ventas  |Realizar ventas por medio del sistema en donde el cliente pueda acceder a la visualización del contenido de los productos y poder hacer una compra por medio de este.  |
|Funcionalidad 5 Proveedores  |<p>Registro de proveedores y las fechas en las que estos tiene previsto arribar el almacén para satisfacerlo con sus productos.  </p><p>  </p><p>- *Código de proveedor*  </p><p>- *Nombre proveedor*  </p><p>- *Contacto directo*  </p><p>- *Número de teléfono*  </p><p>- *Correo electrónico*  </p><p>- *Fecha programada de llegada mensual*  </p><p>- *Código de producto a vender*  </p><p>  </p>|
|Funcionalidad 6 Reportes  |<p>Realizar reportes de los productos, por código de producto, por proveedor, y por nombre  </p><p>Realizar reportes de los clientes por código de cliente, por dpi, por nombre y por número de teléfono  </p><p>Realizar reporte de ventas por número de factura, cliente, producto y cantidad de productos vendidos  </p><p>Realizar reporte de los proveedores por código, contacto directo, nombre de proveedor.  </p>|
|Funcionalidad 7 Creación de facturas  |<p>El sistema deberá ser capaz de crear una factura única dando como parámetro los siguientes datos.  </p><p>  </p><p>- *Numero único de factura*  </p><p>- *Nombre del cliente*  </p><p>- *Nit del cliente*  </p><p>- *Dirección*  </p><p>- *Productos adquiridos*  </p><p>- *Cantidad de productos*  </p><p>- *Precio unitario*   </p><p>- *Precio total*  </p><p>  </p>|
**    

 
