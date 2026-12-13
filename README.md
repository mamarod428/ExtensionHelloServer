# Extensión TDD de Hello Server

**Autor**: Manuel Amado

## Entorno y versiones

- **Java**: `26.0.1` (compilación con `release 25`)
- **Maven Wrapper**: `Apache Maven 3.9.11`
- **Spring Boot**: `4.0.5` (Tomcat embebido `11.0.20`)

## Comandos ejecutados

```bash
./mvnw --version
./mvnw test
./mvnw test -Dtest=HelloControllerTest#servesInfo
./mvnw spring-boot:run
curl --include http://localhost:8080/api/info
```

## Evidencia TDD

### Incremento 1 (RED)

Ejecución de `./mvnw test -Dtest=HelloControllerTest#servesInfo` antes de implementar el endpoint:

```text
[ERROR] Failures:
[ERROR]   HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
```

### Incremento 2 (GREEN)

Ejecución de `./mvnw test` tras implementar `GET /api/info` en `HelloController`:

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## Evidencia HTTP

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 20:36:25 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

*(Nota: en la captura local se utilizó el puerto `8081` mediante `--server.port=8081` por estar el puerto `8080` ocupado por otro servicio).*

## Recorrido de la petición y serialización

1. **Tomcat embebido**: recibe la petición HTTP `GET /api/info` a través del conector HTTP y la entrega al servlet principal de Spring.
2. **Despacho (`DispatcherServlet`)**: consulta el mapeo de rutas (`RequestMappingHandlerMapping`) y localiza el método `info()` anotado con `@GetMapping("/api/info")` en `HelloController`.
3. **Controlador (`@RestController`)**: ejecuta `info()`, que devuelve un `Map<String, String>` en memoria con las claves `application` y `purpose`.
4. **Conversión a JSON (`HttpMessageConverter`)**: al estar la clase anotada con `@RestController` (que incluye `@ResponseBody`), Spring selecciona el conversor JSON (Jackson) para serializar el `Map` Java a una cadena JSON y fija la cabecera `Content-Type: application/json`.
5. **Por qué no se envía un objeto Java por la red**: un `Map` de Java solo existe en la memoria de la JVM del servidor. El protocolo HTTP transporta secuencias de bytes independientes del lenguaje; por ello, el servidor debe serializar el mapa a un formato estándar de intercambio de texto (JSON en UTF-8) para que cualquier cliente HTTP pueda recibirlo e interpretarlo.
