# Extensión TDD de Hello Server

## Objetivo

Demostrar que el entorno es reproducible y realizar un cambio HTTP mínimo guiado por una prueba. La actividad no evalúa todavía diseño REST, persistencia ni seguridad de acceso.

## Entorno y línea base

El proyecto está en [hello-server](hello-server/README.md). Verifiqué Java
25.0.5.0.3, Maven 3.9.11 mediante el Wrapper y Spring Boot 4.0.5. Los comandos
de Maven se ejecutan desde `hello-server/`.

```bash
./mvnw --version
./mvnw test
```

```text
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
```

## Incremento 1 - prueba roja

En el commit `78d580a` añadí `servesApplicationInfo`. La prueba usa MockMvc
para comprobar el estado `200`, el tipo JSON y los valores de `application`
y `purpose`.

```bash
./mvnw --offline '-Dtest=HelloControllerTest#servesApplicationInfo' test
```

```text
Status expected:<200> but was:<404>
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
```

La prueba compiló y falló porque la ruta todavía no existía.

## Incremento 2 - implementación mínima

En el commit `0345e86` añadí `GET /api/info` a `HelloController`. El método
devuelve un `Map` con `application` igual a `hello-server` y `purpose` igual a
`observe-server-execution`.

```bash
./mvnw test
```

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

## Incremento 3 - evidencia HTTP

Arranca la aplicación en una terminal y haz la petición en otra.

```bash
./mvnw spring-boot:run
curl --include http://localhost:8080/api/info
```

Para recoger esta salida usé el puerto 8081 porque el 8080 estaba ocupado.

```bash
./mvnw spring-boot:run '-Dspring-boot.run.arguments=--server.address=127.0.0.1 --server.port=8081'
curl --include http://localhost:8081/api/info
```

Fragmento de la respuesta HTTP obtenida.

```http
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67

{"purpose":"observe-server-execution","application":"hello-server"}
```

Tomcat embebido recibe la petición HTTP y se la pasa a `DispatcherServlet`.
Spring MVC busca el método asociado a `GET /api/info` y llama a
`HelloController.info()`. El método devuelve un `Map` que vive en la memoria
de la JVM. Como el controlador tiene `@RestController`, Spring usa el
conversor JSON de Jackson para serializar el mapa y escribir los bytes del
JSON en el cuerpo de la respuesta. `curl` recibe esos bytes junto al estado
y las cabeceras HTTP.

## Entrega

- commit RED con la prueba;
- commit GREEN con la implementación mínima;
- `README.md` breve con versiones, comandos, salida de pruebas y explicación del recorrido;
- salida HTTP textual y sanitizada.

No entregues `target/`, archivos del IDE ni capturas de toda la pantalla.

## Política de IA

No se permite IA generativa. Esta actividad establece la línea base necesaria para evaluar herramientas de IA de forma crítica en unidades posteriores.

Consulta [rubrica.md](rubrica.md) y [ra-ce.md](ra-ce.md).
