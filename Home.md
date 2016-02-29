# Tabla de contenidos
-  [Introducción](#introducción)
-  [API](#api-de-la-aplicación-servidor-jaxrs)
  - [Entidad Book](#entidad-city)

# API Rest
## Introducción
La comunicación entre cliente y servidor se realiza intercambiando objetos JSON. Para cada entidad se hace un mapeo a JSON, donde cada uno de sus atributos se transforma en una propiedad de un objeto JSON. Todos los servicios se generan en la URL /Servidor-JAXRS/webresources/cities/. Por defecto, todas las entidades tienen un atributo `id`, con el cual se identifica cada registro:

```javascript
{
    id: '',
    attribute_1: '',
    attribute_2: '',
    ...
    attribute_n: ''
}
```

Cuando se transmite información sobre un registro específico, se realiza enviando un objeto con la estructura mencionada en la sección anterior.
La única excepción se presenta al solicitar al servidor una lista de los registros en la base de datos, que incluye información adicional para manejar paginación de lado del servidor en el header `X-Total-Count` y los registros se envían en el cuerpo del mensaje como un arreglo.

La respuesta del servidor al solicitar una colección presenta el siguiente formato:

```javascript
[{}, {}, {}, {}, {}, {}]
```

## API de la aplicación Servidor-JAXRS
### Entidad City
#### Estructura de objeto City
```javascript
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/,
}
```
#### Servicios

Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/cities|Lista los registros de City (READ)|**@Path**: página a consultar||Colección de registros de City
**GET**|/cities/*:citiesid*|Obtener los atributos de una instancia de City (READ)|**@PathParam citiesid**: Identificador del registro||Atributos de la instancia de City
**POST**|/cities|Crear una nueva instancia de la entidad City (CREATE)||Atributos de la instancia de City a crear en Objeto JSON|Instancia de City creada.
**PUT**|/cities/*:citiesid*|Actualiza una instancia de la entidad City (UPDATE)||Objeto JSON de City|Instancia de City actualizada
**DELETE**|/cities/*:citiesid*|Borra instancia de City en memoria (DELETE)|**@PathParam citiesid**: Identificador del registro||