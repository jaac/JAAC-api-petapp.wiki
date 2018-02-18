Aplicación que permite geolocalizar y dar ubicación a animales (mascotas perdidas)
que veamos por la calle

En esta primera práctica de Api sólo programaré los minimos de la aplicación

Idea principal

Capturar imagen con cámara de móvil y localización con GPS
	Se guarda en la base de datos:

	*Datos de captura "Capt-GEO" DE 0.. a M..{
		Id
                IdUser
		Nombre por defecto o asignado
		Img.jpg
		Latitud:0000000z
		Longitud:000000,00
	}

	*Datos de usuario{
		Id
		Nombre
		Capt-GEOs
	}

	*Grupos Capt-GEO{
		Id-Geo //primary key
		Id-user//foreing key
	}

El usuario tendría un mapa en el cual veria los animales perdidos en un radio de 
5KM(2KM más de los límites de su ciudad)
	Crear algoritmo de mapas para calcular los lugares propensos a dejar los animales
	El usuario puede compartir en Redes

****Wiki****
///
Montamos el proyecto en Maven
///
creamos estructura API

tenemos dos recursos:
Usuarios y Captgeos

crear usuario :
	envia id,nombre,capgeoslist


Peticiones:
		GET/users/id -> devuelve id,name,captgeos
		Ejemplo:

		{"id":1,"name":"jaac","captgeos":[

			{"id":1,"name":"lostpetinNY","img":"images/img.jpg","lat":5489496,"long":5151558},
			{"id":2,"name":"lostpetinCentralPark","img":"images/img.jpg","lat":5489496,"long":5151558}
			]
		}
		////
		{"id":1,"name":"jaac","captgeos":[{"id":1,"name":"lostpetinNY","img":"images/img.jpg","lat":5489496,"long":5151558}]}
		////
		o también
		{"id":1,"name":"jaac","captgeos":null}
		Errores:
		Si no pasas un id de usuario -> error, no se ha pasado un id
		Si pasas un id que no se encuentra o no existe -> error, id no encontrado

********************************************************************************************************
		GET/users/id/userpatgeos -> devuelve captgeos de usuario
		Ejemplo:

		{"id":1,"name":"lostpetinNY","img":"images/img.jpg","lat":5489496,"long":5151558}

		Errores:
		Si no hay captgeos -> error, este usuario no tiene captgeos

********************************************************************************************************
		GET/users -> devuelve lista de usuarios

		{"users":[
		
			{"id":1,"name":"jaac","captgeos":[

				{"id":1,"name":"lostpetinNY","img":"images/img.jpg","lat":5489496,"long":5151558},
				{"id":2,"name":"lostpetinCentralPark","img":"images/img.jpg","lat":5489496,"long":5151558}
				]	
			}
			{"id":2,"name":"jaac","captgeos":[

				{"id":1,"name":"lostpetinNY","img":"images/img.jpg","lat":5489496,"long":5151558},
				{"id":2,"name":"lostpetinCentralPark","img":"images/img.jpg","lat":5489496,"long":5151558}
				]	
			}
		]

		}

		o también
		{"users":[{"id":1,"name":"jaac","captgeos":null}]}

		o también
		[] // lista vacia

		Errores:
		Si no hay usuarios ->  no hay usuarios?

********************************************************************************************************
		POST/users -> crea un usuario	

		se envia en el body 
		Ejemplo:
		"name user"

		enviar un capgeo con el usuario en el body
		Ejemplo:
		"jaac:1:lostpetinNY:images/img.jpg:5489496:5151558"

		Donde el primer parámetro es el usuario, el segundo es el id del captgeo,nombre captgeo, imagen, latitud, longitud

		Errores:
		Si se envía sin el body -> error, petición sin contenido
		Si se envia con el campo nombre en blanco -> error, no has enviado el nombre

********************************************************************************************************
		POST/user/id/addcaptgeo -> crea un captgeo de usuario

		Errores:
		Si el id de usuario no se encuentra -> error, id de usuario no encontrado
		Si se envía sin id de usuario -> error, no se ha mandado id de usuario

********************************************************************************************************
## Borrar CaptGeos
`              DELETE CaptGeos/{id} BAD_REQUEST Si el id no existe o OK`
