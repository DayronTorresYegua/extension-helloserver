# Entrega del laboratorio HTTP

## Identificación

- Alumno/a: Dayron Torres Yegua
- Fecha: 15/10/2026
- Java: 25
- Maven Wrapper: ./mvnw
- Herramienta HTTP utilizada: Curl

## 1. Representaciones

| Endpoint | Estado | Content-Type | Método Java | Explicación |
|---|---|---|---|---|
| / | 200 OK | text/html;charset=UTF-8 | home() | Devuelve un texto formateado como HTML declarado con produces = "text/html". |
| /api/hello | 200 OK | application/json |  hello() | Devuelve una estructura de datos Java Map, la cual Spring convierte a JSON por defecto mediante Jackson. |
| /health | 200 OK | application/json | health() | Devuelve un JSON {"status":"UP"} provisto por Spring Boot Actuator o un controlador personalizado. |

## 2. Trazas y errores

Incluye solo fragmentos necesarios y sustituye secretos por `<REDACTED>`.

```http
> GET /api/hello HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.6
> Accept: */*
>
< HTTP/1.1 200 
< Content-Type: application/json
< Content-Length: 36
< Date: Thu, 15 Oct 2026 06:27:16 GMT
<
{"message": "Hola desde el servidor"}
```

Respuestas:

1. **Método, destino, campos y contenido:**
   - Método: Es la acción de la solicitud HTTP.
   - Destino: Es la ruta o URI a la que se dirige la petición.
   - Cabeceras: Son los metadatos que acompañan a la petición y a la respuesta para transmitir información.
   - Contenido Son los datos o la representación transmitida en el cuerpo de la respuesta de la solicitud.
2. **Estados observados:**
   - HTTP/1.1 200 OK: Indica que la solicitud tuvo éxito, fue procesada y la respuesta contiene el resultado esperado.
   - HTTP/1.1 404 Not Found: Indica que hubo un error y no se encontró el recurso o ruta solicitada en el servidor.
3. **Resultado de OPTIONS:**
   - Sí, devuelve la cabecera Allow. Exactamente devuelve: Allow: GET, HEAD, OPTIONS.
4. **Información que no debe aparecer en errores:**
   - Sería peligroso incluir detalles internos de la base de datos, stack traces, credenciales/secretos o rutas internas del sistema de archivos.

## 3. Frontera cliente-servidor

1. **Trabajo del navegador:**
   - Envía la solicitud inicial al servidor http://localhost:8080/.
   - Recibe el texto plano HTML generado por Java.
   - Parsea el HTML, lo procesa dentro de la estructura DOM y muestra el texto por pantalla.
2. **Trabajo del servidor:**
   - Recibe la petición en la ruta /.
   - Ejecuta el método asociado home().
   - Construye la cadena de texto con la estructura HTML y envía la respuesta HTTP 200 OK al cliente.
3. **Modificación local del HTML:**
   - Porque la modificación se realiza únicamente de forma local en el DOM del navegador. Los cambios solo los ve el usuario y no se envían de vuelta ni alteran los archivos o el código en el servidor.
4. **Validación duplicada:**
   - Ejemplo validación de saldo: En una tienda online, si un producto supera el saldo del usuario, el cliente deshabilita el botón de compra en la interfaz para mejorar la experiencia de usuario. El servidor debe repetir obligatoriamente esta validación porque el cliente podría modificar los atributos HTML/JS del navegador o realizar la petición HTTP directamente, haciendo compras sin saldo suficiente si no existiera control en backend.
5. **Tres ventajas y dos costes:**
   - Ventajas:
     1. Mayor seguridad al mantener la lógica y datos sensibles en el backend.
     2. Mejor rendimiento en dispositivos clientes, ya que no necesitan ejecutar scripts pesados para armar la página.
     3. Optimización para SEO, puesto que los buscadores leen el HTML renderizado tal cual llega.
   - Costes:
     1. Mayor consumo de recursos en el servidor al tener que procesar y generar cada página dinámicamente.
     2. Navegación con recargas de página completas cada vez que se solicita una nueva vista al servidor.

## 4. Recorrido y mecanismos

