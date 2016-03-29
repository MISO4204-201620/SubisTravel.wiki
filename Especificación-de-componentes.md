<!--![](http://s10.postimg.org/8yls28sc9/Componentes_Generales.jpg)
<a href="http://i.imgur.com/PaPIUlU.png" target="_blank">Ver zoom</a>
![](http://i.imgur.com/PaPIUlU.png)-->

<a href="http://i.imgur.com/SJ39yzR.png" target="_blank">Ver zoom</a>
![](http://i.imgur.com/SJ39yzR.png)

<table>
	<tr>
		<th colspan="4">
			EntidadService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar los servicios de las entidades del sistema, una entidad puede ser una persona o una empresa u organización, dispone de los siguientes métodos a exponer como servicios REST.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Listar proveedores
		</td>
		<td>
			GET
		</td>
		<td>
			Se retornará una lista de Entidad json con la información de los proveedores
		</td>
		<td>
			List<Entidad>
		</td>
	</tr>
	<tr>
		<td>
			Registrarme como cliente
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto Entidad json estructurado con la información de la entidad que se desea registrar, se retornará un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Registrar proveedor de servicios
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto de tipo Entidad json estructurado con la información de la entidad que se desea registrar, se retornará un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Actualizar información
		</td>
		<td>
			PUT
		</td>
		<td>
			Se espera un objeto de tipo entidad json estructurado con la información de la entidad que se desea modificar, se retornará un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Detallar información
		</td>
		<td>
			PUT
		</td>
		<td>
			Se espera un Long que es el identificador de la entidad que se desea ampliar información, como resultado se retorna un objeto de tipo entidad json
		</td>
		<td>
			Entidad
		</td>
	</tr>
	<tr>
		<td>
			Solicitar baja
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un Long que es el identificador de la entidad que desea presentar la solicitud de baja de marketPlace, se espera mover de estado la entidad y retornar un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Dar de baja usuario
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un Long con el identificador de la entidad que se va a dar de baja en el servicio de marketPlace, se moverá de estado la entidad y retornar un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Aprobar registro de usuario
		</td>
		<td>
			POST 
		</td>
		<td>
			Se espera un Long con el identificador de la entidad que se desea aprobar el registro, se moverá de estado la entidad y retornar un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
</table>


<table>
	<tr>
		<th colspan="4">
			TransaccionesService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar los las transacciones a realizar en la plataforma y el manejo de productos incluidos en el carrito de comprar.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Agregar ítem a carrito de comprar
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un Long que es el identificador del Item y la cantidad, se espera guardar dicho registro y retornar un mensaje de estado exitoso o erróneo
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Guardar Carrito
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera una lista de Objetos json que contiene los identificadores de los productos del carrito y su cantidad.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Eliminar producto de carrito
		</td>
		<td>
			DELETE
		</td>
		<td>
			Se espera Long que es el identificador del objeto en el carrito de compras a eliminar.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Listar transacciones por entidad
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un Long que es el identificador de la entidad que hace la consulta, este será respondido con la lista de transacciones realizadas por la entidad en un objeto json
		</td>
		<td>
			List<Transaccion>
		</td>
	</tr>
	<tr>
		<td>
			Listar transacciones
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera responder con la lista de transacciones realizadas por las entidades de la plataforma en formato json
		</td>
		<td>
			List<Transaccion>
		</td>
	</tr>
	<tr>
		<td>
			Registrar compra
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera una lista con los ids de los objetos a comprar acompañados de las cantidades respectiva, se espera dar como resultado un estado de éxito o falla de la transacción
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
</table>



<table>
	<tr>
		<th colspan="4">
			QualificationService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar las calificaciones realizadas por usuarios respecto a productos o servicios, 
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Agregar calificación de servicio
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un grupos de Longs que son, el identificador del servicio, el identificador de la entidad, calificación y opcionalmente un comentario, se espera dar como respuesta el mensaje de éxito de la calificación
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Consultar calificaciones
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un Long que es el identificador del ítem a consultar calificaciones, se espera dar como respuesta las calificaciones y comentarios realizados	
		</td>
		<td>
			List<Calificacion>
		</td>
	</tr>
</table>




<table>
	<tr>
		<th colspan="4">
			ItemsService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar los productos, paquetes y servicios ofrecidos por una proveedor de servicios.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Buscar productos o servicios o paquetes por criterios
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto con las características que se espera filtrar los diversos productos o servicios, como resultado se espera devolver un lista de productos o servicios en formato json
		</td>
		<td>
			List<Item>
		</td>
	</tr>
	<tr>
		<td>
			Ver producto
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un  Long que es el identificador del producto o servicios, se retornará un objeto json con los detalles del producto/servicio solicitado.
		</td>
		<td>
			Item
		</td>
	</tr>
	<tr>
		<td>
			Registrar producto o servicio
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto de tipo producto o servicio que se persistirá en bd, se espera retornar como resultado el éxito o fracaso de la operación.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Registrar paquete de servicios
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto de tipo paquete de servicios que se persistirá en bd, se espera retornar como resultado el éxito o fracaso de la operación.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Actualizar producto o servicio
		</td>
		<td>
			PUT
		</td>
		<td>
			Se espera un objeto de tipo producto o servicio que se actualizará en bd, se espera retornar como resultado el éxito o fracaso de la operación.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Inhabilitar paquete o producto o servicio
		</td>
		<td>
			PUT
		</td>
		<td>
			Se espera un Long que es el identificador del paquete o producto o servicio que se desea deshabilitar, se responderá con la notificación del éxito o fracaso de la operación
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Publicar paquete o producto o servicio
		</td>
		<td>
			PUT
		</td>
		<td>
			Se espera un Long que es el identificador del paquete o producto o servicio que se desea publicar, se responderá con la notificación del éxito o fracaso de la operación
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
</table>



<table>
	<tr>
		<th colspan="4">
			MessageService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar los mensajes enviados entre usuarios.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Enviar mensaje
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto con el mensaje que se desea enviar y el identificador del destinatario, esté será persistido bajo el estado pendiente lectura, se espera dar como respuesta el estado de enviado o fallido
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Consultar Mensajes
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un Long que es el identificador de la entidad que desea consultar los mensajes, se espera retorna la lista de mensajes en formato json.
		</td>
		<td>
			List<Mensaje>
		</td>
	</tr>
</table>




<table>
	<tr>
		<th colspan="4">
			ReportService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de generar los reportes de consultas y búsquedas.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Generar reporte de búsquedas
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un objeto con el rango de fechas que se desea tener en cuenta para el reporte de búsquedas, se espera responder con un listado de las búsquedas y sus cantidades de consulta en formato json
		</td>
		<td>
			List<Reporte>
		</td>
	</tr>
	<tr>
		<td>
			Generar reporte de consultas
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un objeto con el rango de fechas que se desea tener en cuenta para el reporte de consultas, se espera responder con un listado de los nombres de productos o servicios y sus cantidades de consulta en formato json
		</td>
		<td>
			List<Reporte>
		</td>
	</tr>
	<tr>
		<td>
			Generar reporte de ventas
		</td>
		<td>
			GET
		</td>
		<td>
			Se espera un Long que es el identificador de la entidad que desea consultar las ventas respectivas, se espera retorna la con el nombre del producto y la cantidad de ventas.
		</td>
		<td>
			List<Reporte>
		</td>
	</tr>
</table>





<table>
	<tr>
		<th colspan="4">
			AutenticationService
		</th>
	</tr>
	<tr>
		<td colspan="4">
			Es el componente encargado de manejar los mensajes enviados entre usuarios.
		</td>
	</tr>
	<tr>
		<td>
			Servicio
		</td>
		<td>
			Tipo
		</td>
		<td>
			Descripción
		</td>
		<td>
			Retorno
		</td>
	</tr>
	<tr>
		<td>
			Autenticación normal
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto con el usuario y contraseña de la entidad que desea loguearse, se espera denegar o conceder el acceso.
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
	<tr>
		<td>
			Autenticación por redes sociales
		</td>
		<td>
			POST
		</td>
		<td>
			Se espera un objeto con el token de autenticación y el nombre de usuario enviado por la red social para conceder el acceso a la aplicación
		</td>
		<td>
			Mensaje de estado
		</td>
	</tr>
</table>