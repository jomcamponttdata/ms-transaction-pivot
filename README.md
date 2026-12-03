# ms-transaction

Registro de movimientos e historial de productos bancarios.

## Stack y persistencia

- **Stack:** WebFlux + RxJava 3 + MongoDB reactivo + OpenAPI generado
- **Persistencia:** MongoDB movement_db (coleccion movements).
- **Puerto:** 8084
- **Contrato OpenAPI:** ver `src/main/resources/openapi/`

## Endpoints principales

- `POST /api/v1/movements`
- `GET /api/v1/movements`
- `GET /api/v1/movements/{id}`

## Configuracion

Variables de entorno: `TRANSACTION_SERVICE_PORT, TRANSACTION_MONGODB_URI, CONFIG_SERVER_URL, EUREKA_SERVER_URL, KAFKA_BOOTSTRAP_SERVERS`.
Los valores por defecto de desarrollo estan en `application.yml`; la configuracion centralizada
en `config-server/src/main/resources/config/` del repositorio de infraestructura.

Adaptador con ReactiveMongoRepository. No llama por REST a los servicios nuevos de Parte III.

## Arranque

```powershell
.\mvnw.cmd -B -ntp clean package
.\mvnw.cmd -jar target/ms-transaction-0.0.1-SNAPSHOT.jar
```

## Calidad

```powershell
.\mvnw.cmd -B -ntp checkstyle:check
.\mvnw.cmd -B -ntp verify
```

CI/CD: ver `CI-CD.md`. Instrucciones completas de la plataforma: `InstruccionesParteIII.md` en la raiz.