```text
[Cliente (curl / Navegador)]
  ↓ (Petición HTTP a través del Socket TCP)
[Tomcat Embebido (Connector / Thread Pool)]
  ↓ (Pasa la petición HTTP al contenedor de Servlets)
[DispatcherServlet (Front Controller de Spring)]
  ↓ (Mapea la URI "/health" con el método del controlador)
[HelloController.health()]
  ↓ (Ejecuta el método Java y devuelve Map.of("status", "UP"))
[Conversor JSON (MappingJackson2HttpMessageConverter)]
  ↓ (Serializa el Map a '{"status":"UP"}' y define Content-Type: application/json)
[Respuesta HTTP (200 OK con Body JSON a través del Socket)] → [Cliente]
```

Comparación con CGI y FastCGI:

- **CGI tradicional:** No tiene procesos persistentes. Por cada petición HTTP se crea un nuevo proceso en el sistema operativo, ejecuta el código desde cero y se destruye al terminar, consumiendo un nivel muy elevado de recursos.
- **PHP-FPM / FastCGI:** Mantiene activo en memoria un grupo de procesos trabajadores (*workers*). El servidor web le pasa la petición a un *worker*, este ejecuta el código PHP, limpia el estado al terminar y queda a la espera de la siguiente solicitud.
- **Indicadores de cabecera:** Cabeceras como Server o X-Powered-By son solo indicios manipulables o falsificables, además de que un proxy inverso puede ocultar el servidor real. Por seguridad se suelen ocultar o alterar para evitar dar pistas a atacantes.

## 5. Spring Boot y Laravel

| Criterio | Spring Boot | Laravel |
|---|---|---|
| Lenguaje y runtime | Java sobre JVM. Tipado estático y multitarea nativo; mayor consumo de memoria RAM inicial pero alto rendimiento. | PHP en su intérprete. Tipado dinámico y ejecución mono-hilo por petición; menor consumo inicial de memoria. |
| Ejecución | Servidor persistente en un único .jar ejecutable. | Servidor Web + PHP-FPM. |
| Tipado y pruebas | Tipado estático fuerte. Pruebas con JUnit 5, Mockito y Spring Boot Test. | Tipado dinámico. Pruebas con PHPUnit y Pest. |
| Despliegue | Binario JAR autónomo o contenedores Docker. Ideal para microservicios. | Despliegue de código en servidor web mediante Composer. |
| Papel didáctico | Enseña arquitectura empresarial, patrones de diseño, concurrencia y rigor en tipado estático. | Enseña el patrón MVC clásico, rapidez de prototipado y manejo elegante de ORM. |

Conclusión contextual:
- **Spring Boot:** Recomendado para sistemas bancarios, transaccionales, de alta concurrencia o arquitecturas de microservicios empresariales donde el rendimiento a gran escala y el tipado estático son indispensables.
- **Laravel:** Recomendado para Productos Mínimos Viables (MVP), paneles de gestión o aplicaciones monolíticas completas en tiempo récord y con menor coste de infraestructura.

## 6. QUERY

1. **Problema que resuelve:**
   - Frente a GET: En GET los parámetros van en la URL, provocando límites de longitud en consultas complejas y filtrando información sensible en logs, historiales y proxies.
   - Frente a POST: POST permite un cuerpo de datos amplio, pero no es semánticamente idempotente ni seguro, impidiendo el reintento automático o el almacenamiento en caché.
   - Solución: Permite consultas complejas adjuntando un cuerpo de datos rico (*payload*) sin exponer datos en la URL y manteniendo la semántica nativa de lectura segura.
2. **Seguridad e idempotencia:**
   - Seguro: No modifica ni altera el estado del recurso en el servidor; no genera efectos secundarios.
   - Idempotente: Ejecutar la misma petición una o múltiples veces devuelve el mismo resultado sin modificar el sistema, permitiendo reintentos ante fallos de red.
3. **Contenido y Content-Type:**
   - La consulta depende del cuerpo para interpretar la estructura del filtro. La cabecera Content-Type le indica explícitamente al servidor con qué parser debe interpretar la consulta.
4. **Verificaciones necesarias para adoptarlo:**
   - Verificar soporte en la infraestructura intermedia para que no bloqueen el método o descarten el cuerpo.
   - Comprobar compatibilidad en servidores web y frameworks backend.
   - Asegurar que los clientes y librerías HTTP permitan enviar QUERY con cuerpo sin forzar conversión a POST.

## Comprobación final

- [x] No hay cookies, tokens ni credenciales reales.
- [x] No hay rutas o datos personales innecesarios.
- [x] Las trazas son texto y están sanitizadas.
- [x] Puedo reproducir y explicar todo el contenido.
- [x] No he utilizado IA generativa.