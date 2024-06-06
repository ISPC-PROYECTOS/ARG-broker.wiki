Documentación  del diseño de Base de Datos: 

Se detectan las siguientes entidades: Inversor, Orden, Acción, Cotización.

Para la entidad inversor, los atributos van a ser: 
Tipo de inversor (id_tipo_inversor), según sea persona física** (cuil) o persona jurídica (cuit), un número de cuit o cuil (num_inversor) según corresponda, usuario (que es un alias), contraseña, nombre y apellido, fecha de alta, ya que el demo se vence en un tiempo estipulado. También se requiere el email del usuario, a fin de generar las credenciales en la demo, al momento del registro. Y se agrega, el atributo de saldo*** actualizado, que en primera instancia se crea con un monto de $1000000, y luego se actualiza en la base de datos cada vez que se simula una transacción. 

Este inversor, para realizar transacciones, genera diferentes órdenes, que constan de: un número identificador de orden (id_num_orden), un tipo de orden (id_tipo_orden), que puede ser comprar o vender a mercado, la cantidad de acciones de la orden, que pueden ser de un solo tipo y símbolo. La fecha y la hora de la orden, y el valor total de la orden.

Se toma el valor de la acción, de la tabla cotización y sus atributos son: número identificación de cotización (id cotizacion_accion), fecha y hora, el número identificador de la acción, precio venta y precio compra, que se actualiza de lunes a viernes desde las 10am hasta las 5:30pm de la Bolsa de Valores de Buenos Aires (MERVAL). 
 
Acción, esta tabla contiene: un número identificador de acción (id_accion), el nombre de la acción y su símbolo.
 

*Nota 1: En esta instancia educativa, no contamos con las herramientas para desarrollar, la validación real de la persona, como identificar a través de  fotos de dni, datos biométricos, a fin de verificar la existencia de la persona tanto física (mayoría de edad) como jurídica (constitución legal).

**Nota 2: Se interpreta que el saldo actualizado es necesario, guardarlo en la base de datos ya que acelera la consulta de la demo cada vez que el usuario ingresa. Así podrá verlo en el inicio de sesión aunque no ejecute ninguna transacción.

Nota 3: En el proceso de análisis, se creó una entidad 
, luego al detectar que sus atributos contendrán valores calculables, la desechamos. Ya que consideramos que no son necesarios mantenerlos en el histórico de dichos datos y se decidió que serán calculados cada vez que se requieran, con la excepción de saldo actualizado, nombrado en el punto 2.
