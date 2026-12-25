# core-mensajeria-java

Paquete de Java para publicar y consumir mensajes a través del [Core de mensajería](https://github.com/matiasfelau/core-mensajeria), el servicio que comunicaba los módulos de un proyecto académico construido por varios equipos (UADE, 2024). Resuelve la conexión con RabbitMQ, el formato de los mensajes y la autenticación por RPC.

> **In English:** Java client for a RabbitMQ-based messaging hub that connected the modules built by several teams in a university project. Published on Maven Central.

## Instalación

Requiere Java 17 o superior. Publicado en [Maven Central](https://central.sonatype.com/artifact/io.github.matiasfelau/sender-java):

```xml
<dependency>
    <groupId>io.github.matiasfelau</groupId>
    <artifactId>sender-java</artifactId>
    <version>1.4.5</version>
</dependency>
```

```gradle
implementation 'io.github.matiasfelau:sender-java:1.4.5'
```

## Uso

### Conectarse

```java
Broker broker = new Broker(
        System.getenv("HOST"),
        Integer.parseInt(System.getenv("PORT")),
        System.getenv("USER"),
        System.getenv("PASSWORD"));
```

Usá una conexión para consumir y otra para publicar.

### Recibir mensajes

```java
Consumer consumer = new Consumer((consumerTag, delivery) -> {
    try {
        Body body = Utilities.convertDelivery(delivery);
        Usuario usuario = Utilities.convertBody(body, Usuario.class);
        // ...
    } catch (ConverterException e) {
        // el mensaje no tiene el formato esperado
    }
});

consumer.consume(broker.startConnection(), Modules.USUARIO);
```

### Autenticarse

`authenticate` le envía un JSON al módulo de autenticación y devuelve su respuesta: el token, o un texto vacío si lo rechaza.

```java
Authenticator authenticator = new Authenticator(Modules.USUARIO);
String token = authenticator.authenticate(connection, credenciales);
```

### Publicar

```java
Connection connection = broker.startConnection();
Publisher publisher = new Publisher(Modules.USUARIO);          // módulo de origen

publisher.publish(
        connection,
        Utilities.convertClass(new Usuario("Matias")),         // contenido
        Modules.E_COMMERCE,                                    // destino
        "Alta de usuario",                                     // caso de uso
        token,
        Types.JSON,                                            // STRING, JSON o ARRAY
        "Usuario",                                             // clase del contenido
        "200",                                                 // estado
        "matias");                                             // usuario que lo envía

broker.endConnection(connection);
```

### Enviar listas

`Utilities.convertArray` une varios elementos en un solo mensaje de tipo `ARRAY`; del otro lado, `convertString` los separa y `convertElement` convierte cada uno a su clase.

## Módulos

`E_COMMERCE`, `GESTION_FINANCIERA`, `GESTION_INTERNA`, `USUARIO` y `AUTENTICACION`.

## Versiones

| Versión | Cambios |
|---|---|
| 1.4.x | Autenticación por RPC con `Authenticator` |
| 1.2.3 | Campo `target`, con la clase de los elementos de una lista |
| 1.2.2 | Conversión de cada elemento de una lista |
| 1.2.1 | Listas: `convertArray` y `convertString` |
| 1.2 | Campos `token` y `type` |

## Licencia

[Apache 2.0](LICENSE). Proyecto finalizado en noviembre de 2024; el repositorio queda archivado como referencia.
